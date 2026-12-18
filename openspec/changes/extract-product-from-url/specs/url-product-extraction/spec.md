# Spec Delta

## Purpose

Defines URL validation, security boundaries, multi-strategy extraction, attribute normalization, and error handling for extracting structured product information from e-commerce URLs.

## ADDED Requirements

### Requirement: URL Syntax and Scheme Validation
The system MUST validate submitted URLs for RFC 3986 syntax compliance, enforce a maximum URL length of 2048 characters, allow only `http` and `https` schemes, and reject URLs containing embedded userinfo credentials.

#### Scenario: Valid HTTPS e-commerce URL accepted
- **WHEN** a caller submits a well-formed `https` URL within 2048 characters for a supported or generic storefront
- **THEN** the URL passes syntactic validation and proceeds to security and canonicalization checks

#### Scenario: Unsupported or dangerous URL scheme rejected
- **WHEN** a caller submits a URL using `file://`, `javascript:`, `ftp://`, or `data:`
- **THEN** the system rejects the request before any network fetch with error code `INVALID_URL`

#### Scenario: Malformed or oversized URL rejected
- **WHEN** a caller submits an empty string, malformed URL, missing host, or a URL exceeding 2048 characters
- **THEN** the system rejects the request with error code `INVALID_URL`

#### Scenario: Embedded credentials in URL rejected
- **WHEN** a caller submits a URL containing `username:password@host` userinfo
- **THEN** the system rejects the request with error code `SECURITY_BLOCKED`

### Requirement: URL Canonicalization and Tracking Removal
The system MUST normalize validated URLs into a canonical form by removing known affiliate and tracking query parameters while preserving product and variant-identifying path segments and parameters.

#### Scenario: Tracking parameters stripped while preserving variant parameters
- **WHEN** a caller submits an e-commerce URL containing `utm_source`, `fbclid`, `gclid`, or `ref` alongside a variant parameter such as `pid` or `th`
- **THEN** tracking parameters are removed and the canonical URL retains the product path and variant parameters

#### Scenario: Shortened or tracking-redirect URL resolved safely
- **WHEN** a caller submits a valid `https` shortener URL that redirects to a canonical product URL
- **THEN** the system validates each redirect target, resolves to the final product URL, and records both `submitted_url` and `canonical_url`

### Requirement: SSRF and Private Network Protection
The system MUST block requests targeting loopback, private, link-local, multicast, or cloud metadata IP ranges across both initial URLs, DNS resolution results, and HTTP redirect targets.

#### Scenario: Direct loopback or private IP literal blocked
- **WHEN** a caller submits a URL targeting `127.0.0.1`, `localhost`, `10.0.0.1`, `192.168.1.1`, or `[::1]`
- **THEN** the system blocks the request prior to dialing with error code `SECURITY_BLOCKED`

#### Scenario: Cloud metadata endpoint blocked
- **WHEN** a caller submits a URL targeting `169.254.169.254` or IPv6 link-local `fe80::` addresses
- **THEN** the system blocks the request with error code `SECURITY_BLOCKED`

#### Scenario: DNS resolution to internal IP blocked
- **WHEN** a public-looking hostname resolves via DNS to a private, loopback, or link-local IP address
- **THEN** the system aborts the connection before transmitting an HTTP request and returns error code `SECURITY_BLOCKED`

#### Scenario: Redirect to internal network blocked
- **WHEN** an external storefront responds with a `3xx` redirect pointing to a private or loopback address
- **THEN** the system refuses to follow the redirect and returns error code `SECURITY_BLOCKED`

### Requirement: Safe Fetch Limits and Content Constraints
The system MUST enforce bounded outbound fetch limits, including at most 5 redirects, a 10-second total fetch timeout, a 5 MB maximum response payload, and HTML-compatible content-type verification.

#### Scenario: Redirect loop or excessive hops rejected
- **WHEN** a target URL redirects more than 5 times
- **THEN** the system aborts fetching and returns error code `TOO_MANY_REDIRECTS`

#### Scenario: Oversized response body aborted
- **WHEN** a target server streams a response exceeding 5 MB
- **THEN** the system terminates the stream immediately and returns error code `RESPONSE_TOO_LARGE`

#### Scenario: Network fetch timeout handled deterministically
- **WHEN** a target server fails to complete response headers or body within 10 seconds
- **THEN** the system cancels the request and returns error code `FETCH_TIMEOUT`

#### Scenario: Non-HTML document rejected
- **WHEN** a target URL returns a binary or non-HTML/non-JSON-product content type such as `application/pdf` or `image/png`
- **THEN** the system rejects the response without parsing and returns error code `UNSUPPORTED_CONTENT_TYPE`

### Requirement: Platform-Specific Product Extraction
The system MUST route URLs matching Amazon, Flipkart, or Croma domains to dedicated platform extractors capable of extracting platform-specific identifiers, pricing, availability, variants, and seller metadata.

#### Scenario: Amazon product URL extracted
- **WHEN** a caller submits a valid Amazon product page URL (such as `/dp/<ASIN>` or `/gp/product/<ASIN>`)
- **THEN** the system extracts `platform: "amazon"`, `platform_product_id` (10-character ASIN), `title`, `price`, `currency`, `availability`, and seller metadata when present

#### Scenario: Flipkart product URL extracted
- **WHEN** a caller submits a valid Flipkart product page URL containing `/p/` or `pid=`
- **THEN** the system extracts `platform: "flipkart"`, `platform_product_id` (FSN/pid), `title`, `price`, `currency`, `availability`, and seller metadata when present

#### Scenario: Croma product URL extracted
- **WHEN** a caller submits a valid Croma product page URL containing `/p/<sku>`
- **THEN** the system extracts `platform: "croma"`, `platform_product_id`, `title`, `price`, `currency`, and `availability`

### Requirement: Structured Metadata Fallback Extraction
For unsupported domains or when platform-specific selectors fail, the system MUST fall back to extracting Schema.org JSON-LD `Product` markup first, followed by OpenGraph and standard HTML meta tags, and reject pages lacking core product evidence.

#### Scenario: Generic D2C storefront extracted via JSON-LD
- **WHEN** a caller submits a valid URL from an unsupported e-commerce domain that embeds valid `schema.org/Product` JSON-LD with name and offer price
- **THEN** the system extracts the normalized product payload with `extraction_source: "json_ld"`

#### Scenario: Fallback to OpenGraph when JSON-LD is absent
- **WHEN** a product page lacks JSON-LD `Product` data but provides OpenGraph product/title/price meta tags
- **THEN** the system extracts available attributes with `extraction_source: "opengraph"` and marks missing fields as `null`

#### Scenario: Non-product webpage rejected
- **WHEN** a caller submits a valid URL pointing to a blog post, homepage, or search listing page without product title and offer signals
- **THEN** the system rejects extraction with error code `NOT_A_PRODUCT_PAGE`

### Requirement: Normalized Product Attribute Schema
The system MUST return a normalized product attribute structure containing canonical identifiers, pricing as numeric decimals with ISO 4217 currency codes, standardized availability states, variant attributes, seller metadata, and extraction provenance.

#### Scenario: Complete extraction populates normalized schema
- **WHEN** all required and optional attributes are present on a product page
- **THEN** the output contains `title`, `brand`, `price` (numeric), `original_price` (numeric or `null`), `currency` (3-letter ISO 4217 code), `availability` (`in_stock`, `out_of_stock`, `preorder`, or `unknown`), `identifiers` (`platform_id`, `gtin`, `mpn`), `variants` (map of attributes such as color, storage, size), `seller` (`name`, `seller_id`, `is_fulfilled_by_platform`), `images`, `canonical_url`, `extraction_source`, and `extracted_at`

#### Scenario: Partial extraction succeeds with explicit nulls and warnings
- **WHEN** a product page provides `title` and `price` (or confirmed `out_of_stock` status without price) but omits `brand`, `original_price`, or `seller`
- **THEN** extraction succeeds, omitted optional fields are returned as `null` or empty collections, and `warnings` lists missing optional fields

#### Scenario: Out-of-stock product retains identity without active price
- **WHEN** an in-catalog product page indicates the item is currently out of stock and omits an active offer price
- **THEN** the system returns `availability: "out_of_stock"` and `price: null` rather than failing the extraction

### Requirement: Extracted Field Sanitization
The system MUST sanitize all extracted text and URL fields by stripping HTML tags, decoding entities safely, removing executable script content, and validating image URLs before returning output.

#### Scenario: Malicious HTML or script tags stripped from product title
- **WHEN** a fetched page embeds `<script>` tags or raw HTML inside a product title, brand, or seller name
- **THEN** the extractor strips all HTML/script elements and returns plain sanitized text

#### Scenario: Unsafe image URL discarded
- **WHEN** an extracted image attribute uses a `javascript:` or `data:text/html` URI
- **THEN** the system discards that image entry and retains only valid `http`/`https` image URLs

### Requirement: Deterministic Typed Error Responses
The system MUST return structured error objects containing a machine-readable error `code`, a non-sensitive human-readable `message`, a `retryable` boolean, and `platform` metadata whenever extraction cannot complete.

#### Scenario: Anti-bot challenge or CAPTCHA detected
- **WHEN** a target platform responds with HTTP `403`/`429` or a CAPTCHA/bot-interstitial page instead of product content
- **THEN** the system returns error code `BOT_BLOCKED` with `retryable: true` and does not fabricate product attributes

#### Scenario: Product page returns HTTP 404 or removed listing
- **WHEN** a valid product URL returns HTTP `404` or `410`
- **THEN** the system returns error code `PRODUCT_NOT_FOUND` with `retryable: false`

#### Scenario: Internal network and parser details redacted from errors
- **WHEN** an internal DNS, socket, or parser exception occurs during extraction
- **THEN** the returned error object omits internal IP addresses, stack traces, and proxy credentials
