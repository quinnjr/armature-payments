# Changelog — `armature-payments`

All notable changes to this crate will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this crate adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Earlier changes are recorded in the workspace [`CHANGELOG.md`](../CHANGELOG.md).

## [Unreleased]

## [0.5.0] - 2026-12-04

### Changed

- Requires `armature-log` 0.4.
- **Breaking:** replaced `chrono` with `time` 0.3 (`chrono` is unmaintained, RUSTSEC-2026-0543). Public API changes (every `chrono::DateTime<Utc>` became `time::OffsetDateTime`, always UTC):
  - `Charge::created_at`, `Refund::created_at`, `Customer::created_at`, `PaymentMethod::created_at`, `Invoice::created_at`, `WebhookEvent::created_at`: `DateTime<Utc>` → `OffsetDateTime`.
  - `Subscription::{current_period_start, current_period_end, trial_end, canceled_at, created_at}` and `Invoice::due_date`: `Option<DateTime<Utc>>` → `Option<OffsetDateTime>`.
  - `StripeProvider::with_webhook_tolerance(chrono::Duration)` → `with_webhook_tolerance(std::time::Duration)`.

  The serde wire format is unchanged: timestamps are still written byte-for-byte as chrono wrote them (RFC 3339 in UTC with a `Z` suffix and a 0/3/6/9-digit fraction, `null` for an absent optional one), any RFC 3339 value is accepted on input and normalized to UTC, and a missing optional timestamp still deserializes as `None`. To migrate, add `time = "0.3"` to your `Cargo.toml`, replace `chrono::DateTime<Utc>` with `time::OffsetDateTime`, `Utc::now()` with `OffsetDateTime::now_utc()`, `.timestamp()` with `.unix_timestamp()`, and pass the webhook tolerance as a `std::time::Duration` (e.g. `Duration::from_secs(300)`).

- Raised the MSRV to Rust 1.100 (`rust-version = "1.100"`); the CI MSRV job now checks on 1.100.0.

### Fixed

- Stripe webhook verification no longer overflows (a panic in debug builds) on an extreme signed timestamp such as `t=-9223372036854775808`; the age check saturates and the webhook is rejected.
- A PayPal token response with an absurd `expires_in` (e.g. `u64::MAX`) no longer overflows when computing the token's expiry; the expiry saturates.

## [0.4.0] - 2026-10-17

### Changed

- **Sibling requirements follow the security-hardening release train (breaking).**
  `armature-log` 0.2 → 0.3. Those releases change public APIs and secure-by-default behaviour
  (see each crate's CHANGELOG); this crate's minor moves with them so a
  downstream build can't mix it with the previous sibling releases. No code
  changes in this crate.

## [0.3.2] - 2026-09-15

### Changed

- Dependencies upgraded: `quick-xml` 0.42, `base64` 0.23, `tokio` 1.53, `uuid` 1.26, `rust_decimal` 1.43. The Braintree webhook XML parser now handles the separate entity-reference events that quick-xml 0.42 emits. Each text run is still trimmed as a whole and then unescaped, so `a &amp; b` keeps its spaces and unknown entities are still rejected.

## [0.3.1] - 2026-08-04

### Fixed

- Requirements on sibling armature crates name a minor instead of `0`. Under
  Cargo's 0.x rules `version = "0"` matches any release ever made, and edition
  2024 selects the MSRV-aware resolver, so a consumer declaring an older
  `rust-version` was handed the oldest version satisfying it — resolving
  `armature-core = "0"` on Rust 1.89 produced `armature-core 0.2.3` while an
  explicit `armature-core = "0.8"` elsewhere in the same graph pulled 0.8.2.
  Two copies of core, and a build failing on symbols the older one lacks. Each
  0.x minor in this family is a breaking change, so the requirement now names
  one. No API change.
