# ESENV Developer Contract

ESENV supplies cached facts about the current ExtendScript host (primarily Adobe Illustrator) and explicit probes for six capabilities. After loading `dist/ESENV.jsx`, the facade appears at `$.global.ESENV`. All values carry an evidence tag: `observed`, `inferred`, `documented`, or `unknown`. Missing or unreadable data is `unknown` (null value) rather than false.

## What it detects

**Stable facts** (via `read(name)` or `snapshot()`):
- host.name, host.version, host.family (inferred from name: illustrator/photoshop/indesign/after-effects/premiere-pro/bridge/incopy/audition)
- runtime.kind (ExtendScript when $ exists), runtime.languageProfile (always "ECMAScript 3-based ExtendScript"), runtime.version, runtime.build, runtime.engineName
- platform.os, platform.family (inferred from $.os: windows/macos/linux), platform.architecture (always unknown)
- locale

**Capabilities** (via `probe(name)` only):
- externalObject, socket, bridgeTalk, scriptUI (presence of the global)
- filesystem (File + Folder globals + Folder.temp.exists read-only)
- persistentEngine (opt-in sentinel that requires a second facade evaluation to confirm survival)

`snapshot()` returns a detached object with schemaVersion 1 containing every fact and the last probed capability states. `read()` returns only the primitive string value (or null). `refresh()` clears caches so the next call re-reads the host.

## What it refuses to do

- Never probes mutable capabilities during `read()` or `snapshot()`.
- Never infers architecture.
- Never tests operational support — only API surface presence.
- Filesystem probe never opens, creates, writes, or constructs File/Folder objects.
- Persistence probe is strictly opt-in, never invoked by read/snapshot, never overwrites an occupied sentinel, and the same facade cannot certify its own write.
- No eval, no arbitrary property traversal, no built-in patching beyond the single ESENV assignment, no network, no native loading, no document mutation.
- No CLI. Node build is for tests only and not treated as ExtendScript evidence.
- Does not launch Illustrator.

## Commands

```bash
npm install
npm run build:jsx          # produces dist/ESENV.jsx
npm test                   # Node tests
npm run typecheck
npm run verify             # static gate (Node + ESTC)
```

Live verification requires a running Illustrator instance reachable via COMTool:
- `npm run estc:live`
- `npm run live-verify`
- `npm run verify:engine`

## Public API (after loading dist/ESENV.jsx)

```jsx
var env = $.global.ESENV;

var name = env.read("host.name");                    // string | null
var snap = env.snapshot();                           // full record, schemaVersion 1
env.refresh();                                       // clear caches
var sock = env.probe("socket");                      // {available: Fact, ...}
```

Exact allowed names for `read` and `probe` are listed above. Any other string throws `TypeError("Unknown ESENV fact: ...")` or `TypeError("Unknown ESENV capability: ...")`.

Fact shape:
```js
{
  value: string | boolean | null,
  evidence: "observed" | "inferred" | "documented" | "unknown",
  source: string,      // e.g. "app.name", "$.global.Socket", "Folder.temp.exists"
  detail: string | null
}
```

`persistentEngine` returns unknown on the first facade (arms sentinel) and observed-true on a subsequent facade evaluation of the same bundle. The sentinel is automatically cleaned on successful observation.

## Errors and limits

Only errors are the two TypeErrors above for unknown names. No numeric codes.

Hard limits (fixed in source):
- Exactly 12 stable fact names and 6 capability names.
- Snapshot schemaVersion is permanently 1.
- One persistence arm attempt per facade (refresh does not reset the armed flag).
- Family and platform inference uses a closed list of substring tokens (first match wins).
- Architecture is always unknown.
- No string length limits, no file I/O, no timeouts inside the library.

Load `dist/ESENV.jsx` in any ExtendScript host to obtain the facade. Use the exact names and call patterns shown; the library performs no hidden side effects on `read()` or `snapshot()`.
