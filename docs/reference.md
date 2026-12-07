# Sav integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: domain registrar
- Slug: `sav`
- Class: `Modules\DomainProviders\Sav\SavRegistrar`
- Installed path: `modules/domain_providers/sav/SavRegistrar.php`

## Capabilities reported to MyBill

- `register` — register domains
- `transfer` — transfer domains
- `renew` — renew domains
- `sync` — sync expiry and status
- `nameservers` — read and save nameservers
- `privacy` — toggle WHOIS privacy
- `pricing` — import TLD pricing

## Settings

- `api_key` (password), required — API Key. Request an API key from support@sav.com and ask them to whitelist this server's IP address.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
