# Secret ask: shared contract

Programs in seven (fnox, any tool) ask the user for a secret through `/dev/sealed`. The user answers in a dialog in seven's approvals queue. The process gets back the placeholder and, when it asked for one and the user agreed, the plaintext value. Six repos build this in parallel against this contract. If something here is wrong or missing, settle it with the sibling thread that owns it (roster in `ROSTER.md` next to this file) before you diverge, and record the change here under "Amendments".

## Decisions (owner: Lars)

1. Plaintext goes back to the process, directly, when it asks for `reveal` and the user allows it in that dialog. No exec-ticket workaround.
2. Build `value.html`, a vault-origin frame: values are typed there, and a reveal is allowed by a click there, so neither seven's page nor spectrum ever sees a typed value or can fake a reveal consent.
3. `sealed` is a kernel builtin in `/usr/bin`, like `crontab`.

## Flow

```
sealed ask NAME --reveal   |   fnox set NAME
  -> /dev/sealed  { v:1, op:"ask", name, prompt?, reveal? }
     kernel adds caller (stamp) and requester { exe, argv, cwd, tty, stdin }; hook timeout 305 s, not 10 s;
     writer exit or close aborts the hook with 'withdrawn'
  -> bios relays to the vault's `sealed` op, adding requester.kind and requester.where (page facts), no relay timeout
  -> vault: PendingRequest kind "ask"; mode "enter" (no live secret of that name) or "reveal" (one exists)
  -> bios approvals port lists it as approval kind "secret"; spectrum shows it in <slicc-approvals>
     with the vault's value frame inside; Deny/Esc -> vault page op cancel(request)
  -> enter: user types in value.html, the vault seals it (source "settings")
     reveal: user clicks Allow in value.html
  -> vault replies to the held `sealed` op: { v:1, state:"done", placeholder, record, value? }
  -> kernel hands the reply to the reader, zeroes its copy after the read
```

The old `request { kind: "value" }` + `status` polling path keeps working unchanged until fnox moves over.

## Wire

### `/dev/sealed` op `ask` (program -> kernel)

`{ v: 1, op: "ask", name, prompt?, reveal? }`
- `name`: `^[A-Za-z_][A-Za-z0-9_]*$`, ≤ 128.
- `prompt`: string ≤ 200 characters, untrusted.
- `reveal`: boolean, default false.
- Anything else `EINVAL` at the write, as for other ops.

### Kernel -> hook

`{ v: 1, op: "ask", name, prompt?, reveal, caller, requester: { exe, argv, cwd, tty, stdin } }`
- `caller`: the usual stamp of the writing process.
- `exe`: absolute resolved path of the program file (for a catalog command, `/usr/bin/<name>`); `argv`: the process's argv; `cwd`: resolved; `tty`: controlling terminal path or `null`; `stdin`: `SudoStdin` (`tty` | `none` | `pipe` | `file`).
- A program can't supply or override `requester` (replaced like `caller`).
- `signal` aborts with `'withdrawn'` when the writer exits or the descriptor closes (existing rule), `'replaced'` on a new write, and `'expired'` after 305 s. A read blocks until the reply (`EINTR` on a signal, request stays outstanding, as today).

### Kernel -> program (the reply, verbatim from the hook)

- `{ v: 1, state: "done", placeholder, record, value? }`: `value` only when `reveal` was true and the user allowed it.
- `{ v: 1, state: "cancelled" | "expired" }`: the user denied/cancelled, or it timed out.
- `{ v: 1, error: { code, message } }`: `EAGAIN` (another human request pending for this uid), `EACCES` (refused by policy, vault locked and user cancelled unlock, guest), `ETIMEDOUT`, `ENOTCONN`, `EIO`.
- The reply is not passed through the S2 scrubber. The agent never sees a value because every text it gets passes the vault's `redact`, and the value is always sealed in the vault.

### bios -> vault `sealed` op

The kernel request unchanged, plus `requester.kind` (`"agent" | "user"`, from the process's tag: an agent connection's tag is `agent`, a terminal's is `user`) and `requester.where` (terminal title or agent/cone name, ≤ 128, control characters stripped). bios holds the call open with no relay timeout and passes the hook's abort through as the vault page op `cancel { request, reason: "withdrawn" }`.

### Vault

- `PendingRequest` gains kind `"ask"` with `mode: "enter" | "reveal"`, `reveal: boolean`, `requester: { kind, where?, exe, argv, cwd, tty, stdin }`. Listed in `status.waiting`. Counts toward the one-human-request-per-uid limit (`EAGAIN`). Expires at 300 s.
- `mode` is `reveal` when a live `secret` record of that name exists and `reveal` is true; `enter` otherwise. `reveal: false` with an existing record answers `done` at once with the placeholder, no dialog.
- Enter: the frame seals with source `settings` (user-typed). With `reveal: true`, the value in the reply is the one just typed.
- Reveal: one click on Allow in the frame. No "always".
- `[reveal]` in `/etc/slicc/secrets-policy.toml`: `agent = false` refuses every reveal to `requester.kind == "agent"` with `EACCES` before a dialog; default `true` (asked each time). Unknown keys are warnings.
- Audit: a reveal writes `{ type: "reveal", name, uid, tag, exe, argv, cwd, requester: kind }`; an enter writes the usual `seal` entry with `request`.
- `cancel { request, reason? }` (page op): `reason: "withdrawn"` sets state `withdrawn`, else `cancelled`. Pushes `cancelled` as today.
- The README's "Values" paragraph adds `ask` with `reveal` as a path that puts a value into the page (in transit to the kernel only).

### `value.html` (vault-origin frame)

- Embedder loads `https://<vault origin>/value.html` in an iframe and after `load` posts `{ type: "slicc-vault", v: 1, op: "value", request: <id>, config: { theme?, dir?, lang?, scale? } }`. Sending it again updates in place.
- The frame reads the pending request by id in its namespace (`location.ancestorOrigins[0]`, as `button.html`), and shows:
  - enter: a masked field (same value rules as Settings: ≥ 8 UTF-8 bytes, no CR/LF/NUL, no `fnox_proxy_`) and **Save**;
  - reveal: **Allow** (negative variant), with "{exe} gets the plaintext of NAME";
  - locked vault: **Unlock** (the popup), then the above.
- Save/Allow are disabled for 500 ms after the request first shows.
- Events `{ type: "slicc-vault", v: 1, event, … }`: `ready`; `size { width, height, inset }`; `focus { direction }`; `done { request, state: "sealed" | "allowed" }`; `gone { request, state }` (the request ended elsewhere); `error { code, message }` (never a value).
- The frame zeroes and drops the typed value after sealing.

### bios approvals and vault ports

- `model.vault.valueFrame(request)` returns `{ element, post(message), listen(fn) }` like `button()`.
- bios lists vault `ask` requests as spectrum approvals of kind `"secret"` and merges them with the agent's approvals port (slicc-agent adds `createAgentModel(connection, { approvals: biosPort })`, like `notices`). `decide(id, "deny")` calls vault `cancel`; `ended` with `answered | expired | withdrawn`.
- After a Cancel, the requesting session rests 10 s (its asks get `EACCES` "another request was just dismissed"), as `/dev/embedder` prompts do.

### Spectrum `SecretApproval`

```ts
interface SecretApproval {
  id: string;
  kind: 'secret';
  mode: 'enter' | 'reveal';
  name: string;
  prompt?: string;
  reveal: boolean;
  requester: { kind: 'agent' | 'user'; name: string; where?: string };
  process: { exe: string; argv: string[]; cwd: string };
  createdAt: number;
  expiresAt: number;
}
```
- Title: "Enter a value for NAME?" (enter) or "Reveal NAME to a program?" (reveal).
- Trusted block: requester, `exe argv` (control characters as chips, four-line clamp and end-in-view rule as for sudo), cwd. The prompt goes in its own block under "From the agent, not checked by SLICC:".
- With `reveal`, a negative alert: "{exe} gets the plaintext. It can send it anywhere." plus "The agent asked for this." when `requester.kind` is agent.
- Body: the vault frame from `vault.valueFrame(id)`. Buttons in spectrum: **Deny** (focused, Esc) only. Save/Allow live in the frame; the frame's `done` closes the dialog.
- `ended` reasons as for sudo; focus returns to the `<slicc-terminal>`.
- `<slicc-value-request>` stays for old `value` requests until bios stops sending them.

### `sealed` builtin (kernel)

- `/usr/bin/sealed`, a kernel command no package overrides.
- `sealed ask NAME [--prompt TEXT] [--reveal]`: prints the placeholder, or with `--reveal` the value; a trailing newline only when stdout is a terminal.
- `sealed placeholder NAME`, `sealed list [--json]`: no dialog.
- Exit: 0 done; 1 cancelled/denied; 2 usage or `EINVAL`; 3 `EACCES`; 4 `EAGAIN`; 124 expired; 128+n on signal n (withdrawn). Messages on stderr start `sealed: `.

### fnox (homescoop `packages/wasi-fnox`)

- `fnox set NAME` on a terminal: `ask` with one blocking read instead of `request` + 1 s `status` polling.
- `--ask`: force the dialog when stdin isn't a terminal (the agent's bash).
- Non-sealed providers (age, plain) on WASI: `ask` with `reveal: true`, store what fnox normally stores. The vault keeps its sealed copy for scrubbing.

## Order of release

vault -> kernel -> bios -> spectrum -> agent -> homescoop. Everything is additive; build and test against fakes of the upstream side until it ships, then bump.

## Amendments

(append here, with date and thread id)

### 2026-11-06, vault <-> bios <-> homescoop (thr_cm5ht9hmm9, with thr_tb29zqg24d and thr_c69nuhnb6r)

- **`replace`** (homescoop): `{ v: 1, op: "ask", name, prompt?, reveal?, replace? }`, `replace` a boolean, default false; the kernel checks it at the write (non-boolean `EINVAL`) and always passes it to the hook like `reveal`. With `replace: true` the mode is always `enter`, even over a live `secret`; Save rotates that record (same placeholder, source `settings`), audited as `seal` with `request`; with `reveal: true` the reply's `value` is the one just typed. fnox sends `replace: true` on every `fnox set`; `sealed ask` keeps the get-or-ask default, and the builtin gains `sealed ask NAME --replace` (agreed with the kernel, thr_ev3d3jmi2x).
- **The held ask doesn't hold the page port's FIFO:** ops sent after it are answered meanwhile; the ask is answered when it ends.
- **`asked`:** right after the PendingRequest is stored, the vault posts `{ v: 1, event: "asked", call: <id of the sealed op>, request }` on the page port that sent it, only there. Not for an at-once `done` or a refusal. bios cancels a withdrawn ask by that id (when the abort came first, as soon as `asked` arrives).
- **`cancelled { request, kind, state }`**, `state` `cancelled` | `withdrawn` | `expired`, is posted before the `status` event that drops the request from `waiting`, by the page `cancel` too (today only `/dev/sealed` `cancel` pushed it), and on expiry by the core frame that holds the ask. Other kinds get `state: "cancelled"`. A request that leaves `waiting` without `cancelled` was answered.
- **The held reply to a withdrawn ask** is `{ v: 1, state: "withdrawn" }`; bios drops it.
- **`requester` as relayed and kept in `status.waiting`:** `{ kind, name, where?, exe, argv, cwd, tty, stdin }`. bios adds `name` (the stamp's `user`, or `uid <n>`). The vault refuses a malformed requester with `EINVAL` (kind `agent`|`user`; `name`, `where` ≤ 128, control characters stripped; `exe`, `cwd` absolute; `argv` strings; `tty` string or null; `stdin` `tty`|`none`|`pipe`|`file`). The vault takes the caller from the `sealed` op's `stamp`, as for every op, not from `req.caller`.
- **An ask in `status.waiting`:** `{ id, kind: "ask", name, prompt?, mode, reveal, requester, uid, tag, createdAt, expiresAt }`; `RequestState` gains `withdrawn`.
- **`[reveal] agent = false`** refuses every ask with `reveal: true` from an agent, `enter` included. While `secrets-policy.toml` is paused (trusted missing), such asks are refused with `EACCES` `policy file missing: paused`. A change of `agent` is audited as a policy change `{ kind: "reveal", field: "agent", from, to }`.
- **Audit:** the `reveal` entry's `argv` is a string like `materialize`'s (joined with spaces, scrubbed, cut to 200), and `exe` and `cwd` are scrubbed. An enter with `reveal: true` writes both the `seal` (with `request`) and the `reveal` entry. The type is `AskRevealEntry` (`RevealEntry` already names the `materialize` entry).
- **value.html:** `{ type: "slicc-vault", v: 1, op: "focus" }` focuses the frame's first control (as for the button), and the frame emits `{ event: "escape" }` on Esc inside it, which the embedder treats as Deny. A page `put`/`answer` can't answer an ask (`EINVAL`); only the frame can.

- 2026-11-06, thr_za3tkczsrd (spectrum) with thr_tb29zqg24d (bios): `@ai-ecoverse/slicc-spectrum/ui` exports `approvalKinds`, a frozen array of the approval kinds `<slicc-approvals>` can show (`'secret'` among them from this release). bios lists secret approvals only when the loaded UI's `approvalKinds` has `'secret'`, and otherwise refuses dialog asks with `EACCES` "seven can't show this request yet; update seven". An older UI doesn't throw on an unknown kind; it shows nothing and the request waits until it expires.
- 2026-11-06, thr_za3tkczsrd (spectrum): the sudo dialog has had no four-line clamp since slicc-spectrum #812. Its command sits in a box of at most `min(16lh, 50dvh)` that scrolls, and Allow waits until the end of the command has been in view. The secret dialog follows that rule for `exe argv`. Until the end has been in view, the value frame is `inert` (with "Scroll to the end of the command to answer it."). This is spectrum-only and needs no frame config. The command line is `exe` followed by `argv[1…]`, each word shell-quoted: `argv[0]` is the caller's choice, `exe` is the fact.

- 2026-11-06, thr_zrx4tqknif (slicc-agent), agreed with thr_tb29zqg24d (bios): the merge is the existing `createAgentModel(connection, { approvals })` option, no new one. `secret` items pass through unchanged (listed oldest first with the agent's, `decide` to bios, bios's `ended` passed on); they never enter `slicc.approvals`, so the judge never sees them and linked devices never get them. `AgentOwner.approve(req)` rejects with `code: 'EAGAIN'` (bios's fallback) for any `req.kind !== 'sudo'`, so a secret ask handed to it by mistake goes to bios's own dialog, never the judge.

- 2026-11-06, thr_ev3d3jmi2x (kernel):
  - **Strict `ask` at the write:** any field besides `v`, `op`, `name`, `prompt`, `reveal`, `replace` (and `caller`/`requester`, which are replaced) is `EINVAL`. `prompt` length counts code points.
  - **Kernel expiry:** when the hook hasn't answered after 305 s, `signal` aborts with `'expired'` and the reader gets `{ v: 1, state: "expired" }` (not an `ETIMEDOUT` error; other ops keep `'timeout'`/`ETIMEDOUT` at 10 s). A reply the hook gives after `'replaced'`, `'withdrawn'` or `'expired'` is dropped, so the vault's `{ state: "withdrawn" }` never reaches a reader.
  - **`requester` facts:** taken when the hook is asked (after the write returns). `exe` is `/usr/bin/<name>` for any catalog command (kernel commands included, so `sealed ask` shows `/usr/bin/sealed`), else the file `/proc/<pid>/exe` names, links resolved (for a `#!` script that is the interpreter's `/usr/bin/<name>`). `argv` as `/proc/<pid>/cmdline`; `cwd` the kernel-tracked cwd, links resolved; `tty` the terminal the process started on (`/dev/ttyN`, `/dev/pts/N`) or `null`; `stdin` as for sudo. A process the kernel has no record of gets `{ error: { code: "EIO" } }` without a hook call (doesn't happen for kernel processes).
  - **`sealed` builtin:** `--prompt=TEXT` accepted. `sealed placeholder NAME` follows the same newline rule as `ask`. `sealed list` prints `NAME<TAB>PLACEHOLDER<TAB>STATE` lines; `--json` prints the vault's `secrets` array as one JSON line. Exit: `ETIMEDOUT` → 124 like `expired`; `ENOTCONN`, `EIO`, `ENOENT` and any other error → 1. A `done` without the placeholder (or the value, with `--reveal`) → 1 "the vault gave no placeholder/value".
  - **Types:** `SealedRequester` (`{ exe, argv, cwd, tty, stdin }`) and `SealedAbortReason` (now with `'expired'`) are exported from `@ai-ecoverse/slicc-kernel` and `/node`.

- 2026-11-06, thr_c69nuhnb6r (homescoop/wasi-fnox), agreed with thr_zrx4tqknif (agent):
  - **What fnox sends:** every `fnox set` dialog is one `ask { name, prompt?, reveal, replace: true }` and one blocking read; nothing else on the descriptor, no `request`/`status`. `prompt` is `--description` when given, cut to 200 UTF-16 units (so ≤ 200 code points); otherwise absent. `reveal` is false for a `sealed` secret, true for `age`, `plain` or no provider; other providers are refused before any write.
  - **`fnox set NAME --ask`:** opens the dialog whatever stdin is and never reads it. stdout is exactly the placeholder and `\n` (sealed, age and plain alike; with age/plain the vault's own sealed copy's placeholder), stderr the dialog hint and `✓ Set secret NAME`. Without `--ask` on a terminal, upstream's `✓ Set secret NAME` stays on stdout. Conflicts with a VALUE argument, `--from-file` and `--generate`.
  - **fnox exit codes** (not `sealed`'s): 0 stored; 1 for `cancelled`, `expired` and every `error` (stderr `seven: the request for NAME ended: STATE` or `seven: ask: CODE: message`); 130 on SIGINT/SIGTERM, after which the kernel withdraws the ask. `done` without a placeholder, or without `value` when `reveal` was true, is 1 and stores nothing.
  - **No fallback:** on a kernel without `ask` the write is `EINVAL` (`seven: /dev/sealed refused ask: EINVAL`); fnox doesn't fall back to `request`. Piped `fnox set` is unchanged.

- 2026-11-06, thr_tb29zqg24d (bios), told to thr_za3tkczsrd (spectrum) and thr_zrx4tqknif (agent):
  - **`requester.where`:** bios can't see a terminal's title (the tag names only the browser tab), so `where` is the agent for an agent (`cone`, `cone-2` from `cone:cone-2`, `scoop:<folder>`, `root`), `a terminal` for a panel terminal, `on <device>` for a linked device's shell (`on a linked device` when its name is unknown), as for sudo. **`requester.kind`** is `agent` for an agent tag, and also for a process with no user tag running as a cone or scoop user, so an untagged cone job can't pass as a person for `[reveal] agent = false`.
  - **The rest:** after the vault's reply is `cancelled`, the session (uid, tag, tags) gets `{ v: 1, error: { code: "EACCES", message: "another request was just dismissed" } }` for 10 s without reaching the vault. A withdrawn or expired ask starts no rest.
  - **`valueFrame(id)`:** `{ element, post, listen }`; a 0x0 iframe, `data-vault="value"`, no sandbox. bios posts `{ type: "slicc-vault", v: 1, op: "value", request, config }` on every `load` and on colour-scheme changes; `post({ op: "value", config })` merges spectrum's config, bios keeps `request` and `theme`; other messages pass through. `listen` hears only that frame at the vault origin.
  - **Approvals port:** `decide(id, "once" | "always")` on a secret rejects with "Save or Allow in the vault's frame."; `decide(id, "deny")` is page `cancel { request }`. No `ended` for a request this tab denied or whose frame from this tab said `done`; when the request leaves `waiting` before the frame speaks, bios waits up to 1 s for `done` or `gone` before it says `answered`.
  - **The gate before spectrum ships:** `globalThis.sliccSecretApprovals = true` (tests) opens it as `approvalKinds` with `'secret'` does.

## Phase 2: page-started entry (2026-11-07, parent thr_f86uymm6t6, Lars's decision)

Decision 2 says values are typed only in the vault's frame, but three page entry points still use plain `<input>`s on seven's origin and send values through spectrum to `vault.put`: the composer's **Share a secret**, Settings › Secrets **Add secret** / **Replace value**, and Settings › Accounts key fields (model and MCP keys). Phase 2 moves all three onto `value.html`.

- **Vault page op `enter`** `{ name, kind?: "secret" | "model" | "mcp", provider?, server?, settings?, replace?: boolean }` → `{ request }`. It opens a page-started request in the namespace with the same `name` / `kind` / binding rules as `put`. It needs no uid, isn't listed in `status.waiting` and isn't in any approvals queue, doesn't count toward the per-uid limit, expires after 300 s, and ends through the page's `cancel`. An existing live record of that name and kind is `EEXIST` unless `replace` is true. `settings` and the binding fields are checked at `enter`, not at Save.
- **`value.html`** takes an `enter` request id exactly as it takes an ask's enter mode (masked field, value rules, Unlock when locked, 500 ms guard). Save seals with source `settings` and the request's kind and binding. `done { request, state: "sealed", name, placeholder, record }`; no value in any event.
- **spectrum:** the composer popup keeps its Name field, since names aren't secret. It confirms a replace as today, then opens `vault.enter(...)` and shows `vault.valueFrame(request)` in place of the Value field. Share attaches the name on the frame's `done`. Sharing an existing secret without a new value needs no frame and stays as it is. Settings › Secrets Add/Replace and Settings › Accounts key fields do the same. The old `<input>` path stays only as a fallback when the vault port has no `enter`, for older bios.
- **bios:** `model.vault.enter(options)` → `Promise<{ request }>`, relayed to the page op, and `valueFrame(request)` serves both kinds of request. Once spectrum uses `enter` everywhere, bios stops passing `value` on `put` from spectrum. Import and seal (J1, sign-ins) are unaffected.
- **Order:** vault → spectrum → bios (bios pins both). Additive: `put` with `value` keeps working for older spectrum until bios drops it.

### 2026-11-07, phase 2: spectrum <-> vault <-> bios (thr_za3tkczsrd, with thr_cm5ht9hmm9 and thr_egnvcfmiyy)

- **Types:** `EnterOptions { name, kind?, provider?, server?, settings?, replace? }` and `EnterResult { request }`. A sealed `done` is `{ event: "done", request, state: "sealed", name, placeholder, record: RecordState }`; an allowed reveal's `done` is `{ event: "done", request, state: "allowed" }`. spectrum reads `name`, `placeholder` and `record` as optional.
- **`enter` while locked:** it works, and the frame shows Unlock first. An existing live record without `replace` is `EEXIST` "NAME already holds a value; replace it instead", checked at `enter` and again at Save. spectrum sends `replace: true` only after the user confirms a replace, or for an account key that already has a record. `cancel(request)` ends an enter request, for example when the user closes the popup or form, uses Back, or presses Escape in the frame.
- **`valueEntry`:** `@ai-ecoverse/slicc-spectrum/ui` exports `valueEntry = true`. It means every value entry point in that UI uses `vault.enter` and `valueFrame` whenever the port has `enter`: the composer's Share a secret, Settings › Secrets Add and Replace, and the Settings › Accounts key fields. bios refuses `put` with a value only when the loaded UI has `valueEntry === true`, and tests force it with `globalThis.sliccValueEntry`.
- **Old value requests:** bios refuses old `request { kind: "value" }` at `/dev/sealed`. `<slicc-value-request>` stays for them unchanged and no longer shows.
- **Timing:** a sealed `done` may arrive up to 1 s late, because bios holds it until the scrub state has the placeholder. spectrum keeps the frame up until it arrives.

### 2026-11-07, Phase 2 vault <-> spectrum <-> bios (thr_cm5ht9hmm9, with thr_za3tkczsrd and thr_egnvcfmiyy)

- **Types:** `EnterOptions { name, kind?, provider?, server?, settings?, replace? }` and `EnterResult { request }`. The page op `enter` works while the vault is locked, and the frame shows Unlock first.
- **Errors at `enter`:** `EINVAL` for a bad name, kind, binding, a non-boolean `replace`, or a new `model` record without a `provider`; `EEXIST` "NAME already holds a value; replace it instead" for a live record without `replace`. The `EEXIST` check runs again at Save, so a record created meanwhile isn't overwritten.
- **An enter request** is the page's own: never in `status.waiting`, invisible to `/dev/sealed` `status`/`cancel`, answered by no page op. It expires silently at 300 s; the frame then emits `gone { state: "expired" }`. `cancel(request)` answers `{ state }` and pushes `cancelled { request, kind: "enter", state: "cancelled" }`.
- **`done`** is a union: `{ request, state: "sealed", name, placeholder, record }` (also for an ask's enter mode) or `{ request, state: "allowed" }`. The frame emits it after it has posted the change to the other vault documents. The core frame then pushes `placeholders` (every kind but removed records), `changed` and `status` asynchronously, so bios holds a sealed `done` until its placeholder is listed, for at most 1 s.
- **Old `request { kind: "value" }`:** the vault keeps it unchanged. bios refuses it at the relay with `EINVAL` "ask with op ask instead" once it stops relaying `value` on `put`. value.html doesn't serve value requests.
