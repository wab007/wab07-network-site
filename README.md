# wab07 Network — Cloudflare Pages (Admin login)

## Admin Login (randomly generated)
- Username: `wab07admin`
- Password: `jW4SV9xCxdkjhGky`

Immediately set these as **Pages environment variables** after deploy (do not leave defaults).

## Required Cloudflare setup
1) Create a Cloudflare Pages project (GitHub or direct upload).
2) Create a KV namespace (example: `wab07-posts`).
3) Pages → Settings → Functions:
   - KV binding:
     - Variable name: `POSTS_KV`
     - Namespace: your KV namespace
   - Environment variables:
     - `ADMIN_USER` = `wab07admin`
     - `ADMIN_PASS` = `jW4SV9xCxdkjhGky`
     - `AUTH_SECRET` = `Sgd928yOHt3FjUBBbHZqtDFHOfjgdf0L`  (random; can be anything long)

## How it works
- `/admin.html` authenticates with `/api/login`
- A signed HttpOnly cookie `wab07_session` is set on success
- Posting to `/api/posts` requires a valid session cookie
- Home page reads updates from `/api/posts`

## Security notes
- Change `ADMIN_PASS` whenever you suspect it leaked.
- Keep `AUTH_SECRET` long and private (rotating it logs everyone out).
