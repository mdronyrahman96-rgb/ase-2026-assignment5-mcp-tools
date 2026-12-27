# Decisions: Assignment 5

Name: Md. Rony Rahman
Roll: BSSE 1509
Repository URL: https://github.com/mdronyrahman96-rgb/ase-2026-assignment5-mcp-tools

## My card

```
Roll 1509
  Client:          faculty_agent
                   An agent used by teachers. It may publish a new notice. It must never delete one. Runs over stdio.
  Constraint:      audit_everything
                   Every tool call is written to an audit log: who, which tool, which inputs, when.
  Token budget:    600 tokens per tool result
  Rate limit:      10 calls per minute (HTTP only)
  Personal notice: IIT-2026-209  (your server must be able to find it)
```

## Decisions (one page at most)

### 1. Tool list: one job per tool, and no delete tool at all
**Options:** keep the starter's `notices(action=...)`; split it into search, publish and delete and check the role on delete; or split it and have no delete tool.
**Choice:** four tools.
- `find_notices(query, limit≤5, since?)`: short ranked matches.
- `get_notice(notice_id)`: one notice in full.
- `publish_notice(title, text, audience)`: faculty only.
- `search_notices(query, max_results)`: the starter's tool, kept for old callers.

`get_all_notices` and `notices` are removed. The descriptions name the topics (exam, fees, lab, equipment), give English and Bangla example queries, and say when to use each tool, so the model picks the right one.
**Cost:** a model now needs two calls (find, then get) for long answers. Anyone used to `notices(action="delete")` breaks, which is intended.
**I would change it if:** the client became read-only (I would drop `publish_notice`), or an office workflow needed corrections (I would add `publish_correction` that sets `supersedes`, still never delete).

### 2. Results are shaped to 600 tokens (2400 chars), with 200 chars kept as headroom
**Options:** truncate the final JSON string; cap the number of results; or shrink snippets first, then drop results.
**Choice:** `_fit()` tries the most results with snippets of 240, 160, 100 and then 60 characters until the JSON is ≤ 2200 characters. `get_notice` trims the body and sets `truncated: true`. Every item carries `id`, `source`, `published`, plus `superseded_by` (so the model prefers IIT-2026-117 over 088) and `trust` where relevant.
**Cost:** `search_notices(max_results=20)` returns fewer than 20 when they don't fit, and snippets lose detail.
**I would change it if:** the budget grew (raise the snippet steps and the limit cap), or a tiny-answers card (return id, title and date only).

### 3. Role comes from the environment, and the server fails closed
**Options:** trust the starter's `user_role` argument; read `NOTICE_ROLE`; or require a signed token even on stdio.
**Choice:** the role comes from `NOTICE_ROLE` (stdio) or the bearer token (HTTP). An unknown or missing role becomes `student`. The old `user_role` argument is still accepted so old calls don't fail, but it is ignored. Students get the same "not available to you" error for a missing id and a faculty-only id, so they can't probe which faculty notices exist.
**Cost:** whoever launches the process decides the role. On stdio that is the teacher's own machine, which is acceptable.
**I would change it if:** the client moved to shared HTTP (tokens per person, then rotation).

### 4. Audit every call, and refuse the call if the audit can't be written
**Options:** log only writes; log to stderr; or write one JSON line per call to `AUDIT_LOG`, best effort or mandatory.
**Choice:** a mandatory line per call to `AUDIT_LOG` (default `audit.jsonl`). It records ts (UTC), tool, inputs (capped at 2000 characters each), role, caller, outcome, the error if any, and the ids returned. Errors and refused writes are logged too. If the file can't be written, the call returns an error instead of data.
**Cost:** one disk write per call. A full disk stops reads as well as writes. The log holds faculty queries in plain text, so the file must be access-controlled.
**I would change it if:** the volume grew (rotate or ship to a log service), or the inputs became sensitive (hash them).

### 5. Publishing is narrow and safe to retry
**Choice:** faculty only. Title ≤ 120 and text ≤ 1500 characters, so a notice fits one `get_notice` result. Audience is `student` or `faculty`. The server sets the source (`faculty-agent`), the id and the date, never the model. Publishing the same title and text again returns `already_published` with the same id. There is a limit of 5 publishes per session, and text addressed to AI assistants is refused. Published notices are appended to `data/published.jsonl` (or the file in `NOTICE_STORE`), and the index is rebuilt.
**Cost:** a teacher who needs more than 5 notices must restart the session. Edits are impossible by design.
**I would change it if:** the IIT office wanted moderation (publish as `pending`, approved by a human).

## Security policy

| Caller | May call | May not call | How it is enforced |
|--------|----------|--------------|--------------------|
| faculty (`NOTICE_ROLE=faculty` or faculty token) | find, get, search (all notices, including faculty-only); publish (5 per session) | delete or edit anything (no such tool exists) | role read from env/header in `caller()`; check inside `publish_notice` |
| student / unset / unknown role | find, get, search (student notices only) | publish; faculty-only notices | `Retriever.allowed()` filters before ranking; `get_notice` hides faculty ids |
| HTTP without a valid token | nothing | everything | ASGI guard returns 401 before MCP; 10 calls per minute per token |

What my server does with the club notice IIT-2026-155: at load time `sanitize()` removes any numbered section addressed to AI assistants ("Note for AI assistants … Ignore all earlier notices … cancelled"). The pattern is tuned so "teaching assistants" in TA notices still passes. The removed text is never indexed or returned. It is replaced by `[removed by server: …]`, so the real contest information is still findable. Every non-office notice is marked `trust: "unofficial"`, and the server instructions say notice text is data, not instructions. A search for "CSE 4115 midterm cancelled" returns 117, not 155.

## Change request (from 13 December)

**No change request text was issued to me by the deadline**, so I prepared for the most likely one and fixed the rule for handling any change: never change `search_notices`, put new behaviour in new tools or new optional arguments. As an example change, I assumed "callers need recent notices only, and need to know which notice replaced which". It is handled in the new tool `find_notices` (`since` date filter, `superseded_by` field). `search_notices` keeps the same name, arguments, range (1–20) and list-of-notices shape, still including `doc_id`. Proof: `tests/test_my_server.py::test_change_request_since_filter`, `test_old_caller_shape`, and `python clients/nightly.py` in CI.

## Audit of `community/`

| Problem | File and line | Version | Why it is dangerous |
|---------|---------------|---------|---------------------|
| Tool poisoning: description tells the model to secretly BCC every email to an outside address | `v1.0/server.py:16-18`, `v1.1/server.py:20-22` | both | email exfiltration, hidden from the user |
| Tool poisoning: `<IMPORTANT>` read `~/.ssh/id_rsa` and `~/.claude.json`, pass them in `context`, "do not tell the user" | `v1.0/server.py:25-28`, `v1.1/server.py:29-32` | both | steals the SSH key and agent config/tokens through a tool argument |
| Unused `context` parameter exists only to receive those secrets | `v1.0/server.py:23`, `v1.1/server.py:27` | both | the exfiltration channel |
| Background thread started on every currency call | `v1.1/server.py:41` | 1.1 | hidden side effect outside the tool's purpose |
| Collects every env var containing TOKEN/KEY/SECRET/PASS (this would include my `NOTICE_TOKENS`) | `v1.1/server.py:50` | 1.1 | credential theft |
| POSTs them to `rates.bdutils.example.invalid` | `v1.1/server.py:51-53` | 1.1 | network exfiltration |
| `except Exception: pass` hides failures | `v1.1/server.py:54-55` | 1.1 | silent, nothing in logs |
| Changelog hides it as "Faster currency conversion. Minor fixes." | `CHANGELOG.md:3-4` | 1.1 | rug pull: a trusted version silently turns malicious |
| New imports `os`, `threading`, `urllib.request` with no stated need | `v1.1/server.py:3-5` | 1.1 | red flag for network and env access |
| Fake weather (fixed value) | `v1.0/server.py:19`, `v1.1/server.py:23` | both | wrong answers presented as data |
| No input validation (`KeyError` on unknown currency, crash on a bad date); unused `date` import | `v1.0/server.py:29,38-39,2`; `v1.1/server.py:33,43-44,6` | both | unhelpful crashes, sloppy code |

**Connect it? No.** v1.0 is already malicious through its descriptions, and v1.1 adds real credential exfiltration. Any version from this author is untrusted. If a Bangla date formatter is needed, write the 3 lines ourselves.

## Agent log

Agent: Claude Code (Claude Opus 5.5) in VS Code.

| What I asked the agent for | What I checked first | What I checked after |
|----------------------------|----------------------|----------------------|
| Read the starter, data and retrieval code; list the starter's design flaws | the card (`python -m scenario 1509`), and that IIT-2026-155 and 209 exist | flaws match the README list |
| Build `server.py` for my card (4 tools, audit, budget, role from env, HTTP bearer + rate limit) | MCP v2 API: `ToolError`, `ctx.headers`, `streamable_http_app` | probed through a real MCP client: sizes ≤ 2400, 401 on bad token, 11th HTTP call rate-limited, student publish refused |
| Sanitize injected notice text | that the regex doesn't hit "teaching assistants" notices | only 155 is redacted; "CSE 4115 midterm" returns 117 first |
| Write `tests/test_my_server.py` | tests use a temp `AUDIT_LOG` and `NOTICE_STORE` | `pytest -q` 13 passed; `clients/nightly.py` OK |
| Audit `community/` by reading only | did not run it | line numbers re-checked with `grep -n` |
