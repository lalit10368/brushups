# Authentication & Authorization: A Complete Walkthrough

A bottom-up tour of every auth scheme you'll encounter as a developer — from the simplest HTTP primitives to modern enterprise SSO. Each one exists because the previous one had a flaw.

---

## 1. Basic Auth

The simplest auth scheme built into HTTP.

**How it works:** The client encodes `username:password` in Base64 and sends it in every request header.

```
Authorization: Basic dXNlcjpwYXNzd29yZA==
```

That's just `user:password` encoded — not encrypted.

The browser handles this automatically. When a server responds with `401 + WWW-Authenticate: Basic`, the browser shows a native login popup. Once you enter credentials, the browser attaches the `Authorization` header to every subsequent request automatically — no cookies, no localStorage, just the browser's internal auth cache.

If you're writing a client yourself:
```ts
const encoded = btoa('user:password')
fetch(url, { headers: { Authorization: `Basic ${encoded}` } })
```

**Problems:**
- Credentials travel on every request — safe only over HTTPS
- No logout — browser caches credentials until the tab closes
- No token expiry, no sessions

**Where it's used:** Internal tools, dev environments, legacy APIs, simple server-to-server calls where HTTPS is guaranteed.

---

## 2. Digest Auth

Same idea as Basic, but fixes the "password sent in plaintext" problem.

**How it works:** The server sends a `nonce` (a random one-time value) with the `401` response. The client hashes `username + password + nonce + HTTP method + URL` using MD5 and sends the hash — never the actual password.

```
Authorization: Digest username="user", nonce="abc123", response="<md5hash>"
```

The nonce means an intercepted hash can't be replayed — it's only valid for that specific request.

**Problems:**
- MD5 is weak by modern standards
- Server needs to store passwords in a reversible form to verify
- Same caching and logout behavior as Basic
- Doesn't protect the response body — only the credentials. (Both Basic and Digest rely on HTTPS for that.)

**Where it's used:** Router admin pages, IP cameras, embedded devices. Rarely in modern web development.

---

## 3. OAuth 1.0

Created to solve a real problem: third-party apps needing access to your data without you handing over your password.

Before OAuth, if you wanted TweetDeck to post tweets on your behalf, you'd give it your Twitter password. The app had full access, forever. No way to revoke it without changing your password.

**How it works:** Three parties — the user, your app (client), and Twitter (server). The user approves access on Twitter's own page, and Twitter issues your app a token instead of a password.

**Full request flow:**

*Step 1 — Get a temporary request token:*
```
POST https://api.twitter.com/oauth/request_token

Authorization: OAuth
  oauth_consumer_key="your_app_key",
  oauth_signature_method="HMAC-SHA1",
  oauth_timestamp="1620000000",
  oauth_nonce="abc123",
  oauth_signature="computed_hmac_signature",
  oauth_callback="https://yourapp.com/callback"
```

Twitter responds with a temporary `oauth_token` and `oauth_token_secret`.

*Step 2 — Redirect user to Twitter:*
```
https://api.twitter.com/oauth/authorize?oauth_token=temp_token_xyz
```

User approves. Twitter redirects back with a `oauth_verifier`.

*Step 3 — Exchange for a permanent access token:*
```
POST https://api.twitter.com/oauth/access_token

Authorization: OAuth
  oauth_consumer_key="your_app_key",
  oauth_token="temp_token_xyz",
  oauth_verifier="verifier123",
  oauth_signature="new_computed_signature"
```

Twitter returns the final `oauth_token` and `oauth_token_secret`.

*Step 4 — Every API call is signed:*
```
GET https://api.twitter.com/1.1/statuses/home_timeline.json

Authorization: OAuth
  oauth_consumer_key="your_app_key",
  oauth_token="final_access_token",
  oauth_signature="signature_of_this_specific_request"
```

The signature is computed by combining the HTTP method, URL, params, token, timestamp, and nonce — then HMAC-SHA1 hashing it. The server recomputes the same signature and verifies it matches.

**Why OAuth 1.0 died:**

1. **Signing every request was complex.** The signature covered the entire request — method, URL, params, encoding — in a specific order. Getting it wrong meant an opaque "invalid signature" error. Every developer had to implement this correctly in their language.

2. **HMAC is symmetric.** Both client and server share the same secret. If the server is compromised, all secrets are exposed. Asymmetric crypto (client signs with private key, server verifies with public key) would be safer — but OAuth 1.0 used HMAC for simplicity.

3. **No standard for mobile apps.** OAuth 1.0 assumed browser redirects and a server to receive the callback. Mobile apps don't have a public URL. The workarounds — custom URL schemes, embedded webviews, localhost redirect servers — were insecure, unstandardized, and fragile.

4. **The client secret can't be kept secret on a mobile device.** The secret ships inside the app binary. Anyone can decompile an APK or extract strings from an IPA and impersonate your app.

5. **No token expiry.** OAuth 1.0 tokens lived forever by default. A stolen token meant permanent access unless the user manually revoked it.

---

## 4. OAuth 2.0

Same goal as OAuth 1.0 — third-party access without sharing passwords — but completely redesigned.

**The biggest architectural shift:** OAuth 1.0 used cryptographic signatures to prove requests are legitimate. OAuth 2.0 said — HTTPS is everywhere now, let it handle transport security. Just use **bearer tokens**.

```
Authorization: Bearer eyJhbGciOiJSUzI1NiJ9...
```

No signing, no HMAC, no nonces. Whoever holds the token can use it — like cash. The tradeoff is acceptable because HTTPS makes interception practically impossible.

OAuth 2.0 is not one flow — it's a framework with multiple flows called **grant types**, each for a different scenario.

---

### Grant Type 1: Authorization Code

The classic "Login with Google" flow for web apps.

```
User → clicks "Login with Google"
     → redirected to Google with client_id, redirect_uri, scope
     → logs in on Google's page, approves
     → Google redirects back with a short-lived code
     → your server exchanges code + client_secret for tokens (server-to-server)
     → Google returns access token + refresh token
```

The code exchange happens server-to-server — never in the browser. The code is visible in the browser URL (logs, history, referrer can leak it), but it's useless without the `client_secret` which lives only on your server.

---

### Grant Type 2: PKCE (Proof Key for Code Exchange)

Pronounced "pixie." Same as Authorization Code, but designed for mobile apps that can't keep a client secret.

Instead of a static secret, the app generates two values fresh for every login:
- **Code Verifier** — a random string, kept in memory
- **Code Challenge** — SHA256 hash of the verifier

```
code_verifier  = "random_string_abc123"         // stays in app memory
code_challenge = SHA256(code_verifier)           // sent to auth server
```

The app sends the challenge upfront. When exchanging the code for a token, it sends the verifier. The server hashes the verifier and checks it matches the stored challenge.

An attacker who intercepts the code from the redirect URL still can't exchange it — they'd need the verifier, which never left the app's memory. The challenge is a one-way hash, so it can't be reversed.

---

### Grant Type 3: Client Credentials

No user involved. Machine to machine.

```
POST https://auth-server.com/token
  client_id=service_a
  client_secret=service_a_secret
  grant_type=client_credentials
```

Returns an access token. No refresh token — just request a new one when it expires. The secret is safe here because it lives on a server, not a user's device.

Used for microservices talking to each other, cron jobs calling internal APIs, service accounts in AWS/GCP.

---

### Grant Type 4: Device Flow

For devices with no browser or limited input — Apple TV, Roku, CLIs.

```
TV → requests a device_code and user_code from auth server
   → displays on screen: "Go to google.com/device, enter: ABCD-1234"
   → polls auth server every 5 seconds

User → opens phone, goes to google.com/device
     → enters ABCD-1234
     → logs in and approves

Auth server → marks device_code as approved
TV polls   → gets access token
```

The `user_code` is short and human-typeable. The `device_code` is long and secret — only the TV knows it. They both map to the same auth request on the server. The GitHub CLI (`gh auth login`) uses this flow.

---

## 5. SSO (Single Sign-On)

SSO is a **concept**, not a protocol. Log in once, access many apps without logging in again.

OAuth 2.0, OIDC, and SAML are all protocols. SSO is the *outcome* they can achieve.

A central **Identity Provider (IdP)** — Okta, Azure AD, Google Workspace — is trusted by all your apps (called **Service Providers**). When you log into the IdP, it sets a session cookie. Every time you open a new app and get redirected to the IdP, your browser sends that cookie automatically. The IdP sees you're already logged in and issues a token to the app without prompting you again.

---

## 6. SAML

The enterprise SSO protocol. Old (2002), XML-based, verbose — but still dominates corporate environments.

**The flow:**

1. You open `jira.yourcompany.com`
2. Jira redirects you to Okta with a SAML Request
3. Okta checks your session — if none, shows login page
4. You log in. Okta generates a signed XML **SAML Assertion**:

```xml
<Assertion>
  <Subject>lalit@company.com</Subject>
  <Conditions NotBefore="..." NotOnOrAfter="..." />
  <AttributeStatement>
    <Attribute Name="role">engineer</Attribute>
    <Attribute Name="department">platform</Attribute>
  </AttributeStatement>
  <Signature>...</Signature>
</Assertion>
```

5. Okta signs this with its **private key**
6. The assertion travels through your browser back to Jira
7. Jira verifies the signature using Okta's **public key** — trusts it — lets you in

Asymmetric crypto means Jira never needs Okta's private key. The assertion carries rich user attributes — roles, department, groups — useful for authorization, not just authentication.

**Why it's still alive:** Every enterprise tool supports it — Salesforce, Workday, SAP. IT departments know it. The attribute support for complex authorization rules is deep.

**Main complaint:** XML is verbose and painful to debug. A SAML issue means reading walls of Base64-encoded XML.

---

## 7. OpenID Connect (OIDC)

Built on top of OAuth 2.0 to solve one gap: **OAuth 2.0 was never designed for authentication.**

OAuth 2.0 answers: *"Can this app access this resource?"*
It does not answer: *"Who is this user?"*

An OAuth 2.0 access token tells the app it's authorized to call an API. It says nothing about who the user is — no name, no email, no profile. Different providers solved this with proprietary user info endpoints. No standard.

**OIDC standardizes identity on top of OAuth 2.0** with two additions:

**1. The ID Token** — a JWT containing user identity:
```json
{
  "iss": "https://accounts.google.com",
  "sub": "1234567890",
  "email": "lalit@gmail.com",
  "name": "Lalit Kumar",
  "picture": "https://...",
  "iat": 1620000000,
  "exp": 1620003600
}
```

**2. A standard `/userinfo` endpoint:**
```
GET /userinfo
Authorization: Bearer access_token
```

The flow is identical to Authorization Code — just add `openid` to the scope:
```
scope=openid email profile
```

Google now returns both an access token (to call Google APIs) and an ID token (your identity).

| | OAuth 2.0 | OIDC |
|---|---|---|
| Purpose | Authorization | Authentication |
| Answers | Can app access X? | Who is the user? |
| Token | Access token | ID token (JWT) |
| Use case | API access | Login / identity |

OIDC is what powers "Login with Google", "Login with GitHub", "Login with Apple."

---

## The Full Picture

```
Basic Auth          → credentials on every request, HTTPS required
Digest Auth         → hashed credentials, still legacy
OAuth 1.0           → signed tokens, 3-legged, replaced by OAuth 2.0
OAuth 2.0           → bearer tokens, multiple flows:
  ├── Authorization Code  → web apps
  ├── PKCE                → mobile apps
  ├── Client Credentials  → machine to machine
  └── Device Flow         → TVs, CLIs
SSO                 → concept: log in once, access many apps
SAML                → SSO via signed XML assertions, enterprise
OIDC                → SSO + identity layer on top of OAuth 2.0
```

Each scheme exists because the previous one left something unsolved. Understanding why each one was invented makes it much easier to choose the right one — and to debug it when it breaks.
