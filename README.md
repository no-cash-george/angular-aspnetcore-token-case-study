# Anatomy of a Server-Minted Session Token: Tracing an Ephemeral Token Lifecycle in an Angular + ASP.NET Core SPA

An architectural case study of how a production Angular single-page app and an ASP.NET Core CMS backend coordinate a short-lived, server-minted token across initial HTML delivery, `sessionStorage`, and an HTTP interceptor.

> **Scope & Disclaimer:** This write-up describes publicly observable client-side behavior of a production web application whose operator is intentionally not named. Hostnames, route names, field names, identifiers and bundle symbols have been removed or generalized. No code, scripts, tooling or working tokens are published. The goal is to share an architectural pattern and its security trade-offs with developers and defenders.

## Methodology

Observations were made through ordinary use of the public site in a standard browser, using its built-in developer tools. No credentials were used, no automation or load-generating tools were run, no other person's data was accessed, and no access control was circumvented. A small number of manually issued requests were replayed outside the browser solely to observe error behavior.


---

## 1. Architecture Overview

Rather than calling a separate `/token` or `/session` endpoint on startup, the application embeds a session token in the initial HTML document and promotes it into an HTTP header at runtime:

```text
 Browser                         CMS web host                     API host
    |   1. GET / (initial page)       |                               |
    |-------------------------------->|                               |
    |<--------------------------------|                               |
    |   HTML with token attribute     |                               |
    |   on the SPA root element       |                               |
    |                                                                 |
    |   2. Bootstrap: read attribute, store in sessionStorage,        |
    |      remove attribute from the DOM                              |
    |                                                                 |
    |   3. API request via HTTP interceptor                           |
    |      (token sent as a custom request header)                    |
    |---------------------------------------------------------------->|
    |<----------------------------------------------------------------|
    |   4. JSON response (personal fields masked server-side)         |
```

## 2. The Symptom: `HTTP 406` Instead of `401`/`403`

The API is a clean REST endpoint on a dedicated subdomain. Requests that omit the custom token header, or carry a stale or invalid one, are rejected with **`HTTP 406 Not Acceptable`** rather than `401` or `403`.

Three details initially suggested client-side signing or obfuscation:

1. The header name implies encryption (a name along the lines of `Encryption-Secret`).
2. The value is a long, high-entropy Base64URL string.
3. Requests also carry a literal `Authorization: Bearer null`, which suggests an unauthenticated guest mode paired with a separate request token.

## 3. Static Bundle Tracing

Searching the compiled Angular production bundle for the header name isolates an `HttpInterceptor` that clones every outgoing `HttpClient` request and adds a few headers. In simplified form:

```javascript
// Simplified, generic reconstruction (not original code)
intercept(req, next) {
  const token = sessionStorage.getItem("token");
  return next.handle(req.clone({
    setHeaders: { "Encryption-Secret": token /* plus locale and auth headers */ }
  }));
}
```

Despite the header name, the bundle performs **no cryptographic operations**. It does not hash or encrypt request parameters. It reads an opaque string from `sessionStorage` and forwards it.

Tracing the storage key backward leads to a bootstrap routine that reads a lowercase attribute from the app root element, writes it to `sessionStorage`, then immediately removes the attribute from the DOM.

## 4. Ephemeral DOM Scrubbing and Entrypoint Sensitivity

**Live DOM vs. wire HTML.** After hydration, inspecting the DOM in DevTools shows no trace of the token because the bootstrap routine strips the attribute. The raw initial HTML, fetched before any JavaScript runs, does contain it, alongside the standard Razor anti-forgery fields.

**Entrypoint sensitivity.** Not every route renders the bootstrap markup. Deep application routes return an HTML shell without the token attribute, while the localized root pages render the full search component with a freshly minted token and session cookies.

## 5. Anatomy of the `CfDJ8` Prefix (ASP.NET Core Data Protection)

Every observed token begins with the same five characters, **`CfDJ8`**. Decoding the Base64URL string shows the standard framing of ASP.NET Core's `IDataProtector` payloads:

| Offset | Length | Meaning |
| :--- | :--- | :--- |
| `0x00` | 4 bytes | Magic header (`09 F0 C9 F0`, which encodes to `CfDJ8`) identifying a Data Protection payload |
| `0x04` | 16 bytes | Key ID selecting the active key from the server's key ring |
| `0x14` | variable | Encrypted and authenticated payload (default scheme: AES-256-CBC with HMAC-SHA256) |

**Why a tampered or forged token fails.** Payloads are authenticated with a server-held key ring, so changing a single byte (or fabricating a token client-side) fails integrity validation on `Unprotect()`.

**Likely reasons for the 406 (inference).** Data Protection payloads are often wrapped in time-limited tickets or tied to an anti-forgery context. The 406 is therefore *probably* the API's generic rejection of an expired or mismatched token. This is an inference from the token format and the observed behavior. Server internals are not observable from outside.

## 6. Response Shape

A successful lookup returns a JSON envelope with:

- **Two views of progress.** A coarse, fixed-length list that drives a segmented progress bar (with unlabeled connector steps), and a granular event history keyed by numeric checkpoint codes. Future milestones are pre-populated with null timestamps.
- **Server-driven UI flags.** A space-delimited string of capability flags tells the frontend which panels and cards to render.
- **Server-side masking of personal fields.** For unauthenticated lookups, sender, recipient and address fields are replaced with fixed-width placeholders in the serialization layer, not hidden client-side. This is the right pattern.
- **A string-building artifact.** Text from different sources is concatenated directly with no delimiter, which suggests legacy string-building upstream.

## 7. Observations for Defenders

The token is best understood as an **anti-hotlinking and session-context token, not an authentication credential**. It is issued to any visitor who loads the public page, so its protection comes from three properties:

- **Cross-origin browser abuse (CSRF, hotlinking):** well covered. The API restricts allowed origins and requires the token, so a third-party site cannot drive the API from a visitor's browser.
- **Replaying captured requests:** reasonably covered, since tokens expire and are session-bound.
- **Non-browser clients:** not a goal of this design. Anyone who can load the public page can obtain a token, so this layer should not be counted on to limit automated clients. That job belongs to other layers, chiefly rate limiting and bot management (see recommendation 2).

None of this is a flaw in itself. The risk is architectural: teams sometimes treat this kind of token as a bot defense when it is not. Recommendations for teams using a similar pattern:

1. **Document the token's purpose** so it isn't later relied on as an access control or a bot defense.
2. **Use rate limiting as the primary defense against bots and scraping.** Limit requests per client (IP, session and token) and per looked-up identifier, with both burst and sustained thresholds. Return `429 Too Many Requests` with a `Retry-After` header so legitimate clients can back off. Add monitoring and alerting for unusual patterns, such as high-volume lookups across many different identifiers. If scraping matters to the business, layer a bot-management or challenge system on top, since a token that every visitor receives cannot do this job.
3. **Keep data minimization server-side**, as in the masking above, so that anything reachable with a guest token is already safe to expose.
4. **Return accurate status codes.** A generic `406` for token failures makes debugging harder for legitimate integrators. `401`/`403` with a stable error body is clearer.
5. **Remove the literal `Bearer null`.** Omit the `Authorization` header entirely for guest requests, or send a purpose-built guest scheme.
6. **Consider binding the token to the session cookie** so a token captured from one session cannot be reused in another.
7. **Publish a security contact** (`security.txt`) so researchers have a clear channel for reports.

## 8. Engineering Takeaways

1. **Header names are often misdirection.** A name like `Encryption-Secret` implies client-side encryption, yet static analysis shows the frontend only forwards an opaque, server-sealed payload.
2. **The live DOM is not the wire HTML.** SPAs often mutate or strip bootstrap attributes during hydration, so compare the raw initial response against the live DOM when tracing state initialization.
3. **Zero-round-trip bootstrapping works.** Rendering a short-lived token onto the SPA root removes a startup request and keeps the token out of URLs and `localStorage`, at the cost of the token being obtainable by any client that can load the page.

