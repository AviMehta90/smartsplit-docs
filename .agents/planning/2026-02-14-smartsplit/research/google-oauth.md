# Google OAuth: Next.js + FastAPI Architecture Research

## 1. Architecture Patterns

There are two viable patterns for Google OAuth with a Next.js frontend and FastAPI backend:

### Pattern A: Frontend-Driven OAuth (Recommended)

```
User -> Next.js -> Google OAuth consent -> Next.js callback
     -> Next.js sends Google ID token to FastAPI
     -> FastAPI verifies token, issues its own JWT
     -> Frontend stores JWT, uses it for all API calls
```

Next.js handles the OAuth flow (redirect, callback, token exchange). FastAPI never talks to Google directly -- it only receives and verifies the Google ID token, then issues its own session JWT.

### Pattern B: Backend-Driven OAuth

```
User -> Next.js -> redirects to FastAPI /auth/google
     -> FastAPI redirects to Google -> Google callback hits FastAPI
     -> FastAPI exchanges code, creates session/JWT
     -> FastAPI redirects back to Next.js with token
```

FastAPI handles the entire OAuth flow. Next.js is just a redirect intermediary. This is simpler if FastAPI is the sole authority, but creates awkward cross-origin redirects.

**Pattern A is the standard for SPA/SSR + separate API architectures.** It keeps concerns cleanly separated.

---

## 2. Next.js Side Options

### Option 1: Auth.js (NextAuth.js v5)

Auth.js (the successor to NextAuth.js) is the de facto standard for authentication in Next.js. As of v5, it supports the App Router natively and works with edge runtimes.

**How it works:**
- Built-in Google provider with zero-config OAuth flow
- Handles redirect, callback, CSRF protection, token rotation
- Stores session via JWT (default) or database adapter
- Exposes session via `useSession()` hook and `auth()` server function

**With a separate FastAPI backend:**
- Auth.js handles the Google OAuth flow entirely on the Next.js side
- On successful sign-in, use the `jwt` callback to capture the Google `id_token` and `access_token`
- Create a custom session token (or forward the Google ID token) to FastAPI
- FastAPI verifies the token and returns its own API-specific JWT

```ts
// auth.ts (Auth.js v5 config)
import NextAuth from "next-auth"
import Google from "next-auth/providers/google"

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [
    Google({
      clientId: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    }),
  ],
  callbacks: {
    async jwt({ token, account }) {
      // Capture Google tokens on initial sign-in
      if (account) {
        token.idToken = account.id_token
        token.accessToken = account.access_token
      }
      return token
    },
    async session({ session, token }) {
      // Expose tokens to the client session if needed
      session.idToken = token.idToken as string
      return session
    },
  },
})
```

**Pros:** Battle-tested, handles edge cases (CSRF, token rotation, session management), huge community.
**Cons:** Adds a layer of indirection when your real auth authority is FastAPI. Two session systems to manage (Auth.js session + FastAPI JWT).

**Docs:** [https://authjs.dev](https://authjs.dev) | [https://authjs.dev/getting-started/providers/google](https://authjs.dev/getting-started/providers/google)

### Option 2: Google Sign-In with `@react-oauth/google` (PKCE / Credential Response)

Use Google's own sign-in button/SDK. Google returns a credential (JWT ID token) directly to the frontend -- no server-side callback needed.

```tsx
import { GoogleOAuthProvider, GoogleLogin } from "@react-oauth/google"

function LoginPage() {
  return (
    <GoogleOAuthProvider clientId={process.env.NEXT_PUBLIC_GOOGLE_CLIENT_ID!}>
      <GoogleLogin
        onSuccess={(credentialResponse) => {
          // Send credentialResponse.credential (a JWT) to FastAPI
          fetch("/api/auth/google", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ token: credentialResponse.credential }),
          })
        }}
      />
    </GoogleOAuthProvider>
  )
}
```

**Pros:** Simplest approach. No server-side OAuth callback. Google handles the consent UI. ID token is sent directly to FastAPI for verification.
**Cons:** Less flexible (Google controls the UX). Limited to Google (no easy multi-provider). The `@react-oauth/google` package wraps Google Identity Services (GIS).

**Docs:** [https://developers.google.com/identity/gsi/web](https://developers.google.com/identity/gsi/web) | [https://www.npmjs.com/package/@react-oauth/google](https://www.npmjs.com/package/@react-oauth/google)

### Option 3: Manual OAuth 2.0 with PKCE

Implement the Authorization Code flow with PKCE manually. Next.js generates a code verifier/challenge, redirects to Google, handles the callback, exchanges the code for tokens.

**Pros:** Full control, no dependencies.
**Cons:** Significant boilerplate, easy to get wrong. Not recommended unless you have specific requirements.

---

## 3. FastAPI Side Options

### Token Verification (for Pattern A)

When the frontend sends a Google ID token, FastAPI just needs to verify it:

```python
# Using google-auth library (recommended)
from google.auth.transport import requests
from google.oauth2 import id_token

async def verify_google_token(token: str) -> dict:
    """Verify Google ID token and return user info."""
    idinfo = id_token.verify_oauth2_token(
        token,
        requests.Request(),
        GOOGLE_CLIENT_ID,
    )
    # idinfo contains: sub, email, name, picture, etc.
    return idinfo
```

**Package:** `google-auth` (official Google library, actively maintained).
**Docs:** [https://google-auth.readthedocs.io](https://google-auth.readthedocs.io)

### Full OAuth on FastAPI (for Pattern B)

#### Authlib

The most mature Python OAuth library. Clean API, well-maintained.

```python
from authlib.integrations.starlette_client import OAuth

oauth = OAuth()
oauth.register(
    name="google",
    client_id=GOOGLE_CLIENT_ID,
    client_secret=GOOGLE_CLIENT_SECRET,
    server_metadata_url="https://accounts.google.com/.well-known/openid-configuration",
    client_kwargs={"scope": "openid email profile"},
)

@app.get("/auth/google")
async def login_google(request: Request):
    redirect_uri = request.url_for("auth_callback")
    return await oauth.google.authorize_redirect(request, redirect_uri)

@app.get("/auth/callback")
async def auth_callback(request: Request):
    token = await oauth.google.authorize_access_token(request)
    userinfo = token.get("userinfo")
    # Create user, issue JWT, redirect to frontend
```

**Docs:** [https://docs.authlib.org/en/latest/client/fastapi.html](https://docs.authlib.org/en/latest/client/fastapi.html)

#### python-social-auth

Older, Django-centric. Works with FastAPI but not ergonomic. **Not recommended** for new projects.

#### Manual Implementation

Use `httpx` to handle the OAuth code exchange manually. Only do this if you need very fine-grained control.

### JWT Token Management

FastAPI should issue its own JWTs after verifying the Google identity:

```python
from datetime import datetime, timedelta, timezone
from jose import jwt  # python-jose

SECRET_KEY = "your-secret-key"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE = timedelta(minutes=30)
REFRESH_TOKEN_EXPIRE = timedelta(days=30)

def create_access_token(user_id: str) -> str:
    payload = {
        "sub": user_id,
        "exp": datetime.now(timezone.utc) + ACCESS_TOKEN_EXPIRE,
        "type": "access",
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def create_refresh_token(user_id: str) -> str:
    payload = {
        "sub": user_id,
        "exp": datetime.now(timezone.utc) + REFRESH_TOKEN_EXPIRE,
        "type": "refresh",
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)
```

**Note:** `python-jose` is widely used but has been in maintenance mode. `PyJWT` (`import jwt`) is a solid alternative. For new projects in 2025+, consider `PyJWT` or `joserfc` (the Authlib maintainer's newer library).

**Docs:** [https://pyjwt.readthedocs.io](https://pyjwt.readthedocs.io) | [https://jose.authlib.org](https://jose.authlib.org)

### Session Management Patterns

| Pattern | Storage | Pros | Cons |
|---|---|---|---|
| **JWT in httpOnly cookie** | Browser cookie | Secure, automatic on every request | CSRF protection needed, cookie size limits |
| **JWT in memory + refresh cookie** | Memory (access) + cookie (refresh) | XSS-safe for access token | Complexity, token lost on page refresh |
| **JWT in localStorage** | Browser localStorage | Simple | Vulnerable to XSS -- **avoid** |
| **Server-side session** | Redis/DB | Revocable, small cookie | Extra infrastructure, latency |

**Recommended:** Access JWT in httpOnly cookie or Authorization header (stored in memory), refresh token in httpOnly secure cookie.

---

## 4. Recommended Approach

### The Cleanest Pattern: Google Sign-In SDK + FastAPI Token Verification

For a Next.js + FastAPI stack where FastAPI is the source of truth:

```
┌──────────────┐    ┌─────────────────┐    ┌──────────────┐
│   Browser    │    │   Next.js App   │    │   FastAPI    │
│              │    │                 │    │              │
│  1. User clicks   │                 │    │              │
│  "Sign in    │    │                 │    │              │
│   with       │    │                 │    │              │
│   Google"    │    │                 │    │              │
│              │    │                 │    │              │
│  2. Google returns │                │    │              │
│  ID token    │───>│  3. POST        │───>│  4. Verify   │
│  (credential)│    │  /auth/google   │    │  Google ID   │
│              │    │  { token: ... } │    │  token       │
│              │    │                 │    │              │
│              │    │                 │  <─│  5. Find or  │
│  7. Store    │<───│  6. Return      │    │  create user │
│  access JWT  │    │  { access_token,│    │  Issue JWT   │
│  in memory,  │    │    refresh_tok} │    │  pair        │
│  refresh in  │    │                 │    │              │
│  httpOnly    │    │                 │    │              │
│  cookie      │    │                 │    │              │
└──────────────┘    └─────────────────┘    └──────────────┘
```

**Why this approach:**

1. **Minimal complexity.** No OAuth callbacks on either side. Google returns a signed JWT directly to the browser.
2. **FastAPI is the auth authority.** It verifies Google's token, manages users, and issues its own JWTs. No dual-session confusion.
3. **Next.js stays simple.** It's just a React app that forwards credentials. No Auth.js overhead if you don't need multi-provider or server-side session.
4. **Secure by default.** Google's ID token is cryptographically signed. FastAPI verifies it against Google's public keys.

### When to use Auth.js instead

Use Auth.js if:
- You need **multiple OAuth providers** (GitHub, Apple, etc.) -- Auth.js handles all of them uniformly
- You want **server-side session management** in Next.js (e.g., middleware-based route protection)
- You need **Next.js API routes** to be auth-aware independently of FastAPI
- Your app has **Next.js server actions** or **RSC data fetching** that needs auth context

If using Auth.js, the pattern becomes:
1. Auth.js handles Google OAuth flow
2. On sign-in, a Next.js API route or server action sends the Google ID token to FastAPI
3. FastAPI verifies and returns its own JWT
4. Store FastAPI JWT in the Auth.js session for use in API calls

---

## 5. Key Considerations

### Token Refresh

- **Google tokens:** The Google ID token expires in ~1 hour. You generally don't need to refresh it -- you only use it once during sign-in to verify identity.
- **Your JWTs:** Issue short-lived access tokens (15-30 min) and long-lived refresh tokens (7-30 days). Implement a `/auth/refresh` endpoint on FastAPI.
- **Refresh flow:** Store refresh token in httpOnly cookie. When access token expires, automatically call `/auth/refresh` before retrying the failed request (use an Axios/fetch interceptor).

### Session Persistence

- Access token in memory is lost on page refresh. Use a refresh token cookie to silently re-authenticate.
- Alternatively, store the access token in an httpOnly cookie too (simpler but slightly larger cookie overhead).
- For SSR pages in Next.js, the httpOnly cookie approach works well since cookies are sent with SSR requests automatically.

### Security Best Practices

| Practice | Details |
|---|---|
| **httpOnly cookies** | Prevents JavaScript access to tokens (XSS mitigation) |
| **Secure + SameSite=Lax** | Cookies only sent over HTTPS; basic CSRF protection |
| **CORS configuration** | Restrict FastAPI CORS to your Next.js domain only |
| **Token audience validation** | Verify `aud` claim matches your Google Client ID |
| **HTTPS everywhere** | Required for OAuth, required for secure cookies |
| **Refresh token rotation** | Issue a new refresh token on each refresh (one-time use) |
| **Rate limiting** | Rate limit auth endpoints to prevent brute force |
| **CSRF tokens** | If using cookie-based auth, add CSRF protection for mutations |

### CORS Setup (FastAPI)

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://your-nextjs-domain.com"],
    allow_credentials=True,  # Required for cookies
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## Reference Links

- Auth.js (NextAuth v5): [https://authjs.dev](https://authjs.dev)
- Google Identity Services: [https://developers.google.com/identity/gsi/web](https://developers.google.com/identity/gsi/web)
- `@react-oauth/google`: [https://www.npmjs.com/package/@react-oauth/google](https://www.npmjs.com/package/@react-oauth/google)
- `google-auth` (Python): [https://google-auth.readthedocs.io](https://google-auth.readthedocs.io)
- Authlib: [https://docs.authlib.org](https://docs.authlib.org)
- `joserfc` (modern JOSE for Python): [https://jose.authlib.org](https://jose.authlib.org)
- PyJWT: [https://pyjwt.readthedocs.io](https://pyjwt.readthedocs.io)
- FastAPI Security docs: [https://fastapi.tiangolo.com/tutorial/security/](https://fastapi.tiangolo.com/tutorial/security/)
- Google OAuth 2.0 Scopes: [https://developers.google.com/identity/protocols/oauth2/scopes](https://developers.google.com/identity/protocols/oauth2/scopes)
