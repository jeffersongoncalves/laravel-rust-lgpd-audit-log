![Laravel Rust LGPD Audit Log](banners/laravel-rust-lgpd-audit-log.png)

# Laravel Rust LGPD Audit Log

[![Release](https://img.shields.io/github/v/release/jeffersongoncalves/laravel-rust-lgpd-audit-log?style=flat-square)](https://github.com/jeffersongoncalves/laravel-rust-lgpd-audit-log/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/jeffersongoncalves/laravel-rust-lgpd-audit-log/tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/jeffersongoncalves/laravel-rust-lgpd-audit-log/actions/workflows/tests.yml)
[![License](https://img.shields.io/github/license/jeffersongoncalves/laravel-rust-lgpd-audit-log?style=flat-square)](LICENSE.md)

The LGPD asks controllers to keep records of their processing (art. 37) and to show the measures they take (art. 6, X). This crate keeps an audit trail of who viewed, changed, deleted or anonymized personal data for [Laravel for Rust](https://laravel.com/rust), over the fields declared on [laravel-rust-lgpd](https://github.com/jeffersongoncalves/laravel-rust-lgpd).

- **Column names, never values:** the log doesn't copy the data it protects.
- **Append-only and hash-chained:** each entry carries an HMAC of the previous one. `lgpd:audit-verify` tells you if an entry was altered, removed from the middle or inserted.
- **Anonymizations are logged on their own** by the [laravel-rust-privacy](https://github.com/jeffersongoncalves/laravel-rust-privacy) engine (DSAR erasure, retention).

Rust port of [jeffersongoncalves/laravel-lgpd-audit-log](https://github.com/jeffersongoncalves/laravel-lgpd-audit-log).

> Laravel for Rust is in beta (0.x). This crate follows it and may break with it until 1.0.
>
> This crate gives you tooling. It does not make you compliant on its own.

## Installation

```toml
[dependencies]
laravel-rust-lgpd = { git = "https://github.com/jeffersongoncalves/laravel-rust-lgpd" }
laravel-rust-lgpd-audit-log = { git = "https://github.com/jeffersongoncalves/laravel-rust-lgpd-audit-log" }
```

```rust
providers.add(LgpdServiceProvider::new().model(
    ModelSpec::new("Customer", "customers")
        .field(Field::new("name"))
        .field(Field::new("email").anonymize(Strategy::Hash)),
));
providers.add(LgpdAuditLogServiceProvider); // lgpd:audit-verify
```

Set `LGPD_HASH_KEY` (see laravel-rust-lgpd). The chain falls back to `APP_KEY`; rotating the key makes older entries fail verification. Entries go to the engine's `privacy_audit_logs` table.

## Usage

Rust has no model events, so log where it happens:

```rust
use laravel_rust_lgpd_audit_log::{Entry, deleted, record, updated, viewed};
use laravel_rust_privacy::Subject;

let customer = Subject::new("Customer", customer.id);

// Shown on a screen: every declared column, or name them.
record(Entry { actor: Some(Subject::of(&user)), ..viewed(&customer, "Support ticket #42", &[])?.request(&request) }).await?;
record(viewed(&customer, "Billing", &["email"])?).await?;

// After an update: only the declared columns among the changed ones; None when there are none.
if let Some(entry) = updated(&customer, &["email", "updated_at"])? {
    record(entry).await?;
}
record(deleted(&customer)).await?;

// Anything else.
record(Entry { subject: Some(customer.clone()), columns: vec!["email".into()], ..Entry::new("exported") }).await?;
```

The IP address and user agent (`Entry::request`) are personal data, so they stay out of the hash chain and can be anonymized without breaking it.

### Verifying

```bash
your-app lgpd:audit-verify
```

`verify().await?` returns the id where the chain breaks, or `None`. The oldest entry you kept is trusted as the start of the chain, so deleting old entries from the start keeps the rest verifiable; a gap in the middle does not.

## Errors

Every function returns `laravel::Result`: a subject whose kind isn't a declared model, a missing hash key or a failed insert is an error. Differences from the PHP package: no `AuditsPersonalData` trait (no model events); call `updated`/`deleted` yourself, and the actor is passed explicitly.

## Testing

```bash
cargo test
```

On Windows, run the database tests in Docker (`rust:1`); SQLite paths on `D:\` trip the test database.

## License

The MIT License (MIT). See [LICENSE](LICENSE.md).
