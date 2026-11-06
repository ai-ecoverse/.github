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
