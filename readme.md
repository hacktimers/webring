# hacktime webring

The hacktime webring stitches members' personal sites into one loop. Everyone in the club is
listed in [`webring.json`](webring.json); visitors can walk the ring with previous / next /
random links and browse the whole crew at **<https://webring.hacktime.in>**.

The server is a small Go HTTP server compiled to WebAssembly and run as a
[Cloudflare Worker](https://developers.cloudflare.com/workers/) using
[`syumai/workers`](https://github.com/syumai/workers).

## Project structure

```
main.go          # HTTP server: directory, JSON, redirect + random routes
webring.json     # the ring: array of members
index.html       # directory page template (theme, search, shuffle)
go.mod/go.sum    # Go module
package.json     # build / dev / deploy scripts
wrangler.jsonc   # Cloudflare Worker config
.github/workflows/deploy.yml  # auto-deploy on push to main
```

## Join the ring

Membership is one JSON object. Append yourself to [`webring.json`](webring.json) and open a
pull request:

```json
{
  "name": "your-name",
  "gh": "your-github-username",
  "url": "https://your-site.com"
}
```

- `name` must be unique. Use the same value in your prev/next links (it is case-sensitive).
- `gh` is your GitHub username, used for the avatar. Leave it as `""` to fall back to a letter avatar.
- `url` is the absolute URL to your site.

Organizers are shown in a separate section. To mark someone as an organizer, add their
lowercased `name` to the `organizerNames` map in [`main.go`](main.go).

## Add prev / next / random to your site

The ring lives at `https://webring.hacktime.in`. Drop these links into your site, replacing
`your-name` with your exact `name` from `webring.json`:

```html
<a href="https://webring.hacktime.in/redirect?from=your-name&dir=prev">← previous site</a>
<a href="https://webring.hacktime.in/random">random site</a>
<a href="https://webring.hacktime.in/redirect?from=your-name&dir=next">next site →</a>
```

The ring wraps around: the first member's `prev` is the last member, and the last member's
`next` is the first.

## API

| Route                                   | Description                                      |
| --------------------------------------- | ------------------------------------------------ |
| `GET /`                                 | Member directory page                            |
| `GET /webring`                          | The full ring as JSON                            |
| `GET /redirect?from=NAME&dir=next`      | 302 redirect to the next site (`dir=prev` works too) |
| `GET /random`                           | 302 redirect to a random site                    |

All API responses send permissive CORS headers so they can be fetched from any member site.

## Local development

Requirements: [Go](https://go.dev/dl/) and [pnpm](https://pnpm.io/) (or npm).

```sh
pnpm install
pnpm run dev
```

`pnpm run dev` runs the server natively with `go run .` at <http://localhost:9900>. It starts
in a moment and is the recommended way to edit `webring.json`, `main.go`, or `index.html`
(restart the process to pick up changes).

To test inside the actual Workers runtime:

```sh
pnpm run dev:worker
```

This builds the WASM bundle once and then runs `wrangler dev` at <http://localhost:8787>.
**Stop it before rebuilding** (see the troubleshooting note below).

## Build

```sh
pnpm run build
```

Outputs the Worker bundle to `dist/` (`worker.mjs`, `app.wasm`, `wasm_exec.js`, `runtime.mjs`).

## Deploy

Deployment uses Wrangler and Cloudflare Workers. The worker is routed to
`webring.hacktime.in` through the `hacktime.in` zone in [`wrangler.jsonc`](wrangler.jsonc).

1. Confirm the domain/route in [`wrangler.jsonc`](wrangler.jsonc) matches your Cloudflare zone.
2. Log in locally with `pnpm exec wrangler login`, then run:

   ```sh
   pnpm run deploy
   ```

   This builds the bundle and deploys it.

Deploys also run automatically on every push to `main` via
[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml). Add a repository secret named
`CLOUDFLARE_API_TOKEN` with a Cloudflare API token that can edit Workers.

## Customization

- **Look and feel**: edit the CSS and markup in [`index.html`](index.html). The directory
  cards and member count are injected where the `<!--ORGANIZERS-->`, `<!--MEMBERS-->`, and
  `<!--COUNT-->` placeholders are.
- **Organizers**: update `organizerNames` in [`main.go`](main.go).
- **Domain / routes**: the route is `webring.hacktime.in` in [`wrangler.jsonc`](wrangler.jsonc);
  update it there if the domain ever changes.

## Troubleshooting

**`wrangler dev` crashes with `Received signal #6: Aborted` or `#11: Segmentation fault`**

This is an upstream `workerd` bug triggered by hot-reloading the compiled Go/WASM worker. It
is not caused by the webring code. Rebuilding `app.wasm` while `wrangler dev` is running can
crash the runtime after several reloads.

Workarounds:

- Use `pnpm run dev` for day-to-day edits (native server, no `workerd`).
- With `pnpm run dev:worker`, stop the process before rebuilding, then start it again.
