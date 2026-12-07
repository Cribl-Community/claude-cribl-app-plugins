# Platform notes

Facts about the platforms Cribl apps run on that a reviewer can't infer from the code alone. In step 3, include every section whose "Applies when" matches the repo in the conventions summary, and pass it to all five reviewers. These facts override general assumptions.

## Cribl App Platform
**Applies when:** the repo's `AGENTS.md` says "Cribl App Platform", or the code uses `CRIBL_API_URL` / `config/proxies.yml`.

### KV store encryption is write-only
- A value written with `PUT {CRIBL_API_URL}/kvstore/<key>?encrypted=true` **cannot be read back by the app**: a GET for that key always fails. Only the platform proxy can use it, through `headers.inject` with `kv.<key>` in `config/proxies.yml`.
- **The correct pattern:** store the secret encrypted, *plus* a separate **plaintext sentinel key** (for example `anthropicApiKeySet = "true"`) that the UI reads to know the secret has been set.
- **What this means for a review:**
  - Code that GETs an encrypted key does **not** leak it to the browser. Don't report it as credential exposure. At most it is wasted requests (minor), or a correctness bug if the code relies on the value it gets back.
  - Code that needs an encrypted value in the browser (for example, to sign requests client-side such as AWS SigV4) will receive an empty value. That is a **correctness bug**: the feature cannot work.
  - "Is it configured?" checks must use the plaintext sentinel, never a read of the secret itself.
  - A secret stored *without* `?encrypted=true` can be read by the browser. Report that as a security finding if a proxy-injection alternative exists.

### KV values must be serialized to strings
- A KV write must send a **string body**: serialize objects with `JSON.stringify(value)`, send `Content-Type: text/plain`, and `JSON.parse` the text on read.
- Do **not** PUT an object as `application/json`, and don't let a fetch helper serialize it with a JSON content type. The value won't come back as the object, so reads return an unusable string. This happened in practice: a group was saved and then failed to load with "Group undefined not found".
- **What this means for a review:**
  - Flag any KV PUT that doesn't send a `JSON.stringify`'d string as `text/plain` as a **major correctness bug**.
  - Flag any KV read that uses the response without parsing it as a correctness bug too.
  - Check backend code (scheduled or `backend/` handlers) as well as the UI.

### UI components: use Capra
- UI should be built with Capra (`@capra/core`, icons from `@capra/icons`). Examples: `RadioGroup`/`Radio`, `RadioTile`, `ToggleButtonGroup`, `SelectField`, `TextField`, `Switch`, `Table`, `Button`, `Modal`, `Toast`.
- **What this means for a review:**
  - Under **Consistency**, flag raw `<input>`, `<select>`, `<button>` and `<textarea>` elements, and hand-rolled controls, wherever a Capra equivalent exists.
  - Check props against `node_modules/@capra/core/dist/index.d.mts`.

### Fetch proxy
- External `fetch()` calls are routed through the platform proxy; only hosts/paths in `config/proxies.yml` are allowed. Proxied requests time out after 30s with no response.
- Auth headers for external APIs should be injected via `headers.inject` from encrypted KV, not added in the browser.
