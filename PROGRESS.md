# SkillChain — Project Log

**Last updated:** 16 November 2026

This file records what SkillChain is, how the design arrived at its current shape, what
has actually been built, and what happens next. It is the document to read first when
returning to this project after a break.

---

## Status at a glance

| | |
|---|---|
| **Phase** | K, the documents: six of ten merged in #8, four still to write, and four of the merged ones to correct (§6) |
| **Next action** | Cut `feature/remaining-project-docs` from `main` and work through §6, corrections first |
| **Branch** | `main`. Phase K goes on a new branch cut from it. `git status -sb` shows whether any commit is still unpushed |
| **Merged so far** | 8 pull requests, plus the attestation, pipeline, route and sign-in work that went straight to `main` (§3) |
| **Tests** | 366 passing (`pytest`, about 20 s) |
| **Runtime** | Python 3.14.6 · FastAPI 0.136 · SQLAlchemy 2.0 · PostgreSQL 18 (Docker) · git 2.49 |
| **Working endpoints** | The whole API: OAuth and `/auth/me`, profile settings, the project routes, the public profile, report and attestation routes, and the well-known signing key |
| **Not yet built** | `docs/` 06 wireframes, 08 testing, 09 verifying a report, 10 authorship signals |
| **Known defects** | Six, none blocking; listed in §7 with file and line |

---

## 1. What SkillChain is

A developer submits a GitHub repository together with the skills they claim it
demonstrates. SkillChain reads the repository, asks an LLM to assess each claimed skill,
and produces a report in which **every verdict cites a specific file and line range**. The
report is then signed and published to an append-only log so a third party can verify it
independently.

**The problem.** A CV claims skills; a GitHub link supposedly proves them. The recruiter
screening the application cannot read the code — from lack of time or lack of technical
depth — so the claim goes unverified and the link goes unclicked. Existing AI screening
tools make this worse by returning an unexplained score.

**The objective.** Turn a repository into an evidence-backed skill assessment that is
readable in seconds, checkable line by line, reproducible, and verifiable without trusting
SkillChain's servers.

---

## 2. How the design got here

The project began as an AI-verified skills platform that minted **soulbound NFT badges on
Monad testnet**, gated behind MetaMask wallet signing, with human peer review before
issuance. Four rounds of questions reshaped it. Each decision and its reasoning:

### 2.1 Human peer review — removed

The AI verdict is final. The `Review` model and `/reviews` router are gone. This removes
an entire reviewer-permissions subsystem that the `User` model had no fields to support.

### 2.2 Badges — removed entirely

There is no badge, credential, certificate or NFT object in the system. The output is the
**report** plus an aggregated **skill profile**.

### 2.3 Blockchain and MetaMask — replaced, not merely deleted

The chain was doing two separable jobs. Separating them is what unlocked the redesign:

- **Identity/ownership** — "this badge belongs to `0xabc`". The only reason MetaMask
  existed. **Dropped outright.**
- **Integrity/timestamping** — "this record existed at time T, unaltered". **Kept, and
  done better.**

Reasons the original approach was abandoned:

- The trust gap in AI-assisted hiring is **explainability, not tamper-proofing**. The
  dominant recruiter complaint is a high score with no reasoning. Blockchain answers a
  question nobody was asking.
- Regulation agrees. The EU AI Act (enforcement Aug 2026), Colorado SB 205 and Illinois
  AIVIA require AI hiring tools to be auditable and explainable. None require immutability.
- Soulbound tokens are documented as misaligned with employment use cases — permanent
  public binding of sensitive claims to a wallet, weak revocation, no cross-chain standard.
- **Monad testnet is not durable storage.** Testnets get reset. A credential meant to be
  permanent sat on infrastructure with no permanence guarantee.
- The wallet blocked the wrong person. A recruiter would have needed chain tooling to
  verify a badge — the one participant who must face zero friction.
- GitRoll, the closest competitor, uses no blockchain, badges or certificates at all.

**What replaced it, in two independent layers:**

- **Authorship — git.** Git is the structure blockchains reinvented: a content-addressed
  append-only Merkle DAG where a commit SHA hashes both tree and parent, so any rewrite
  changes every subsequent SHA. Since git 2.34 commits sign with a plain SSH key, and the
  signature lives *inside the commit object* — so verification needs only the commit and
  the public key. No host, GitHub included, has authority over it; remotes are mirrors.
  Pushing to several independent remotes means no single host can erase the log.
- **Time — Bitcoin, via OpenTimestamps.** Free public calendar servers aggregate thousands
  of hashes into a Merkle tree and anchor one root into Bitcoin via `OP_RETURN`. No wallet,
  no gas, no contract, no RPC, no API key — only a SHA-256 hash leaves the machine.

The signature answers *who said it*; the anchor answers *when*, independently of SkillChain
and of every git host. This is the same pattern the software supply-chain world chose over
blockchain — Sigstore's Rekor is an append-only Merkle transparency log with signed
checkpoints, and SLSA/in-toto provenance runs on it.

### 2.4 Evidence is span-level

A verdict must cite `{file, start_line, end_line}`, not a vague claim. Every span is
validated against the stored snapshot before the report is accepted — a citation pointing
at a nonexistent file or an out-of-range line is rejected rather than shipped.

### 2.5 No AI-code detector

Tempting, since AI-written code undermines the premise, but the technique fails this use
case. AI-text detectors test below 80% accuracy, with 2–15% false positives for native
English speakers and **61% for non-native speakers**. Code is worse: the core signal is low
perplexity, and good code is predictable *by design* — boilerplate, scaffolding and
idiomatic patterns would all read as fraudulent, disproportionately penalising the exact
cohort this product should serve best. Under the EU AI Act this is high-risk hiring use.

Instead SkillChain derives **deterministic authorship signals from git history**:
`Co-authored-by: Copilot` trailers, commit size distribution, development velocity, the
submitter's commit share, scaffold detection. These are checkable facts a developer can
contest by pointing at the same history — never presented as an "AI score".

### 2.6 GitHub access — both modes

Authenticated via the user's stored token (5000 req/hr) when linked; unauthenticated
public-only (60 req/hr) otherwise. **Note:** the OAuth scope currently requested is
`read:user user:email`, which does not grant repository contents, so private-repository
analysis is not available. Since `6f746d9` the 404 message says so plainly in both modes
rather than telling people to link GitHub — see §8.

### 2.7 AI provider — provider-agnostic, xAI default

`grok-3` via the OpenAI-compatible SDK stays the default, but behind an `LLMProvider`
protocol with the model name and prompt version in config — required anyway for the
reproducibility model.

---

## 3. Work completed

### PR #1 — `chore/dependency-pins-and-pyjwt`

The original `requirements.txt` was a PowerShell `pip freeze` dump saved as **UTF-16**, so
`pip install -r` could not parse it, and it listed ~70 transitive packages including the
entire Ethereum tree.

- **Pinned all dependencies to verified exact versions** — rewritten as direct dependencies
  only, each checked against PyPI for existence, non-yanked status, and a Python 3.14
  Windows x64 wheel so installation needs no compiler.
- **Replaced python-jose with PyJWT.** python-jose is effectively unmaintained; PyJWT is
  the actively maintained standard.
- **Depended on the `opentimestamps` library rather than `opentimestamps-client`.** The
  client's `ots` CLI imports python-bitcoinlib's OpenSSL bindings, which fail to load on
  Windows. Stamping and upgrading only need the library.

### PR #2 — `chore/remove-wallet-badges-reviews`

- **Removed wallet linking** — both wallet endpoints, the `web3`/`eth_account` signature
  verification, and `User.wallet_address`.
- **Removed badges and peer reviews** — `models/badge.py`, `models/review.py`,
  `routes/badges.py`, `routes/reviews.py`, `services/badge_service.py`, and their router
  registrations.
- **Switched token expiry to timezone-aware UTC** — `datetime.utcnow()` is deprecated and
  returns a naive datetime, which is a genuine correctness trap around expiry comparisons.

### PR #3 — `chore/set-up-alembic-migrations`

- **Development database in Docker** — `docker-compose.yml` running `postgres:18` with the
  named volume `skillchain_pgdata` mounted at `/var/lib/postgresql` (the 18+ path, not the
  older `/var/lib/postgresql/data`), so data survives container rebuilds.
- **Explicit constraint naming convention** on `Base.metadata` — without it Alembic
  generates migrations that cannot drop unnamed constraints later.
- **Alembic migrations replace `create_all`.** `Base.metadata.create_all()` silently
  ignores changes to existing tables, which would have become a real problem the moment the
  schema evolved. The baseline migration captures users and projects.

### PR #4 — `feature/analysis-report-data-model`

- **The analysis pipeline data model** — three new tables plus a reshaped `Project`:
  - `RepoSnapshot` — exactly what was fetched and how (commit SHA, languages, topics, star
    and fork counts, commit count, README, file tree, sampled file contents, commit history,
    contributor stats, `fetch_mode`). **This is what makes a report reproducible.**
  - `AnalysisReport` — model name, prompt version, trust score, summary, authorship signals,
    raw response, timing and token usage, plus attestation fields (`content_hash`,
    `attestation_commit_sha`, `attestation_status`, `timestamp_status`, `anchored_at`,
    `bitcoin_block_height`).
  - `SkillAssessment` — per-skill verdict with the span-level `evidence` array.
- **GitHub username recorded at login**, needed later to compute the submitter's own commit
  share against contributor stats.

### PR #5 — `feature/api-request-response-schemas`

- **Request and response schemas** — `schemas/auth.py`, `projects.py`, `reports.py`,
  `profiles.py` replace the empty `schemas/validators.py`, including GitHub URL validation
  that parses owner/repo, and the `EvidenceSpan` shape.
- **Typed auth routes** — `routes/auth.py` declares `response_model` on every endpoint,
  with its inline Pydantic classes moved into `schemas/auth.py`, plus `pytest.ini`, a test
  `conftest.py` and 68 tests covering the auth routes and schemas.

### PR #6 — `feature/github-ingestion-authorship-signals`

- **`services/github_service.py` — repository ingestion.** One call fills every
  `RepoSnapshot` column: metadata, languages, commit count from the `Link` header, recent
  commit history, contributor statistics, README, file tree and a bounded sample of source
  files, **all pinned to the head commit** so a run is reproducible and evidence line ranges
  keep resolving. Manifests are sampled first, then the largest source files, skipping
  dependencies, build output, lockfiles and generated code, within 15 files and 100 KB.
  Contributor statistics are requested early and polled through their `202` warm-up; a
  truncated tree is flagged rather than fatal. Typed errors for missing repositories,
  exhausted rate limits, rejected tokens and empty repositories.
- **`services/authorship_service.py` — deterministic signals.** Pure functions over a
  stored snapshot, so the same snapshot always yields the same signals. Every report carries
  the same five: `Co-authored-by` trailers and the coding agents they name, lines changed per
  commit by week with the weeks that stand out, the period the recent commits cover and the
  busiest hour within it, the submitter's commit share, and the generator starter the file
  layout matches. A test asserts no observation reads as a verdict on AI use.

### PR #7 — `feature/span-evidence-ai-analysis`

- **`services/ai_service.py` rewritten behind an `LLMProvider` protocol**, with
  `XAIProvider` as the default reading `XAI_API_KEY` and `AI_MODEL`. The client is built on
  first use rather than at import, so the module loads without a key.
- **`services/prompts.py`** holds the prompt behind `PROMPT_VERSION`, stored on every
  report beside the model name. The README and sampled files are presented **line-numbered**,
  and repository content is framed as material to assess rather than instructions to follow.
- **Citations are verified, not trusted.** Every span is checked against the snapshot: the
  file must be one the model was shown and the lines must exist in it. Failures are dropped
  and one retry is spent telling the model what did not resolve; a skill with nothing left is
  reported **unverified** with the reason saying so. The authorship signals are deliberately
  kept out of the prompt, so a development pattern cannot colour a skill verdict.

### Fast-forwarded into `main` — `feature/signed-attestation-log`

Developed on a branch and fast-forwarded into `main` on 24 September with no pull request, so
there is no merge commit and the branch ref is gone. Its six commits are listed by `git log
--oneline 627c4d6..0cd3cc5`. The routes and the end-to-end walk that followed, `2c70b70`
through `70a1d87`, went straight to `main`; §6, under "What I and J turned out to be",
describes them.

The two layers that let a third party check a report without trusting SkillChain. Both are
off by default, so local development and tests need no signing key and reach no network.

- **The signed log** (`services/attestation_service.py`). A report is serialised to canonical
  JSON — sorted keys, no insignificant whitespace, UTF-8, one trailing newline, naive
  timestamps normalised to UTC — addressed by the sha256 of those exact bytes, and committed
  with an SSH signature. The commit SHA is the report's permanent public ID. Canonicalisation
  is load-bearing: the same document must hash identically whichever database produced it and
  whichever platform serialised it, so the log's own `.gitattributes` disables end-of-line
  translation too. Appending is idempotent by content, so a retry cannot fork the log, while a
  genuine re-analysis appends a second commit rather than amending the first. `from_env()`
  refuses to build an *unsigned* log — an attestation nobody can verify is worse than an
  honest failure. The published document carries no raw model response, token usage or email,
  because the log is designed to be pushed to public mirrors.
- **The Bitcoin anchor** (`services/timestamp_service.py`). Public OpenTimestamps calendars
  aggregate digests into a Merkle tree and commit one root to Bitcoin: no wallet, no gas, no
  contract, no RPC, no API key. `stamp()` returns a pending proof immediately and `upgrade()`
  completes it hours later once Bitcoin confirms — which is why `timestamp_status` has both
  states, and why nothing waits on Bitcoin. A random nonce is appended before submission so
  calendar operators commit to a value they cannot correlate with a published report, and
  upgrading only ever contacts a *configured* calendar, since the URI it would otherwise dial
  comes out of a stored file.
- Proofs are committed beside their reports in the same log, the upgrade appended rather than
  overwriting the pending proof.
- Tests include a real end-to-end signature: generate an ed25519 key, commit a report, and
  verify it with `git verify-commit` against the published `allowed_signers` line — exactly
  what a third party would run.

Then the pipeline that drives all of it:

- **`services/analysis_service.py`.** `run_pipeline(project_id)` fetches the repository,
  stores the snapshot, derives the authorship signals, asks the model, persists the verdicts,
  and addresses and publishes the report — advancing `Project.status` through
  `fetching → analyzing → attesting → completed` at each step. It runs as a background task,
  so it owns its session and never raises into the request that started it. The layers fail
  independently on purpose: an unfetchable repository or an unusable model response fails the
  run, but failing to sign, mirror or timestamp does not, because the analysis has already
  been paid for and is still worth serving. Unexpected exceptions are logged in full and
  reported to the submitter as a generic message, since that text is shown to them.
- **`services/profile_service.py`.** Aggregates completed reports into the public skill
  profile, computed on read so no cached total can drift. Both gates must be open for
  anything to appear — the user published their profile *and* the project is public — and a
  re-analysed project counts once, as whatever its newest report says.
- **`scripts/upgrade_timestamps.py`.** The scheduled job that completes pending Bitcoin
  anchors. Everything stays retryable except the two cases that never will be: a report
  marked pending with no proof in the log is marked failed, and an anchor that arrives but
  cannot be committed stays pending rather than claiming a success nobody could verify.

### Committed straight to `main` — sign-in and verification fixes

Four fixes found while writing the documents, each with tests that were also run against
the code before the change to confirm they fail there.

- **`8219690` — accounts are identified only by verified email.** Signing in with a new
  Google or GitHub identity used to join any account with the same address, verified or
  not, which let whoever typed an address into a profile take the account that held it.
  An address now identifies an account, existing or new, only once the provider has
  verified it: Google's `verified_email`, and for GitHub the `verified` flag from
  `/user/emails`, which is now read on every sign-in. The `{login}@github.placeholder`
  stand-in is gone. A refusal is a 403 that reads the same whether or not an account holds
  the address. Returning users are still found by the provider's own id first.
- **`f78380b` — a signed, short-lived OAuth state bound to the browser.** Nothing tied a
  callback to the browser that started the sign-in, so a login could be forged. The state
  is now a ten-minute signed token naming its purpose and provider, checked before the
  provider's code is exchanged. It also carries the hash of a nonce the frontend keeps,
  because a signed state alone can be requested by an attacker and planted. Nothing is
  stored server-side. This changes the frontend contract; see §6.
- **`b8f319e` — verify commands that actually verify.** The attestation endpoint served
  `git verify-commit` without telling git which key to trust, and git refuses outright:
  `gpg.ssh.allowedSignersFile needs to be configured and exist`. The commands now fetch the
  key from the deployment's well-known URL and pass it with `-c gpg.ssh.allowedSignersFile`,
  one command per line, hashing the bytes out of the commit object. Their test now runs the
  served commands in a shell against a real signed log and requires them to fail with any
  other key, instead of comparing the command text.
- **`6f746d9` — private repositories are stated as unsupported.** A GitHub 404 used to tell
  people to link their account to analyse private repositories, which the token's scope
  cannot do. The message is now the same with or without a token.

### PR #8 — `feature/proposal-docs-and-diagrams`

The first six documents, written against the code rather than the plan: 01 proposal with
numbered requirements and statuses, 02 stack, 03 architecture, 04 database, 05 the use
case, activity and class diagrams, and 07 the API. Every diagram was parsed and rendered,
every relative link and anchor checked, and the endpoint table diffed against the
application's route table. Merged knowingly incomplete, with the gaps written into the pull
request description; §6 lists them.

### Also completed outside the PR sequence

- **The hardcoded Google OAuth credentials are out of source.** `routes/auth.py` previously
  contained the live client ID *and client secret* as string literals; both now read from
  the environment, alongside `FRONTEND_URL`.
- `.env.example` documents every variable, including the attestation and timestamping
  settings, both defaulting to disabled so local development needs no signing key.

> ⚠️ **Outstanding manual action:** the Google client secret that was committed in source
> still needs to be **rotated in Google Cloud Console**. Removing it from the code does not
> invalidate it.

---

## 4. Current state of the codebase

| Path | State |
|---|---|
| `main.py` | App, CORS, three routers registered |
| `db/database.py` | Engine, session, `get_db`, constraint naming convention |
| `models/` | `user`, `project`, `repo_snapshot`, `analysis_report`, `skill_assessment` — complete |
| `migrations/` | Alembic configured; baseline + pipeline migrations |
| `schemas/` | `auth`, `projects`, `reports`, `profiles` — complete |
| `routes/auth.py` | **Complete** — Google + GitHub OAuth with a nonce-bound state, `/auth/me`, profile settings, GitHub unlink |
| `routes/projects.py` | **Complete** — submit, list, read, delete, re-analyze, report |
| `routes/public.py` | **Complete** — profiles, reports, attestation, no account needed |
| `services/auth_service.py` | **Complete** — JWT, `get_current_user`, OAuth state, get-or-create linking only by verified email |
| `services/github_service.py` | **Complete** — ingestion, sampling, typed errors |
| `services/authorship_service.py` | **Complete** — the five deterministic signals |
| `services/ai_service.py` | **Complete** — provider protocol, span validation, retry |
| `services/prompts.py` | **Complete** — versioned prompt, line-numbered files |
| `services/attestation_service.py` | **Complete** — canonical JSON, signed append-only log, mirroring |
| `services/timestamp_service.py` | **Complete** — OpenTimestamps stamping, upgrading, anchor reading |
| `services/analysis_service.py` | **Complete** — `run_pipeline`, status transitions, failure capture |
| `services/profile_service.py` | **Complete** — public skill aggregation, computed on read |
| `scripts/upgrade_timestamps.py` | **Complete** — scheduled job completing pending Bitcoin anchors |
| `tests/` | 366 tests across auth, schemas, ingestion, authorship, analysis, attestation, timestamping, the pipeline, profiles and every route |
| `docs/` | **Partial** — 01, 02, 03, 04, 05, 07 merged; 06, 08, 09, 10 not written |

---

## 5. Roadmap

| Phase | Work | Status |
|---|---|---|
| A | Environment, repo, dependencies, secrets, Alembic | ✅ Done |
| B | Strip blockchain, badges, reviews | ✅ Done |
| C | Pydantic schemas | ✅ Done |
| — | Analysis data model | ✅ Done |
| D | `github_service.py` — repo ingestion | ✅ Done |
| E | `authorship_service.py` — deterministic signals | ✅ Done |
| F | `ai_service.py` rewrite — provider interface, span evidence | ✅ Done |
| G | `attestation_service.py` + `timestamp_service.py` | ✅ Done |
| H | `analysis_service.py` + `profile_service.py` | ✅ Done |
| I | Routes — projects, reports, public | ✅ Done |
| J | Full test suite across the pipeline | ✅ Done |
| **K** | **`docs/` — proposal, architecture, UML diagrams, wireframes** | ⬅ **In progress** — 6 of 10 merged |

---

## 6. What happens next, and how

### Phase K — finishing the documents

`docs/01-proposal.md` indexes ten documents. Six are on `main`. The rest of the work is one
branch, cut from `main`, for example `feature/remaining-project-docs`. A workable order is the
corrections first, because they are short and 06 is drawn against what 07 will then say; then
09 and 10; then 06; and 08 last, because it maps every requirement in 01 to its tests and states
the test count, and both settle only once 01's statuses have.

**Write the four missing documents.** 01 already links to all four, so those links are
broken until they exist.

| File | Covers |
|---|---|
| `docs/06-wireframes.md` | Login, Dashboard (project list and status), Submit Project, Report detail (highlighted code spans, authorship panel, provenance footer, verify block, re-run), Public Profile, Settings. ASCII in fenced blocks under 100 columns, each screen annotated with the endpoint and fields behind it: the submit form is exactly `ProjectCreate`, settings is `PATCH /auth/me/profile` and `DELETE /auth/github/unlink`, the dashboard polls `GET /projects`. Sign-in must show the nonce flow below. |
| `docs/08-testing.md` | Map each FR-n and NFR-n in 01 to the test files that cover it, plus the strategy: SQLite with foreign keys on, stubs only at the network boundary, the end-to-end walk, negative controls. State the test count here and nowhere else in `docs/`. |
| `docs/09-verifying-a-report.md` | How a stranger checks a report: bash and PowerShell variants, the signature, the hash, and the OpenTimestamps proof. 01's FR-21 row links to `09-verifying-a-report.md#a-known-gap`; rewriting that row, below, removes the anchor, so 09 needs no heading by that name. |
| `docs/10-authorship-signals.md` | The five signals with their real thresholds from `services/authorship_service.py` (`LARGE_COMMIT_MULTIPLE = 10`, `LARGE_COMMIT_MIN_LINES = 500`, the one-hour burst window, the `CODING_AGENTS` markers, the `GENERATORS` list), what each deliberately does not claim, and why there is no AI-code detector. Cite Weber-Wulff et al. (arXiv 2306.15666) for detector accuracy and Liang et al. (arXiv 2304.02819) for the 61.22% false-positive rate on non-native writing; 02 already cites both correctly. |

**Trying 09's commands.** They need a real signed log. The `signing_key` fixture in
`tests/conftest.py` generates the ed25519 key with `ssh-keygen`, and `published` in
`tests/test_attestation_service.py` builds a log holding one published report. The test just
below it, `test_the_served_commands_prove_the_report_when_run_as_written`, runs the served
commands in a shell. Reuse them to run each command in 09 before it goes in.

**Correct the merged documents.** They predate the four fixes in §3. A search of all six for
the terms those commits touched (sign-in, state, email, verify, 404, private, token) turned up
the entries below and nothing else; it was a search, not a read of every line, so read each
document once more as you correct it.

- **01** — FR-1 and FR-2 rows: verified-email matching and the state. FR-21: now built,
  noting the served commands need a POSIX shell. NFR-4: same. The out-of-scope bullet about
  private repositories (line 78) is true of the design but reads as if a token would unlock
  them; say, as the limitation at line 156 does, that they are not supported today.
- **03** — §3.3 sign-in sequence has no state or nonce; §3.6 security list lacks both
  sign-in protections; the last bullet of §3.7 calls the verify commands incomplete. The first
  row of the fetch-failure table says that without a token GitHub answers 404 for private
  repositories "too", so the message says missing *or* private. Since `6f746d9` the message is
  the same with or without a token and says only public repositories are supported.
- **04** — users entity, "Email is the join": now only a verified email.
- **07** — §7.1 status table lacks the 403 for an unverified email and the 400 for a bad
  state. §7.3: the `nonce` query parameter, the `{code, state, nonce}` callback body, and
  the account-matching paragraph. §7.5: the attestation `verify_commands` description and its
  link to §7.7, which has nothing left to point at once the bullet goes. §7.7: delete the
  verify-command bullet; the profile-slug bullet is still true.
- **02 and 05** were checked against the same commits and need nothing. 02 says only that
  sign-in is OAuth with Google and GitHub. 05's activity diagram says "missing, or private" for
  a 404, which stays true, and its class diagram abbreviates signatures, as
  `verify_commands(record)` already did before it gained a third parameter.

**Check every document before committing it.** The checks that were run on #8:

- *Diagrams.* Extract every ```` ```mermaid ```` block, then parse and render each one
  with Mermaid 10.9.1 loaded as an ES module from
  `cdn.jsdelivr.net/npm/mermaid@10.9.1/dist/mermaid.esm.min.mjs`. The page has to be served
  over HTTP (for example `python -m http.server`), because a browser will not run module
  scripts from a `file://` page. Use classic syntax only, quote labels with punctuation,
  and never use `end` as a node id.
- *Links.* Check every relative link and `#anchor` against GitHub's heading slugs:
  lowercase, punctuation other than hyphens removed, spaces to hyphens. Numbered headings
  keep their digits, so `## 2.3 Why git` becomes `#23-why-git`.
- *Endpoints.* Diff the table in 07 against `main.app.routes`; all eighteen must match.
- *Commands.* Run every command a document tells a reader to run before it goes in. For
  09 in Windows PowerShell 5.1, hash the checked-out file with
  `Get-FileHash -Algorithm SHA256` rather than piping `git show` output, which PowerShell
  re-encodes; the log's `reports/** -text` attribute keeps the checkout byte-exact. That is
  the PowerShell route that has actually been verified.

The scripts that ran these checks on #8 were throwaway and were not kept, so rebuild them from
the descriptions above. Whether to keep them in the repository is an open decision (§8).

Then update this log and merge through a pull request.

### The frontend contract changed

Sign-in changed in `f78380b`, before any frontend exists, and the wireframes should show it:

1. The frontend makes a random nonce of 16–128 characters (`crypto.getRandomValues`) and
   keeps it for the length of the sign-in, for example in `sessionStorage`.
2. `GET /auth/{provider}/url?nonce=…` returns the consent URL, which carries a signed state.
3. The provider redirects back with `code` and `state`.
4. The frontend posts `{code, state, nonce}` to `POST /auth/{provider}/callback`.

A missing or wrong nonce, an expired or forged state, or a state for the other provider is
a **400**. A provider address that is not verified is a **403**.

### What I and J turned out to be

**I** — the HTTP surface. `POST /projects` returns 202 and schedules `run_pipeline`,
committing the row first because the pipeline opens its own session; the client polls
`GET /projects/{id}` through the statuses. Anything a caller does not own or may not see
is reported as missing rather than forbidden, since 403 confirms an id exists. The public
routes need no token, and `/public/reports/{id}/attestation` hands over the canonical
bytes, the commit SHA, the mirrors and the verify commands.

**J** — mostly already present, and narrower than this section used to claim. The
pipeline tests had long driven real analyses into temporary git repositories; what was
missing was the join between them. `tests/test_end_to_end.py` now walks a submission over
HTTP, through the real pipeline, into a signed git repository, then reads the proof back
from the public endpoints and checks it with `git verify-commit` against the key served at
`/.well-known/skillchain-signing-key`. GitHub and the model are the only things stubbed,
because they are the only things that would otherwise reach the network.

One assertion was also circular: a committed report was checked for existence at
`report_path(content_hash)`, a path built from the hash itself, which proved only that the
path had been derived from the column. Both the pipeline tests and the walk now re-read the
committed bytes and hash them.

Deliberately not done: letting `github_service` run for real behind `respx` inside the
pipeline. Its own tests already mock the full GitHub surface, and duplicating that surface
into the walk would buy coverage of parsing that is tested a layer down.

### After Phase K

Beyond the documents, what remains is the six known defects (§7), the open decisions (§8), and
the React and Vite frontend that 06 draws. No frontend exists yet; CORS already allows
`http://localhost:5173` and `http://localhost:3000`. Two of the decisions change what gets
built: whether to support private repositories, which needs a different GitHub grant, and
where this is hosted, since the signing key and the log need storage that survives a restart.

---

## 7. Known defects

Recorded here the moment they are found, so none depends on anyone remembering it. None blocks
the documents.

- **A profile address cannot be cleared.** `routes/auth.py:193` checks uniqueness without
  excluding `None`, so `{"profile_slug": null}` matches every other account without an
  address and is refused with `409 The profile URL 'None' is already taken`. Skip the check
  for `None` and add a test.
- **Failed publication is never retried.** `services/analysis_service.py:137` and `:159`
  record `failed` attestation and timestamp states, and nothing retries them, although the
  module docstring says they "can be retried later". `scripts/upgrade_timestamps.py`
  only picks up `pending` proofs. Appends are idempotent, so extending the job to retry is
  safe.
- **The log's write lock is per process.** `services/attestation_service.py:47` serialises
  commits inside the API process, but `scripts/upgrade_timestamps.py` writes to the same
  repository from another process. A collision fails one write; if the loser is the API,
  that report's attestation is recorded `failed` and, per the previous item, stays so.
- **A restart strands work in flight.** The pipeline runs as a `BackgroundTasks` job in the
  API process. A project caught mid-run keeps its in-flight status, and
  `routes/projects.py:29` (`IN_FLIGHT`) then refuses re-analysis with 409, so it can only
  be deleted. A startup sweep marking in-flight projects failed would fix it.
- **Two test fixtures use an evidence type the API rejects.** `"type": "file"` in
  `tests/test_analysis_service.py:86` and `tests/test_attestation_service.py:28`. The
  validator would never store it, but these fixtures bypass the validator, so they build
  reports `ReportOut` would refuse to serve. Change both to `"source"`.
- **A stale comment.** `models/repo_snapshot.py:8` says authenticated fetching reaches
  private repositories; the scope does not allow it.

---

## 8. Open decisions

- **The GitHub OAuth scope does not cover private repositories.** `routes/auth.py` requests
  `read:user user:email`, so a linked token today buys only the higher rate limit. The
  messages now say private repositories are unsupported; the decision left is whether to
  support them, by the broad `repo` scope or by a GitHub App with read-only contents
  permission (the proper route, more work).
- **Renaming the repository.** Only the folder and the GitHub repository carry
  "SkillChain-Backend"; nothing in the code does. Undecided.
- **Keeping the document checks.** The diagram, link, endpoint and command checks in §6 ran
  as throwaway scripts. Committing them as `scripts/check_docs.py` would let anyone repeat
  them; leaving them as prose keeps the repository smaller but means rebuilding them each
  time. Recommended: commit them, once 09 and 10 exist and the checks have run on all ten.
- **`User.github_access_token` is stored in plaintext.** Encrypt at rest with a Fernet key,
  store only short-lived tokens, or accept and document it.
- **Signing-key custody and rotation.** Rotation needs `allowed_signers` to retain old keys
  with validity windows, or historical signatures stop verifying.
- **Which remotes to mirror to**, and whether the log publishes every report or only those
  whose project is public. Likely public projects only, so `profile_is_public` stays
  meaningful.
- **Cadence of `upgrade_timestamps.py`.** Bitcoin confirmation takes hours, so hourly is ample.
- **Per-user analysis rate limit** for LLM cost control — value undecided.
- **Hosting.** The app takes a single `DATABASE_URL`, so the move is configuration only. To
  decide then: API host, managed Postgres (must offer 18), TLS, Alembic as a deploy step,
  backups, and where the signing key and attestation log live — hosted platforms often have
  ephemeral filesystems.

---

## 9. Running it locally

First time on a machine, create the environment, install the pinned dependencies and copy the
example settings. Then fill in `.env`; every variable is explained in it.

```bash
python -m venv venv
./venv/Scripts/python.exe -m pip install -r requirements.txt
cp .env.example .env
```

Start the database:

```bash
docker compose up -d
```

Apply migrations:

```bash
./venv/Scripts/python.exe -m alembic upgrade head
```

Run the API:

```bash
./venv/Scripts/python.exe -m uvicorn main:app --reload
```

Run the tests:

```bash
./venv/Scripts/python.exe -m pytest
```

The tests need neither `.env` nor a running database. `tests/conftest.py` defaults the settings
and gives each test an in-memory SQLite schema with foreign keys enforced, so the suite passes
on a clean checkout. The signing tests skip themselves where `ssh-keygen` is missing.

Interactive API documentation is at <http://localhost:8000/docs>.

### Turning on the signed log

Attestation is off by default. To publish reports to a real signed log, make a key outside the
repository, and leave its passphrase empty, because the API signs with nobody there to type one:

```bash
ssh-keygen -t ed25519 -C attestation@skillchain -f "$HOME/.ssh/skillchain_attestation"
```

Then set these in `.env`, giving the key's full path. The `.pub` file must sit beside the key,
because that is what `/.well-known/skillchain-signing-key` serves:

```text
ATTESTATION_ENABLED=true
ATTESTATION_REPO_PATH=./attestation-repo
ATTESTATION_SIGNING_KEY_PATH=C:/Users/<you>/.ssh/skillchain_attestation
```

The log repository is created on first use, and `attestation-repo/` is already ignored by git.
With the key missing, the pipeline still completes and records the attestation as failed.

### Completing Bitcoin anchors

With `OTS_ENABLED=true` each report is stamped when it is issued, and the proof completes
hours later once Bitcoin confirms. This job finishes them. Run it hourly, from cron or Task
Scheduler. It does nothing while `OTS_ENABLED` is off:

```bash
./venv/Scripts/python.exe -m scripts.upgrade_timestamps
```

---

## 10. Conventions

- **Branches and pull requests.** One branch per piece of work, named `feature/…`, `fix/…` or
  `chore/…` with a short description of that work, merged into `main` by pull request.
- **Commits.** One logical change per commit, with a message that says why, not only what.
- **Tests.** Stubs belong at the network boundary only: GitHub, the model and the timestamp
  calendars. A new test is run against the code from before the change, to confirm it fails
  there. When a fix changes a test because the code "needs" some setting, check whether what
  users are shown needs it too; the served verify commands were once wrong in exactly that way.
- **Documents** are written against the code, and where the two disagree the code wins. The
  test count appears in `docs/08-testing.md` and nowhere else in `docs/`.
- **Findings** go into §7 or §8 of this file the moment they are found. One that lives only
  in a message gets lost.
- **Line endings** are LF everywhere (`.gitattributes`), because reports are hashed byte for
  byte.
