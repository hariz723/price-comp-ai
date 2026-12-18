# Proposal

## Why

SmartPrice AI compares product prices and verifies deal trustworthiness across e-commerce platforms starting from user-supplied product URLs. Without a dedicated, security-hardened extraction capability, downstream price matching, seller verification, and cross-platform comparison cannot reliably identify the target product or safely process untrusted third-party URLs.

## What Changes

- Introduce an e-commerce URL validation and canonicalization pipeline that enforces strict scheme, host, length, and SSRF protections before any outbound network fetch occurs.
- Introduce multi-strategy product extraction (platform-specific extractors for Amazon, Flipkart, and Croma, plus structured-metadata fallback via JSON-LD/Schema.org and OpenGraph/meta tags) to produce a canonical product attribute payload.
- Define a normalized product attribute schema (core identifiers, title, brand, pricing, currency, availability, variant attributes, seller metadata, images, and extraction provenance/confidence).
- Define a typed error taxonomy and partial-extraction behavior for malformed URLs, blocked/anti-bot responses, timeouts, unsupported pages, and security policy rejections.
- Define security controls, acceptance criteria, and comprehensive verification test cases covering valid extractions, partial data, error states, and adversarial URL inputs.

## Capabilities

### New Capabilities
- `url-product-extraction`: Validate and safely fetch e-commerce product URLs, extract and normalize structured product attributes across major retailers and generic storefronts, and surface deterministic security and error outcomes.

### Modified Capabilities
- (none — greenfield project with no existing specifications)

## Impact

- Establishes the foundational ingestion contract for SmartPrice AI's downstream price-comparison and trust-verification pipelines.
- Introduces a technology-agnostic extraction service/interface contract, outbound HTTP/fetcher security boundaries (SSRF guard, redirect validation, response size and timeout caps), and platform adapter boundaries for Amazon, Flipkart, Croma, and generic Schema.org/OpenGraph pages.
- No existing application code is modified (greenfield planning artifact only).
