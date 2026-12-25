# Apollo platform

Apollo contains two collection clients and their shared quality-control system:

- **Apollo V2** — long-horizon web-task authoring and human task review.
- **Apollo PC** — consented email/calendar context collection, task authoring, human task review, and trajectory grading.
- **Apollo review backend** — concurrent task/trajectory claims, immutable review records, reporting APIs, and the live-audit gate.
- **Codex feasibility check** — a read-only skill and runner that checks task coherence plus the alignment and public-web feasibility of every rubric before human review.

## Live applications

| Application | Production URL | Source |
|---|---|---|
| Apollo V2 | https://apollo-v2-site.vercel.app | `apollo-v2/` |
| Apollo PC | https://apollo-pc-site.vercel.app | `apollo-pc/` |

Both applications expose separate **Review** and **Grade** workspaces. Review is for prompt/rubric QC. Grade is for judging an agent trajectory against each rubric and the overall task, without showing the LLM trajectory verdict to the human grader.

## Repository map

- `apollo-v2/` — web and Tauri clients, shared UI, tests, participant and reviewer instructions.
- `apollo-pc/` — personal-context web client, privacy controls, shared review/grade UI, and tests.
- `backend/` — Lambda/Express review and reporting API.
- `.agents/skills/review-live-web-feasibility/` — Codex skill contract.
- `scripts/llm_feasibility/` — resumable Codex CLI pipeline for task/rubric checks.
- `scripts/trajectory_review/` — Odysseys-compatible trajectory judging, validation, packaging, and AWS publication.
- `scripts/osworld_runner/` — author-sign-off filtering, OSWorld/Meta execution, and one-command trajectory publication.
- `QUALITY_CONTROL.md` — ownership and invariants for all QC stages.
- `docs/APOLLO_FLOW.md` — end-to-end collection and review flow.
- `docs/TURING_HANDOFF.md` — access, setup, deployment, and security checklist.
- `backend/REPORTING_API.md` — read-only data API (summary under "Reading the collected data" below).

## Local setup

Use Node 20+ and Python 3.11+.

```bash
npm install --prefix backend
npm install --prefix apollo-v2
npm install --prefix apollo-pc

python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r scripts/trajectory_review/requirements.txt
```

Run the main checks:

```bash
npm test --prefix backend
npm run typecheck --prefix apollo-v2
npm test --prefix apollo-v2 -- --run
npm run typecheck --prefix apollo-pc
npm test --prefix apollo-pc -- --run
python3 -m unittest scripts.llm_feasibility.test_run
python3 -m unittest discover -s scripts/trajectory_review -p 'test_*.py'
```

Run either web client locally:

```bash
npm run dev:web --prefix apollo-v2
npm run dev:web --prefix apollo-pc
```

## Reading the collected data

The backend has a read-only reporting API. Ask an Apollo admin for a reporting token. Tokens are issued per person and per app, can be revoked individually, and are shared through a secret manager. Each app has its own deployment, and a token works only on the app it was issued for.

| App | Tasks | Trajectories |
|---|---|---|
| Apollo V2 | `https://2fb2wkpayf.execute-api.us-east-1.amazonaws.com/reporting/tasks` | `https://2fb2wkpayf.execute-api.us-east-1.amazonaws.com/reporting/trajectories` |
| Apollo PC | `https://t1ynh195m1.execute-api.us-east-1.amazonaws.com/reporting/tasks` | `https://t1ynh195m1.execute-api.us-east-1.amazonaws.com/reporting/trajectories` |

Send the token as a bearer header, never in the URL:

```bash
export APOLLO_REPORTING_TOKEN='<your token>'
export APOLLO_REPORTING_URL='https://2fb2wkpayf.execute-api.us-east-1.amazonaws.com/reporting/tasks'
curl -sS -H "Authorization: Bearer $APOLLO_REPORTING_TOKEN" "$APOLLO_REPORTING_URL"
```

With no parameters, `/reporting/tasks` returns counts and per-task metadata: status, author, reviewer, timings, and how much QC changed. It does not return task text. Optional parameters:

- `include=content` adds the full request and rubrics, both as submitted and after human QC.
- `include=llm_flags` adds a summary of the automated feasibility check; `include=full` adds content plus the full feasibility reviews.
- `status=pending|in_review|approved|rejected` filters by state, and `task_id=<id>` fetches one task.

Responses are paged. Repeat the request with `offset` set to `page.next_offset` until it is `null`. The largest page is 5,000 rows for the default view, 150 with `content`, 200 with `llm_flags` and 25 with `full`. To pull every approved task with its content:

```bash
offset=0
while :; do
  page="$(curl -sS --get -H "Authorization: Bearer $APOLLO_REPORTING_TOKEN" \
    --data-urlencode "status=approved" --data-urlencode "include=content" \
    --data-urlencode "limit=150" --data-urlencode "offset=$offset" "$APOLLO_REPORTING_URL")"
  printf '%s\n' "$page" > "tasks-$offset.json"
  offset="$(printf '%s' "$page" | python3 -c 'import json,sys; print(json.load(sys.stdin)["page"]["next_offset"] or "")')"
  [ -n "$offset" ] || break
done
```

`/reporting/trajectories` uses the same token. It returns model runs with the human grade, filtered by `status=pending|in_review|reviewed` or `task_id`. Add `include=full` for the full run package (10 per page). `format=osworld` exports approved tasks as OSWorld tasks, and `grade=any` includes every queued task. Each rubric carries an advisory LLM verdict (`SUCCESS`, `FAILURE` or `ERROR`) next to the human grade. `ERROR` means the model call failed, not the run.

Data is rebuilt every 5 minutes; `snapshot_built_at` shows when. Rows include participant names and emails, so keep downloads on your own machine. Raw browsing history is not served by this API. The full contract is in [`backend/REPORTING_API.md`](backend/REPORTING_API.md).

## Use the Codex skill

Open this repository in Codex and ask it to use `review-live-web-feasibility`, or install the skill directory into a Codex skills location. The skill is deliberately read-only: it writes separate review artifacts and never edits, approves, rejects, or replaces an authored task.

Before a production batch, follow `.agents/skills/review-live-web-feasibility/SKILL.md`. Credentials are supplied from an approved secret store; none are committed here.

## Security boundary

This repository contains source and synthetic fixtures only. It must not contain participant exports, email/calendar records, browsing history, model-run screenshots, AWS objects, browser logs, production API keys, reviewer/reporting tokens, model-provider keys, or Chrome-extension signing keys.

This is a public, code-only repository. Production data, participant exports, browser records, model-run artifacts, and every credential remain outside Git. Application administration, AWS roles, Vercel access, and read-only reporting credentials are granted separately according to role.
