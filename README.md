# BAC-wordlist

Path wordlist for hunting Broken Access Control and IDOR bugs. Built for Burp Intruder, ffuf, feroxbuster.

## What Broken Access Control is

The server checks who you are but not what you're allowed to touch. You get a session, and the app trusts an ID you sent instead of checking ownership server side. #1 on the OWASP Top 10, still the easiest bug class to find in most targets.

Three flavors:

IDOR: change an ID, get someone else's object.
Horizontal escalation: same privilege level, wrong person's data.
Vertical escalation: low priv user reaches admin or staff only functionality.

## Where to look

Anything with "my" in the UI, my orders, my invoices, my documents. There's an ID behind it.
Account management: email or password change, account deletion. Often trusts a user_id in the body it shouldn't.
Invite, team, and role assignment flows. Authorization logic here is usually an afterthought.
Subscription or plan gated features. Gate is often UI only, not enforced server side.
Export and bulk endpoints. Built later, less scrutinized.
Comment and review edit/delete by ID.
Unlinked admin routes found in JS bundles.
New GraphQL or v2 APIs. Less battle tested than old REST routes.

## Real examples

IDOR on a path ID:

```
GET /api/orders/8841 HTTP/1.1
Cookie: session=abc123

200 OK
{"order_id":8841,"user_id":4412,"shipping_address":"14 Birch Rd"}
```

Change the ID in Repeater:

```
GET /api/orders/8842 HTTP/1.1
Cookie: session=abc123

200 OK
{"order_id":8842,"user_id":7731,"shipping_address":"92 Maple Ave"}
```

Same session, different user's data. No ownership check.

IDOR in a POST body:

```
POST /api/account/update-email HTTP/1.1
Cookie: session=abc123
{"user_id":1042,"email":"me@mine.com"}
```

Change user_id to 1041. If that account's email changes, that's account takeover.

Unlinked admin route, found in a JS bundle:

```
GET /admin/users/export HTTP/1.1
Cookie: session=<regular non admin session>

200 OK
id,email,role
1,admin@target.tld,admin
2,jane@target.tld,user
```

No role check at all. Just never linked from the UI.

Trusted parameter instead of session identity:

```
GET /tickets/view?ticket_id=552&user=alice HTTP/1.1
Cookie: session=<alice's session>
```

Swap to user=bob, keep alice's cookie:

```
GET /tickets/view?ticket_id=552&user=bob HTTP/1.1
Cookie: session=<alice's session>

200 OK
{"owner":"bob","subject":"Billing question"}
```

App reads identity from the query param, not the session.

## How to test

Set up two accounts at the same privilege level. Browse the whole app as account A with Burp's proxy on. Replay A's history using B's session but A's object IDs. Any 200 where you expected a 403 or 404, check the body, not just the status code. Then repeat with a low priv account against admin sounding routes.

Autorize (BApp Store) automates the replay step across your whole crawl.

## Using the wordlist

About 5,000 entries. Hand picked high value statics (admin panels, Spring Boot actuator, Swagger and GraphQL introspection, framework defaults), prefix times resource combos for endpoint discovery, resource times action suffixes (export, impersonate, role, sudo), and pagination bypass query strings.

Burp Intruder: load a Repeater request with a valid session into Intruder, mark the path, Sniper attack, simple list payload loaded from this file. Grep match on email, role, admin, "users":[. Sort by status code and response length for outliers.

ffuf:
```
ffuf -w BAC-wordlist.txt -u https://target.tld/FUZZ -H "Authorization: Bearer <token>" -mc 200,403 -fs <baseline_size>
```

feroxbuster:
```
feroxbuster -u https://target.tld -w BAC-wordlist.txt -H "Authorization: Bearer <token>"
```

A hit confirms an endpoint exists, nothing more. Confirm the actual bug by swapping sessions or IDs as above.

## Rules

Only run this against scope you're authorized to test. If a bulk or admin endpoint returns real data, stop at one record as proof. Don't paginate or export the full set.

## License

MIT.
