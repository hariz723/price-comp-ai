# Tasks

## 1. Core Contracts and Error Taxonomy

- [ ] 1.1 Define the canonical `ProductData`, `SellerInfo`, `ProductIdentifiers`, `ExtractionError`, and `ExtractionResult` schemas/types and verify serialization unit tests pass for full, partial, and out-of-stock payloads
- [ ] 1.2 Define the `Fetcher` and `Extractor` interfaces along with the error code enum (`INVALID_URL`, `SECURITY_BLOCKED`, `TOO_MANY_REDIRECTS`, `FETCH_TIMEOUT`, `RESPONSE_TOO_LARGE`, `UNSUPPORTED_CONTENT_TYPE`, `BOT_BLOCKED`, `PRODUCT_NOT_FOUND`, `NOT_A_PRODUCT_PAGE`, `EXTRACTION_FAILED`) and verify error redaction tests omit internal IPs and stack traces

## 2. URL Validation and Canonicalization

- [ ] 2.1 Implement URL syntax, length (<=2048 chars), scheme (`http`/`https` only), and userinfo credential rejection checks, and verify unit tests TC-02, TC-03, and TC-04 pass
- [ ] 2.2 Implement URL canonicalization to strip tracking parameters (`utm_*`, `fbclid`, `gclid`, `ref`) while preserving variant query parameters (`pid`, `th`, `psc`), and verify unit test TC-01 passes

## 3. SSRF-Safe HTTP Fetcher

- [ ] 3.1 Implement dial-time IP and DNS resolution guards blocking loopback, RFC1918 private, link-local, multicast, and cloud metadata (`169.254.169.254`) addresses, and verify unit/mock-DNS tests TC-05 and TC-06 pass
- [ ] 3.2 Implement hop-by-hop redirect validation (<=5 hops, SSRF check on every `3xx` target), 10-second total timeout, 5 MB streaming body cap, and content-type filtering, and verify mock-server tests TC-07 through TC-11 pass

## 4. Platform Extractors and Metadata Fallback

- [ ] 4.1 Implement Amazon, Flipkart, and Croma HTML extractors covering identifiers (ASIN, FSN, SKU), pricing, availability, variants, and seller metadata, and verify HTML fixture tests TC-12, TC-13, and TC-14 pass
- [ ] 4.2 Implement structured-metadata fallback (`schema.org/Product` JSON-LD first, OpenGraph/meta second) and `NOT_A_PRODUCT_PAGE` / `BOT_BLOCKED` / `PRODUCT_NOT_FOUND` detection, and verify fixture tests TC-15, TC-16, TC-17, and TC-19 pass

## 5. Normalization, Sanitization, and End-to-End Pipeline

- [ ] 5.1 Implement price/currency decimal normalization, HTML/script tag stripping across text fields, and `http`/`https` image URL filtering, and verify unit test TC-18 passes
- [ ] 5.2 Wire the end-to-end extraction pipeline (`Validator -> Fetcher -> Extractor Router -> Normalizer/Sanitizer`) and verify the full TC-01 through TC-20 integration suite passes with zero live network calls
