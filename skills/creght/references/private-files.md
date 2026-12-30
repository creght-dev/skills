# Private Files

For images, videos, PDFs and other files that only some visitors may open:
password-protected portfolios, member content, paid downloads. Anything uploaded
with plain `creght upload` or placed under `public/` is readable by anyone who
has the URL; hiding the page or the link does not protect it.

Never work around this by encrypting files into base64 chunks under `public/`.
Every request loads the site's file list, so hundreds of chunks slow the whole
site down or take it offline.

## How it works

1. Upload: `creght upload --site_id=<pid>/<sid> --file=./photo.jpg --private`
   prints a file **id**. There is no URL. (MCP: `private_file_pre_upload`, `PUT`,
   `private_file_ack`.)
2. Store the id where the Func can read it: Func source, CMS, or a JSON table.
3. A Func checks the visitor, then returns
   `ctx.files.signUrls(ids, { expiresIn })` → `[{ id, url, expiresAt }]`.
4. The browser calls that Func and puts the URLs into `<img>` / `<video>` / links.

Also in Func: `ctx.files.upload({ filename, mimeType, base64 })` → `{ id, size }`
for content generated at runtime, and `ctx.files.delete(id)`.

`expiresIn` ends a link; the file stays and can be signed again. For a file that
should itself disappear, pass `--delete-after=10m` to the CLI or
`deleteAfter: 600` to `ctx.files.upload`: at that time links stop working,
`signUrls` answers "not found", and the file is deleted from storage. See
"Temporary files" in `references/cli.md`.

If a call answers that private files are not configured, the platform the site
is on does not offer them yet. Tell the user; do not fall back to a public upload.

## Rules

- **The access check is yours.** The platform only guarantees that a file cannot
  be opened without a link signed by the site's Func. A Func that signs without
  checking makes the files public.
- **Never sign ids sent by the browser.** `signUrls` signs any private file of
  the project. Take ids from the server side: a constant, or the record this
  visitor is allowed to see.
- **Not in `getServerSideProps`.** It throws there: links expire, and the HTML
  can be cached and served to another visitor. Call the Func from the browser.
- Store ids, never signed URLs.
- `expiresIn` is in seconds, 30–3600, default 300; the link may live up to half
  as long again. Up to 100 ids per call; one unknown id fails the whole call.
- A link works for anyone it is forwarded to until it expires. Shorten
  `expiresIn` when that matters.
- An expired link answers with a non-2xx status (not always 403). Reload links
  on `onError`, once per image, so a broken file cannot loop.
- No automatic resizing or WebP. Upload a small version next to the original and
  show that one in grids.
- Use links in `<img>`, `<video>`, `<audio>` or as downloads. Opened directly they
  may download instead of displaying, so do not embed a PDF with an `<iframe>`;
  offer it as a download. `.apk` and `.ipa` files may be refused.
- Copying a site or making it a template does not copy private files.

## Password-protected gallery

Set the password as a project secret (`GALLERY_PASSWORD`), not in source.
`backend/func/gallery.ts`:

```ts
// Ids printed by `creght upload --private`. Never accept ids from the browser:
// signUrls signs any private file of the project.
const FILES = ["<file id>", "<file id>"]
const SESSION_SECONDS = 12 * 3600
const MAX_FAILURES = 10
const LOCK_SECONDS = 15 * 60

// POST { password } to unlock.
export async function unlock(input: { password?: string }, ctx: any) {
  const failKey = "gallery:fail:" + (ctx.request.ip || "unknown")
  // Count first, compare after: parallel guesses cannot slip past the limit.
  const attempts = await ctx.cache.incr(failKey)
  if (attempts === 1) await ctx.cache.expire(failKey, LOCK_SECONDS)
  if (attempts > MAX_FAILURES) {
    ctx.response.status(429)
    return { ok: false, error: "too_many_attempts" }
  }
  const expected = process.env.GALLERY_PASSWORD
  if (!expected || input?.password !== expected) {
    ctx.response.status(401)
    return { ok: false, error: "wrong_password" }
  }
  await ctx.cache.del(failKey)
  const session = crypto.randomUUID()
  await ctx.cache.set("gallery:session:" + session, true, SESSION_SECONDS)
  ctx.cookies.set("gallery_session", session, {
    httpOnly: true, secure: true, sameSite: "Lax", path: "/", maxAge: SESSION_SECONDS,
  })
  return { ok: true }
}

// Returns fresh links; the page calls it again when a link has expired.
export async function files(input: unknown, ctx: any) {
  const session = ctx.cookies.get("gallery_session")
  if (!session || !(await ctx.cache.get("gallery:session:" + session))) {
    ctx.response.status(401)
    return { ok: false, error: "locked" }
  }
  return { ok: true, files: await ctx.files.signUrls(FILES, { expiresIn: 300 }) }
}
```

In the page component:

```tsx
import { useEffect, useRef, useState, type FormEvent } from "react"
import { invoke } from "talizen/func"

type PrivateFile = { id: string; url: string }

export function Gallery() {
  const [files, setFiles] = useState<PrivateFile[] | null>(null)
  const [error, setError] = useState("")
  const retried = useRef(new Set<string>())

  async function load() {
    try {
      const res = await invoke("gallery.files", {})
      setFiles(res.ok ? res.files : null)
    } catch {
      setFiles(null) // locked: show the password form
    }
  }
  useEffect(() => { void load() }, [])

  async function unlock(event: FormEvent<HTMLFormElement>) {
    event.preventDefault()
    const password = new FormData(event.currentTarget).get("password")
    try {
      const res = await invoke("gallery.unlock", { password })
      if (!res.ok) throw new Error(res.error)
      setError("")
      await load()
    } catch {
      setError("Wrong password, or too many attempts. Try again later.")
    }
  }

  if (!files) {
    return (
      <form onSubmit={unlock}>
        <input name="password" type="password" aria-label="Password" required />
        <button>Open</button>
        {error && <p role="alert">{error}</p>}
      </form>
    )
  }
  return files.map((file) => (
    <img
      key={file.id}
      src={file.url}
      alt=""
      loading="lazy"
      onError={() => {
        if (retried.current.has(file.id)) return
        retried.current.add(file.id)
        void load()
      }}
    />
  ))
}
```

For signed-in members, replace the password check with
`await ctx.auth.requireUser()` plus whatever decides what this user may see.

Before handing over, check in a private window: the page shows no image and no
file URL before unlocking, a wrong password is refused, and a copied link stops
working after it expires.
