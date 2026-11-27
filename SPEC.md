# Pond Specification

**Version:** v0.1 (draft for approval)
**Status:** The specification is public and stable enough to implement against. The reference
implementation is **private until v0.2** and conforms to this document. Nothing in this repo runs
yet; this file is the contract, not an announcement.

Pond runs a coding agent inside a disposable VM and leaves a record of what it did that another
person can audit without watching it happen. This document specifies the interface, not the sandbox:
isolation is an implementation concern, the audit trail is the product.

A second team can implement Pond against this document without reading our code. If they cannot,
this document is wrong.

---

## 1. Scope

A conformant Pond provides:

- a command named `pond` with the eight verbs in §2 and their exit codes;
- a VM lifecycle the operator drives explicitly (`prepare`, `stop`, `destroy`), never implicitly;
- three roles and three lanes (§3) with the separation rules enforced;
- a task record on disk (§4) and an append-only event log (§5) that makes a run reconstructable;
- deny-by-default external effects (§7).

## 2. Verbs and exit codes

| Verb | Behaviour | Exit |
|---|---|---|
| `prepare` | create or verify the VM, wait for it to be ready, verify its identity marker, report | `0` ok · `78` marker/config refused · `75` retryable |
| `status [--json]` | state, marker, agent version, lanes, pins | `0` |
| `connect` | interactive PTY session as the operator | `0` |
| `exec -- <cmd...>` | non-interactive command as the operator, no TTY, stdout passthrough | the command's code |
| `stop` | stop the VM, keep it | `0` |
| `destroy` | delete the VM; requires `--yes-i-mean-it` | `2` without the flag |
| `doctor [--json]` | skills, roles, lanes, pins, lockfile | `0` healthy · `1` findings |
| `init <path>` | onboard a project | `0` · `2` usage |

Global: `0` success · `1` error · `2` usage · `75` retry later · `78` configuration or identity
refused. Human output on stdout, diagnostics on stderr. `exec` is the transport contract every other
consumer depends on; changing its shape is a breaking change (§8).

**Verification is exact.** `prepare` compares the VM's identity marker by exact string equality.
Any difference, unreadable marker, or missing marker means it refuses to reuse the VM and exits `78`.
No repair, no migration, no "close enough".

## 3. Roles and lanes

Three roles, three lanes, fixed vocabulary.

| Lane | `reasoning_effort` | Default role |
|---|---|---|
| `deepseek_fast` | `none` | worker |
| `custom_deepseek` | `high` | lead |
| `deepseek_max` | `max` | reviewer (consequential; `custom_deepseek` for routine review) |

Role separation is normative: `worker` never accepts, `reviewer` never edits, `lead` never reviews
its own work. An `acceptance` record must name an implementer and a reviewer that are different
sessions.

Lane definitions belong to a separate skills distribution and are referenced here, never redefined.

## 4. Task record

One directory per task, `task-id` matching `^[a-z0-9][a-z0-9-]{2,40}$`, containing at minimum:

```text
contract.md              outcome, scope, allowed paths, acceptance, stop conditions, reviewer
diff.patch               the exact change under review
review-implementation.md independent review of the result
acceptance.md            verdict: criteria met or not, limitations, next step
events.jsonl             machine log (§5)
STATUS.json              machine state (§6)
```

A record must be reconstructable without the transcript: a reader with only this directory can say
what was asked, what changed, who judged it, and whether it passed.

## 5. Events (`events.jsonl`)

One JSON object per line, UTF-8, newline terminated, append-only.

| Field | Type | Required | Notes |
|---|---|---|---|
| `seq` | int | yes | monotonic per task, starts at 1 |
| `ts` | string | yes | RFC3339 UTC |
| `task` | string | yes | task id (§4) |
| `actor` | string | yes | `lead` · `worker` · `reviewer` · `system` |
| `event` | string | yes | `session_start` · `session_end` · `tool_call` · `file_edit` · `stage_enter` · `stage_exit` · `stop` · `status_change` · `error` |
| `lane` | string | no | one of §3 |
| `session_id` | string | no | provider session id when available |
| `payload` | object | no | event-specific, after redaction |

**Redaction is mandatory.** Values matching `sk-[A-Za-z0-9_-]{10,}`, `ghp_[A-Za-z0-9]{10,}`,
`glpat-`, or any environment variable named `*_KEY`, `*_TOKEN`, `*_SECRET` are replaced with
`[redacted]`, keys matched case-insensitively.

**Torn writes are tolerated.** A crash may lose the final line; readers must skip a trailing line
that does not parse, and must not discard the file.

## 6. `STATUS.json`

```json
{
  "task": "e2e-001",
  "state": "draft",
  "updated_at": "2026-11-04T22:31:00Z",
  "owner": "lead",
  "criteria": [{"id": "C1", "text": "...", "met": false, "evidence": ""}],
  "open_items": [],
  "blocked_reason": null
}
```

States in order: `draft → planned → reviewed → frozen → implementing → implemented →
reviewed_result → accepted | rejected`, with `blocked` reachable from any state. Only `lead` moves a
task to `accepted`; only `reviewer` moves it to `reviewed_result`; `blocked` requires a non-null
`blocked_reason`.

## 7. External effects

Default deny. `push`, `deploy`, `publish`, `release`, credential changes and any third-party network
write require both an explicit `--allow-external` flag and a human acknowledgement line in
`acceptance.md` naming the action. The environment default is `POND_ALLOW_EXTERNAL=0`.

## 8. Versioning

`v0.x` may break; `v1.0` freezes the verb table, exit codes, event field names and `STATUS.json`
states. Additions to `event` vocabulary are `v1.x`; removing or renaming a verb, exit code, field or
state is `v2`.

## 9. What this does not specify

Deliberately out of scope, and named so nobody assumes otherwise:

- the VM provider, image, cloud-init, and how isolation is achieved;
- model providers, credentials, or where API keys live;
- the contents of role prompts and skills, beyond the separation rules in §3;
- any UI, dashboard, or menu-bar surface (there is none; the terminal is the surface);
- performance, concurrency across ponds, or multi-tenant operation;
- the guest identity marker's file format — `prepare` must verify one, the shape is ours.

## 10. Conformance

To claim conformance, an implementation must pass, against this document:

1. eight verbs, with the exit codes in §2, including `destroy` refusing without `--yes-i-mean-it`;
2. `prepare` refusing a VM whose identity marker does not match exactly, exiting `78`;
3. a task directory in the §4 shape, containing only files a reader needs;
4. an `events.jsonl` that parses line by line, starting at `seq` 1, with no secret surviving
   redaction;
5. a `STATUS.json` that never reaches `accepted` without a distinct reviewer;
6. denial of an external effect when `--allow-external` is absent.

Every clause above is observable from the outside. That is the point.
