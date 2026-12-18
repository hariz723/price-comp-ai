# Design

## Context

SmartPrice AI is currently a greenfield repository with OpenSpec configured and no runtime application code yet. See `proposal.md` for motivation and `specs/url-product-extraction/spec.md` for normative behavior requirements.

This design defines the architecture, data contracts, security boundaries, and verification matrix for the `url-product-extraction` capability as a standalone, composable pipeline that downstream price-comparison and trust-scoring modules will invoke.

## Goals / Non-Goals

**Goals:**
- Define a security-first URL validation, SSRF-hardened fetcher, and HTML extraction pipeline.
- Support deterministic platform extractors for Amazon, Flipkart, and Croma alongside a generic structured-metadata fallback (`JSON-LD` -> `OpenGraph` -> meta tags).
- Establish a canonical product attribute contract, typed error taxonomy, measurable acceptance criteria, and concrete test case matrix.

**Non-Goals:**
- Cross-platform search/matching across other retailers (separate downstream capability).
- Fraud/phishing trust scoring or seller reputation judgment beyond capturing raw seller metadata and surface extraction provenance.
- Headless browser rendering cluster infrastructure or residential proxy management (defined only as a pluggable fetcher boundary).

## Architecture Overview

```text
Submitted URL
      |
      v
+-----------------------------------+
| 1. URL Validator & Canonicalizer  |  Rejects >2048 chars, non-http(s), userinfo,
+-----------------+-----------------+  literal private/loopback/metadata IPs
                  |
                  v
+-----------------------------------+
| 2. SSRF-Safe HTTP Fetcher         |  Custom DNS resolver checks resolved IPs;
|    (hop-by-hop redirect guard)    |  enforces <=5 hops, <=10s total, <=5MB body,
+-----------------+-----------------+  and HTML/JSON-compatible Content-Type
                  |
                  v
+-----------------------------------+
| 3. Extractor Router               |  Host match -> Amazon / Flipkart / Croma
|    (Platform -> JSON-LD -> OG)    |  Fallback   -> JSON-LD -> OpenGraph/Meta
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
| 4. Normalizer & Sanitizer         |  Currency/price decimal parsing, HTML/XSS
+-----------------+-----------------+  stripping, field completeness validation
                  |
                  v
   ExtractionResult (Product | TypedError)
```

## Decisions

### Decision 1: Layered Extraction Strategy (Platform Adapter -> JSON-LD -> OpenGraph)
- **Choice**: Route known domains (`amazon.*`, `flipkart.com`, `croma.com`) to dedicated platform adapters first, falling back to `schema.org/Product` JSON-LD and then OpenGraph/HTML meta tags when platform selectors break or for unknown domains.
- **Rationale**: Major Indian retailers render critical fields (seller name, bank/MRP strikethrough, ASIN/FSN/SKU, availability) in platform-specific DOM/embedded JSON blocks not covered by OpenGraph, while generic D2C storefronts commonly expose Schema.org JSON-LD.
- **Alternatives Considered**:
  - *LLM-only HTML extraction*: High latency, high token cost, non-deterministic parsing, and prompt-injection risk from untrusted storefront HTML.
  - *Platform-only scrapers*: Fails completely on "other platforms" and breaks entirely on minor DOM selector updates without fallback.

### Decision 2: Custom Dial-Time SSRF Guard (Instead of Pre-Flight Regex/DNS Only)
- **Choice**: Validate URL syntax/scheme first, then bind DNS resolution and IP validation directly at socket connect time and on every `3xx` redirect hop.
- **Rationale**: Checking DNS before calling a standard HTTP client is vulnerable to DNS rebinding (TOCTOU) and open redirects from an allowed domain to `http://169.254.169.254/` or `http://127.0.0.1/`.
- **Alternatives Considered**:
  - *Hostname blocklist only*: Easily bypassed via IPv6 literals, decimal/hex IP encoding, DNS rebinding, or external `302` redirects.

### Decision 3: Pluggable Fetcher Interface to Isolate Anti-Bot Adaptation
- **Choice**: Separate the `Fetcher` contract (takes validated canonical URL, returns bounded raw HTML + final URL + HTTP status) from the `Extractor` contract (pure function over HTML + final URL).
- **Rationale**: Allows unit and regression tests to run deterministically against saved HTML fixtures without network calls, and allows swapping an HTTP client for a headless browser or managed scraping provider later without changing extraction or normalization logic.
- **Alternatives Considered**:
  - *Coupled fetch-and-parse per retailer*: Duplicates SSRF/timeout logic and makes offline testing brittle.

### Decision 4: Canonical Output Contract & Typed Error Taxonomy

**Normalized Product Schema (`ProductData`):**
- `submitted_url`: string (original input)
- `canonical_url`: string (redirect-resolved, tracking-stripped URL)
- `platform`: `"amazon" | "flipkart" | "croma" | "generic"`
- `identifiers`: `{ platform_id: string | null, gtin: string | null, mpn: string | null }`
- `title`: string (required, sanitized plain text)
- `brand`: string | null
- `price`: number | null (decimal; nullable when `availability == "out_of_stock"`)
- `original_price`: number | null (MRP / strikethrough price)
- `currency`: string | null (ISO 4217, e.g., `"INR"`, `"USD"`)
- `availability`: `"in_stock" | "out_of_stock" | "preorder" | "unknown"`
- `variants`: `Record<string, string>` (e.g., `{"color": "Onyx Black", "storage": "256GB"}`)
- `seller`: `{ name: string | null, seller_id: string | null, is_fulfilled_by_platform: boolean | null }`
- `images`: `string[]` (validated `http`/`https` URLs only)
- `extraction_source`: `"platform_adapter" | "json_ld" | "opengraph"`
- `warnings`: `string[]` (e.g., `["missing_brand", "missing_seller"]`)
- `extracted_at`: string (ISO 8601 UTC timestamp)

**Typed Error Codes (`ExtractionError`):**
- `INVALID_URL` (`retryable: false`): Malformed syntax, missing host, unsupported scheme, or >2048 chars.
- `SECURITY_BLOCKED` (`retryable: false`): Embedded credentials, private/loopback/metadata IP, DNS rebinding, or unsafe redirect.
- `TOO_MANY_REDIRECTS` (`retryable: false`): Exceeded 5 redirect hops.
- `FETCH_TIMEOUT` (`retryable: true`): Exceeded 10-second total fetch budget.
- `RESPONSE_TOO_LARGE` (`retryable: false`): Stream exceeded 5 MB cap.
- `UNSUPPORTED_CONTENT_TYPE` (`retryable: false`): Non-HTML/non-product binary MIME type.
- `BOT_BLOCKED` (`retryable: true`): HTTP `403`/`429` or CAPTCHA/WAF challenge detected.
- `PRODUCT_NOT_FOUND` (`retryable: false`): HTTP `404`/`410`.
- `NOT_A_PRODUCT_PAGE` (`retryable: false`): Valid HTML page lacking product title/offer evidence.
- `EXTRACTION_FAILED` (`retryable: true`): Unexpected parse failure or upstream `5xx`.

## Acceptance Criteria Summary

1. **Validation & Security**: 100% of adversarial URLs (private IPs, `localhost`, `169.254.169.254`, `file://`, `javascript:`, userinfo credentials, private-IP redirects) fail closed with zero outbound packets sent to restricted IPs.
2. **Resource Bounds**: Fetcher terminates deterministically within 10s timeout, <=5 redirects, and <=5 MB read bytes.
3. **Extraction Accuracy**: Platform adapters extract `title`, `price`/`availability`, `currency`, and `platform_id` from valid Amazon, Flipkart, and Croma fixtures; generic storefronts extract via JSON-LD or OpenGraph fallback.
4. **Sanitization**: Zero raw `<script>` or HTML tags survive in any returned text field; zero non-`http(s)` URIs survive in `images`.
5. **Error Determinism**: Every failure mode maps cleanly to the typed error taxonomy without leaking internal IPs, stack traces, or credentials.

## Verification Test Case Matrix

| ID | Category | Input / Condition | Expected Result |
|----|----------|-------------------|-----------------|
| TC-01 | URL Validation | Valid Amazon `/dp/B0XXXX` URL with `utm_source` & `ref` | Passes; tracking params stripped; `canonical_url` preserved |
| TC-02 | URL Validation | `javascript:alert(1)` or `file:///etc/passwd` | Rejected pre-fetch with `INVALID_URL` |
| TC-03 | URL Validation | URL length 2049 chars or missing hostname | Rejected pre-fetch with `INVALID_URL` |
| TC-04 | Security (SSRF) | `https://user:pass@amazon.in/dp/B0123` | Rejected pre-fetch with `SECURITY_BLOCKED` |
| TC-05 | Security (SSRF) | `http://127.0.0.1/admin`, `http://169.254.169.254/latest/meta-data/` | Rejected pre-fetch with `SECURITY_BLOCKED` |
| TC-06 | Security (SSRF) | Public domain resolving via DNS to `10.0.0.5` | Socket dial aborted; `SECURITY_BLOCKED` |
| TC-07 | Security (SSRF) | External URL returning `302` to `http://[::1]/` | Redirect blocked; `SECURITY_BLOCKED` |
| TC-08 | Fetch Bounds | Server returns 6 redirect hops | Aborted with `TOO_MANY_REDIRECTS` |
| TC-09 | Fetch Bounds | Server streams >5 MB response body | Stream aborted with `RESPONSE_TOO_LARGE` |
| TC-10 | Fetch Bounds | Server stalls past 10 seconds | Timed out with `FETCH_TIMEOUT` (`retryable: true`) |
| TC-11 | Fetch Bounds | URL returns `Content-Type: application/pdf` | Rejected with `UNSUPPORTED_CONTENT_TYPE` |
| TC-12 | Extraction | Amazon fixture (`INR 54,999`, ASIN, FBA seller) | `platform: "amazon"`, `platform_id`, numeric `price: 54999`, `currency: "INR"` |
| TC-13 | Extraction | Flipkart fixture (`pid=MOB...`, Flipkart Assured, color/storage) | `platform: "flipkart"`, `variants` populated, `seller` populated |
| TC-14 | Extraction | Croma fixture (`/p/300123`, out of stock, no active offer price) | `availability: "out_of_stock"`, `price: null`, `platform_id: "300123"` |
| TC-15 | Fallback | Unknown D2C store with `schema.org/Product` JSON-LD | Extracted with `extraction_source: "json_ld"` |
| TC-16 | Fallback | Store with OpenGraph tags only (no brand/seller) | Extracted with `extraction_source: "opengraph"`, `warnings` includes missing fields |
| TC-17 | Extraction | Blog article / homepage URL without product signals | Rejected with `NOT_A_PRODUCT_PAGE` |
| TC-18 | Sanitization | Title with `<script>alert(1)</script>Phone` & `javascript:` image | Plain `"Phone"` returned; unsafe image URL dropped |
| TC-19 | Error Handling | Platform returns `403` / CAPTCHA challenge page | Returns `BOT_BLOCKED` (`retryable: true`) |
| TC-20 | Error Handling | Internal socket exception occurs | Returns `EXTRACTION_FAILED` with internal IP/trace redacted |

## Risks / Trade-offs

- **[Anti-bot blocks on direct server IPs]** -> Isolating `Fetcher` behind an interface lets us upgrade from standard HTTP to managed/browser-based fetching without rewriting extraction logic.
- **[Retailer DOM churn breaking platform adapters]** -> Ordered fallback (`platform_adapter` -> `json_ld` -> `opengraph`) degrades gracefully instead of hard-failing when selectors shift.
- **[Variant URL ambiguity across platforms]** -> Preserving platform-specific variant query parameters (`th`, `psc`, `pid`) during canonicalization prevents collapsing distinct SKUs into one URL.
