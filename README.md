# BAC-wordlist

A path/endpoint wordlist for fuzzing **Broken Access Control (BAC)** and **IDOR** issues during authorized bug bounty and penetration testing engagements. Built for use with Burp Suite Intruder, ffuf, feroxbuster, or similar tools.

5,000+ entries covering:

- Admin panel discovery (`admin/`, `backoffice/`, `superadmin/`, framework defaults)
- REST API resource nouns across modern SaaS/fintech/healthcare/mobile verticals (users, tenants, wallets, claims, patients, etc.)
- API version and trust-boundary prefixes (`api/v1/`, `api/internal/`, `bff/`, `gateway/api/`, mobile-only APIs)
- Bulk/export action suffixes (`/export`, `/dump`, `/bulk`, `/csv`)
- Privilege-escalation suffixes (`/role`, `/permissions`, `/impersonate`, `/sudo`)
- Pagination/limit-bypass query strings (`?limit=-1`, `?per_page=all`)
- Framework-specific leaks (Spring Boot Actuator, Django admin, WordPress REST, `.git`, `.env`)
- GraphQL/Swagger/OpenAPI discovery paths

## Usage

### Burp Intruder
1. Send an authenticated request to Intruder, mark the path as the payload position.
2. Payload type: Simple list → load `BAC-wordlist.txt`.
3. Grep-match on `200`, and on body strings like `email`, `role`, `"users":[`.
4. Sort by status code / response length to spot outliers.

### ffuf
```bash
ffuf -w BAC-wordlist.txt -u https://target.tld/FUZZ -H "Authorization: Bearer <token>" -mc 200,403 -fs <baseline_size>
```

### feroxbuster
```bash
feroxbuster -u https://target.tld -w BAC-wordlist.txt -H "Authorization: Bearer <token>"
```

## Methodology

A hit here confirms an endpoint **exists and is reachable** — it does not by itself confirm broken access control. To confirm an actual BAC/IDOR finding:

1. Fuzz as **User A** to find live endpoints.
2. Replay the same requests using **User B's session/token** (same privilege level) — a 200 where you expected a 403/404 is horizontal privilege escalation.
3. Replay using a **lower-privileged token** against admin-sounding endpoints — a 200 there is vertical privilege escalation.
4. For numeric/UUID object IDs, swap in another user's ID while keeping your own valid session — a 200 with someone else's data is IDOR.

## ⚠️ Authorized Use Only

This wordlist is intended **only** for:
- Assets explicitly in scope of a bug bounty program you are participating in
- Systems you own or have **written authorization** to test
- CTFs and intentionally vulnerable lab environments

Running this against any system without authorization is illegal in most jurisdictions. The author(s) assume no liability for misuse.

## Responsible Disclosure

If you find a live bulk-data or admin endpoint during testing:
- **Stop at proof-of-concept.** Capture a single record or truncated response — do not paginate through or exfiltrate full datasets.
- Report through the program's official channel immediately.
- Never access, modify, or share data beyond what's needed to demonstrate impact.

## Contributing

PRs adding new resource nouns, framework-specific paths, or suffix patterns are welcome. Please keep entries generic (no target-specific paths) and avoid duplicating entries already in SecLists where this list isn't adding value.

## License

MIT — use freely, no warranty.
