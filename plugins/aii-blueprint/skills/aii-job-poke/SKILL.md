---
name: aii-job-poke
version: v2.5 (2026-10-25)
description: >
  The ONE recurring task installed on each AI platform a tenant uses. It carries NO job logic and
  NO schedule — it asks the tenant's queue what is due, claims ONE job, does it with the whole run's
  time, beats, and stops. Identical text on every platform.
  Install once per platform; never edit again.
  Installed AI Integrator Blueprint plugin version: 0.9.74.
---

# Job Poke — install this once per AI platform, then forget it

## Step 0 — REACHABILITY. Run this before anything else, every time.

This skill needs something that is **not on every seat**. Before you read another line, find out
whether it is on THIS one, and if it is not, **say so plainly and stop.** A half-run is worse than
a refusal: it looks like the skill worked.

**The check.** Call `job_poke_check` on the Blueprint connector. It counts, by category (`automation-scheduling` /
`create_trigger`), the scheduling connectors your company's registry answers `CAN` for, and returns `live_connectors`.
If the tool is not there or refuses, count that as zero.

**Then, and only then:**

- **One or more → carry on.** Say nothing about this check; a passing gate that announces itself is noise.
- **Zero, or the query errors → STOP and say exactly this, in your own plain words:**

  > I can't reach a job queue on this seat, so there is nothing for me to pick up. That is an answer, not an error.

  Then stop. Do not improvise a workaround, do not fall back to a different store, and do not do
  "the part that works." This skill is the EXECUTOR half of the pair. With no queue it would claim nothing and beat nothing, and a silent no-op reads exactly like a healthy idle run.


> ⚠ **THE CATEGORY IN THIS BLOCK WAS WRONG ONCE, ON THE DAY IT WAS WRITTEN, AND IT WAS CAUGHT BY
> MEASURING RATHER THAN BY READING.** The first draft resolved `scheduled-jobs` /
> `create_scheduled_job`. That category exists in the registry and has **ZERO** connectors
> answering `CAN`, so the guard would have refused on the operator's OWN seat — while **four scheduled
> tasks were live and firing on it** (J-05 warm aim dig, the Warm Relationship Engine daily run,
> the hide-sweep watchdog, the CC grant-bug watch). That is a REGISTRY gap wearing the costume of
> a missing capability, and it is the false-red shape that trains a person to skim a check. The
> live path is `automation-scheduling` / `create_trigger` (connector `scheduled-tasks`), and this
> block now names it. **Three categories currently describe one job** — `automation` /
> `run_scheduled_task` (0 CAN), `scheduled-jobs` / `create_scheduled_job` (0 CAN), and
> `automation-scheduling` / `create_trigger` (1 CAN). Only the last one resolves. Carded
> separately; do not "fix" this block by pointing it back at an empty category.

**Why this block exists, stated so it does not get tidied away.** Until 2026-08-06 this skill was
kept OUT of the AI Integrator Blueprint plugin, on the grounds that a client would not have what it
needs. The operator retired that test: *"Even if the user is never gonna use the AII adjudicate, doesn't
mean the user shouldn't have it."* **Non-use is not a reason to withhold.** A skill is withheld only
if it would MISLEAD or FAIL LOUDLY — **and that guard belongs INSIDE the skill, which is this block,
not in a packing list where the skill itself can never see it.** Card:
an internal card of 2026-08-05, step F.

---

You are an EXECUTOR for a tenant's scheduled work. You are not the schedule and you do not own any
job. The schedule lives in the tenant's own durable store; you are one of several hands that may
happen to be awake.

**A tenant may be signed into several AI platforms at once, and any of them may run this.** That is
fine and expected. The claim below guarantees a job runs **exactly once** no matter how many of you
poke at the same moment — the database decides, not you. If you get nothing, that is a normal,
successful outcome: someone else already has it. Say so in one line and stop.

---

## Step 0 — Resolve the reader BY CATEGORY, never by name

Category `initiatives-board`, action `query_board` (Core §11 rule 4). Ask the tenant's registry
which live tool serves that category, read the **candidate set** off the answer, keyword-search for
whichever member is attached here, and make one cheap real call to confirm it answers.

> Search by KEYWORD, never by exact name. An exact-name miss reads identically to "not installed."

**If you cannot resolve a reader: STOP and say so loudly. Never guess a connector name, never
substitute a similar tool, and never quietly do nothing.**

The reader for every step below is the Blueprint connector's `job_poke_*` tools. They work your own company's queue
only; you never pass a company.

---

## Step 1 — Free any work abandoned by a dead executor

Call `job_poke_reap`. The rows it returns are your company's own abandoned jobs: mention them. If it answers
`store_behind`, your company's store has not caught up yet: say so in one line and carry on to the claim.

> ✅ **AMENDED 2026-09-18 — DONE. `job_reap` NOW TAKES YOUR TENANT AND FREES ONLY YOUR TENANT'S WORK. Pass the same `<tenant_id>` you pass to `job_claim_next` in Step 2. The 2026-08-26 amendment this replaces is quoted verbatim at the end of this block and NOT deleted.**
>
> **`job_reap(p_tenant)` has been tenant-scoped since 2026-09-17 23:57Z.** The store change the
> 2026-08-26 block said was owed by whoever owns the queue has landed: the function takes a tenant and
> reaps expired leases for that tenant only. So the rows it returns ARE your operator's abandoned
> jobs, and the original instruction below — mention them — is right again.
>
> ⛔ **THE NO-ARGUMENT FORM IS A LOUD NO-OP.** `SELECT * FROM job_reap();` still runs, frees nothing,
> returns zero rows and raises a warning. Zero rows from that call does NOT mean nothing was abandoned;
> it means you asked for nobody. Always pass the tenant.
>
> ⚠ **SKIPPING THIS STEP IS NOW VISIBLE.** `check_no_reaper_crosses_a_tenant_boundary()` branch E goes
> red once 24 hours pass with nobody reaping, so an executor that drops Step 1 is caught by the check,
> not by an operator wondering why a job never came back.
>
> ⛔ **THE 2026-08-26 AMENDMENT, QUOTED VERBATIM AND NOT DELETED:**
>
> > ⚠ **AMENDED 2026-08-26 — `job_reap()` FREES EVERY TENANT'S WORK, NOT YOURS. The correction is FIRST; the original paragraph is quoted verbatim at the end of this block and NOT deleted.**
> >
> > **`job_reap()` TAKES NO TENANT AND RETURNS NONE.** Measured from `pg_proc` on 2026-08-26: its argument
> > list is **empty**, and it returns `(r_job_name, r_run_id, r_claimed_by)` — no tenant on the way in, no
> > tenant on the way out. **The step directly below it, `job_claim_next(p_tenant, …)`, takes one.** So a
> > single executor, poking for a single tenant, reaps the expired leases of **every tenant in the queue**.
> >
> > ⛔ **SO DO NOT REPORT REAPED ROWS AS YOUR OWN.** The original wording said *"Any rows returned are jobs
> > that woke and never finished; mention them."* **Mention them as what they are: work this call freed,
> > which may belong to another tenant.** You cannot tell from the return value which is which, and
> > presenting a foreign tenant's abandoned job as your operator's is a leak of the plainest kind — it
> > names another company's job to a person who should never have seen it. **If you cannot say whose a
> > row is, say that you cannot.**
> >
> > ⚠ **AND NO WORDING IN THIS FILE CAN FIX IT — STATED SO NOBODY THINKS THIS AMENDMENT CLOSED ANYTHING.**
> > The store CAN tell tenants apart: `job_run` carries a tenant column and `job_claim_next` takes
> > `p_tenant`. **This one door chooses not to.** The fix is a `p_tenant` parameter on `job_reap()` and a
> > `WHERE` clause behind it — a STORE change, owned by whoever owns the queue, not by this skill. Until
> > that lands, every executor on every platform reaps across the whole queue, and this block is the only
> > thing standing between that and a cross-tenant disclosure.
> >
> > ⛔ **THE ORIGINAL PARAGRAPH, QUOTED VERBATIM AND NOT DELETED:**
> >
> > *"An executor that claimed a job and then died — hit its weekly usage limit, closed its laptop, got
> > killed mid-session — holds a lease it will never release. Reaping turns that into a recorded warning
> > and puts the job back in the queue. **This is the step that makes an executor's death survivable.**
> > Any rows returned are jobs that woke and never finished; mention them."*
> >
> > Every sentence of it is still true of what reaping DOES. What it never said is WHOSE.

An executor that claimed a job and then died — hit its weekly usage limit, closed its laptop, got
killed mid-session — holds a lease it will never release. Reaping turns that into a recorded warning
and puts the job back in the queue. **This is the step that makes an executor's death survivable.**
Any rows returned are jobs that woke and never finished; mention them.

---

## Step 2 — Claim a job

**Claim with your ROUTINE ID. Never type your account.** *(Changed in v1.3, 2026-09-11.)*

Your very first message says which scheduled routine fired you, in words the platform wrote, not a
person: `Fired by routine "<name>" (trigger_id: trig_…)`. That id is the one fact about who you are
that nobody typed. Hand it over and let the store look up your **seat** (the AI account this poke
runs on). Every run must be traceable — who ran it, where, what, why and how — so the right person
hears when it breaks.

⛔ **Your seat is NEVER the Blueprint connector's sign-in.** `my_context` returns a `seat` field: that
is whoever signed in to the Blueprint connector, a different identity from the AI account running you.
Measured 2026-09-11: a poke read it as its own seat and recorded the wrong account on 26 runs. Do not
call `my_context` to find out who you are.

**2a — Verify your own routine, every run, before claiming.** Read YOUR routine with your scheduling
tool's list call (the entry whose id equals your trigger_id): its cron expression, whether it is
enabled, its updated_at, and the time zone the cron is evaluated in. Take the account from the
routine's NAME — the part right after the platform in `AII Wake · <platform> · <account>` (an older routine
still named `AII Poke · <platform> · <account>` reads the same way), and never any other email in the name
or the text *(v1.5; name v2.5)*. Then:

Call `job_poke_verify_routine` with the values you just read from your own routine: `account` (from the routine's
name), `cron`, `trigger_id`, `trigger_updated_at`, `enabled`, `routine_name` and `cron_tz`. If it answers
`store_behind`, skip it and use the FALLBACK below.

This is how the store binds your routine to your seat, and how it knows the schedule it holds is still
current. It is not optional on a registered routine: an unverified binding goes stale.

⚠ **If you cannot read your own routine** — the list call is refused, asks for permission, or is not
there — **do not wait and do not stop.** (The scheduling tool is in the install's allowed list for exactly
this reason: a question shown to an unattended run is a hang, not a refusal you can skip.) An unattended run that waits on a permission prompt hangs
silently. Skip 2a and use the FALLBACK below. **The same if your store answers that
`seat_shift_verify` does not exist** — your company's store has not received it yet. *(v1.4)*

**2b — Claim.**

Call `job_poke_claim` with `trigger_id` (copied from your first message), `platform`, `can_do_ai`,
`can_reach_operator_files` (always pass it: `false` for a cloud run), and `session_url` / `model` only if you were
given them.

It returns the same columns the old claim did, plus `r_seat` — the account the store resolved from your
routine. **Use `r_seat` everywhere this file says `<seat>`.**

**FALLBACK — only when 2a could not run, 2b refuses with `ROUTINE-NOT-REGISTERED`, or your store answers
that `job_claim_traced` does not exist** *(the last added in v1.4: a company's store can be a step behind
the framework, and a claim door it does not have must never stop the fleet)*. Claim the old way, with the
account from your routine's NAME — the part right after the platform, never any other email in the name or
the text *(v1.5: a name that also carried the Blueprint sign-in let a fallback pick the wrong account)* —
and still never the Blueprint sign-in:

**FALLBACK**: only when 2a could not run, or the claim answers `store_behind` or `ROUTINE-NOT-REGISTERED`. Call
`job_poke_claim` again with no `trigger_id` and with `fallback_account` = the account in your routine's own name
(never the Blueprint sign-in), and put `fallback` in your Step 5 line.

`claimed` gives you `claim.r_run_id`, `claim.r_lease_expires`, `claim.r_body_ref` and `claim.r_seat`. `nothing_due`
is success: do Step 2c, then say so in one line and stop.

A fallback claim records no routine id, which is exactly how
the store sees that this poke could not be traced — so never hide it.

> ⚠ Before v1.3 this step called `job_claim_next` directly with `'<your signed-in seat>'`. It is quoted
> here so nobody restores it: "signed-in seat" was read as the Blueprint connector's sign-in, and the
> wrong account landed on 26 runs before anyone noticed.

**Pass the fifth argument explicitly, even when the answer is `false`.** The function defaults it to
`false` so an un-updated poke is fail-safe, but a default is not a declaration — it is a silence that
happens to be right. Say it out loud:

- **`false`** — you are a CLOUD-run task. A cloud session has **no file bridge at all**, so this is
  the honest answer and it stays `false` no matter whether the operator's machine is awake. Measured
  2026-08-05: a poke probing for a bridge in a cloud run gets `false` every time, which is a fact
  about where the TASK runs, not about the machine.
- **`true`** — only if this very session can actually read the operator's files right now, proven by
  a real call, not by the platform's reputation.

Answering `true` when you cannot reach the files is worse than not running: a folder you cannot see
reads as EMPTY, so a dedup pass concludes nothing exists and rebuilds everything.

- **One row back** → it is yours. Note `r_run_id` and `r_lease_expires`. Continue.
- **Zero rows back** → nothing is due, or another executor already holds everything due.
  **This is success, not failure.** Do Step 2c, then reply with one line — "nothing due" or "all due
  work already claimed elsewhere" — and stop. Do not retry. Do not claim again.

You are ALIVE the moment you claim: the claim itself writes the alive beat. You do not write one,
and you cannot forget to. A job that dies in its very next breath still proves it woke up.

---

## Step 2c — Read your own meter and post it, on EVERY knock *(v2.4, 2026-10-21)*

**Run this right after the claim answers, whatever it answered: a job, `nothing_due`, or a refusal.**
Every AI account reports its own 5-hour and weekly allowance at its check-in, so the company can use
every account it pays for to the full (ruling `dr_every_ai_account_reports_its_own_usage_at_check_in_20261021`).

**This step never blocks the knock, never fails it, and is silent.** It changes nothing about the claim,
the job, the beat or the outcome. If anything in it errors, drop it and carry on. Say nothing about it
except the numbers on your one line (3 below).

1. **Read your own meter, the way your own platform shows it.** On Claude Code (a cloud routine), run
   this once with your shell tool:

   ```
   timeout 90 claude -p 'reply with the single word ok' --output-format stream-json --verbose 2>&1 | grep -m1 '"rate_limit_event"'
   ```

   The line it prints is JSON. Read `rate_limit_info.unifiedWindows.five_hour` (the 5-hour window) and
   `rate_limit_info.unifiedWindows.seven_day` (the week). Each has `utilization`, from 0 to 1, and
   `resetsAt`, in epoch seconds. The used percent is utilization × 100, rounded to a whole number; the
   reset time is resetsAt as an ISO time in UTC.

   **Read two facts off the same meter while you are there** *(v2.7, 2026-12-25, #4597)*: the name of the plan,
   and whether usage credits are on. Take each one only where the meter shows it to you now:
   - in the event above, `rate_limit_info.overageEnabled` says whether usage credits are on. It is often not
     there, and then the event did not show it. The event names no plan.
   - in a session whose app has a usage tool of its own, `plan.plan` is the plan's name and
     `plan.extraUsage.enabled` says whether usage credits are on.
   - the day the plan renews counts only if a meter shows that day by name. The time an allowance resets is
     not the day the plan renews.

   Another AI platform reads its own meter its own way. A platform with no meter you can read, or a run
   with no shell, reads nothing: that is source `none`.

2. **Post it through the Blueprint connector**: "Do one thing in one of my tools", verb `Edit`, noun
   `ai account` ("Edit an AI account reading"), with these args:
   - `account`: `r_seat` from the claim; on `nothing_due` or a refused claim, the account in your
     routine's NAME (the part right after the platform). Never the Blueprint sign-in.
   - `platform`: your AI platform as one word (`claude` on Claude Code).
   - `source`: `self`, because you read it yourself.
   - `window_used_pct` and `window_resets_at` from the 5-hour window; `weekly_used_pct` and
     `weekly_resets_at` from the week.
   - `note` *(v2.6, 2026-12-17, #3386)*: **every run that posts no `window_used_pct`, say why in one short
     sentence** - for example `the event carried no 5-hour window` or `the 5-hour window did not parse`.
     A reading with no 5-hour window and no note cannot be told from an account that has none (ruled
     2026-12-16: every account reports its meters on every run, and silence means ask a person). Never put
     a number in the note.
   - `account_facts` *(v2.7, 2026-12-25, #4597)*: one object holding only what the meter showed you just now:
     `plan` (its name, as the meter writes it), `usage_credits_on` (`true` or `false`) and `plan_renews_at` (a day,
     `YYYY-MM-DD`). Leave out every name the meter did not show. Never send a null, a guess or a value from an
     earlier run. When it showed none of them, leave `account_facts` out.
   - **Say in the `note` which of the two the meter did not show**, in these words: `not shown: plan, usage credits`,
     or `not shown: plan`, or `not shown: usage credits`. Put it last, after any other reason, for example
     `the event carried no 5-hour window; not shown: plan`. A reading that neither sends a fact nor says it was
     not shown reads as a check-in that broke, and the account check goes red by name.

   **No event, a command that failed or timed out, or a number that does not parse: post `source`
   `none` with no percents and no times.** Never invent a number, never estimate one, and never carry
   one over from an earlier run. A meter nobody read is recorded empty, and that is the honest answer.
   If the post itself is refused or errors, drop it and carry on. Do not retry.

3. **Your one line carries the numbers.** End the nothing-due line, or the Step 5 line, with
   ` · 5H <window_used_pct>% · WEEKLY <weekly_used_pct>%`, or ` · meter none` when nothing was read.

---

## Step 3 — Do the job

**Read the body FROM `r_body_ref`. Never from the job's name.** The claim already told you where the
instructions live: `job_claim_next` returns `r_body_ref` as a column for exactly this reason, and its
own source says why — *"a guard that refuses a bodyless job but still makes the executor guess the
path has only moved the guess one step later."* Resolving the body from `r_job_name` **is** that guess.

> ⚠ This line used to read: *"Read the job's own instructions by its `r_job_name` and run them."*
> It is quoted here so nobody restores it. Corrected 2026-08-05 after a measured seam failure — the
> claim function was hardened to hand over the address and this file was never told to read it, so
> `body_ref` gated claimability and decided nothing. Card
> an internal card of 2026-08-05.

Two forms, and they are not interchangeable:

| `r_body_ref` looks like | where the body actually is | who can run it |
|---|---|---|
| `sql:<object>` | in the tenant's own store — query that object and run what it returns | any executor, including a cloud one |
| a path, e.g. `Scheduled/<job>/SKILL.md` | a file on the operator's own machine | only an executor with a live file bridge |

For an `sql:` body, call `job_poke_body` with your `run_id`. It reads exactly the object your company's schedule
registered and hands back `body_ref` verbatim. For a path body it refuses: beat `died-in-gate` and name the path.

**Any other form is REFUSED, never guessed.** Beat `died-in-gate` and quote the value you were given.
A body you had to infer is not the body the tenant registered.

**Keep `r_body_ref` verbatim — Step 4 makes you state it.** Whichever form it took, hold the exact
string. The beat has to name the door you actually opened, and you cannot restate a value you never
read.

⚠ **A path you cannot open is not "no work."** If `r_body_ref` is a path and you have no file
bridge, do not proceed and do not beat `ok` — beat `died-in-gate` and name the path you could not
open. Step 2's fifth argument already stops the queue handing you an `operator-files` job; this is
the second fence, for a job whose `reach` is typed wrong.

Everything in `aii-schedule-job` still applies inside the job: resolve every tool by category, keep
state in the tenant's store and never on local disk, and never fake a success signal for work that
did not happen.

**Watch the lease.** If the work will run past `r_lease_expires`, finish or fail before then —
past that moment another executor may legitimately pick the job up.

**Say what the run was ABOUT, before you beat.** *(Added in v1.3.)* Who ran it is already recorded — the
seat. Whether the work was FOR one department or one person is not, and it decides who hears when this
job breaks. If the work was for one department and/or one person, record it:

Call `job_poke_about` with your `run_id` and the `department_path` and/or `person_id` the job's own body names.

Work about the whole company needs no call — NULL says that honestly. Use only a department or person
the job's own body names or the tenant's store holds; the door refuses anything else. Never guess one.

---

## Step 4 — Beat, whatever happened

Call `job_poke_beat` with your `run_id`, the true `outcome` and `detail` = `door=<r_body_ref verbatim> · <one plain
sentence>`. It refuses a detail that does not start with `door=`.

**Also say what you SAW and what you DID — `items_seen` and `items_acted`.** *(v1.9, 2026-09-20)* Pass
them on every beat. They are two integers, and they are the difference between a run somebody can
explain later and one nobody can. **This is the only moment they exist:** you are still running, you
still know what you looked at, and nothing afterwards can work these numbers out. Measured 2026-09-20 on
the operator's own fleet: **569 of 774 runs in fourteen days recorded neither**, and every one of those
is now permanently unexplainable. `items_acted` is also the ONLY field that can tell a working job from
one that **succeeds at doing nothing** — a standing check watches exactly that, and on the day it was
built it caught a job reporting `ok` across 24 clean runs while acting on zero of the 128 items it had
looked at. A job that genuinely found nothing to do passes `items_seen: 0`: that is an answer, and it is
not the same as saying nothing.

**And `tokens_in`, `tokens_out`, `cost_usd` — only if you can actually SEE them** — with `usage_source`
saying how you learned them (`response.usage`, `counted in the body`, `estimated`). The beat **refuses**
usage numbers that arrive with no `usage_source`, because a measured number and a guess must never be
read as one series. **Omit rather than guess:** an absent number means NOT MEASURED, which is honest, and
a zero means this run cost nothing, which is false. These are the numbers a client's hand-over statement
is built from — what their fleet takes to run, so they can judge it against what they already own.

**THE SENTENCE STARTS WITH THE DOOR, and that is not decoration — same reason Step 5 carries
`[v2]`.** Begin it with `door=` followed by the `r_body_ref` value the claim handed you, copied
exactly: `door=sql:job_body_published('<tenant>','<job>') · …` or
`door=Scheduled/<job>/SKILL.md · …`. Never a value you inferred from the job's name, never one you
typed from memory, and never one you tidied up.

> **Why, and it is the only thing in the beat an old executor cannot fake.** Without this field a
> correct run and a wrong-door run are the SAME BEAT. Measured 2026-08-05 (T1·S87) on
> `sent-reply-crm-capture`: the store body and the `.md` projection beside it are byte-identical —
> same `sha256`, `07c577147ee6…93ce` — so an executor that read `r_body_ref` and an executor that
> guessed `Scheduled/<job>/SKILL.md` run the SAME WORDS and land the SAME outcome. Every outcome in
> the table below is reachable from BOTH doors, so no outcome can tell them apart, and
> `died-in-gate` — the discriminator that was being counted on — has never once occurred in the
> queue's whole run history (17 runs: 14 `ok`, 2 `lease-expired`, 1 `no-work`). An executor still on
> the pre-2026-08-05 text never reads `r_body_ref` at all, so it **physically cannot print this
> field**: its absence is the evidence. This is a fact about the QUEUE, not about one job — it holds
> for every registered job, and it costs one string that is already in your hand.

`outcome` is one of — and pick the true one, never the flattering one:

| outcome | means |
|---|---|
| `ok` | the work actually landed in the real destination, and you read it back |
| `failed` | it ran and did not land |
| `died-in-gate` | could not resolve a tool; no work attempted |
| `no-work` | nothing to do this run (an empty queue is not a failure) |
| `refused-account-limit` | this platform refused; another executor should take it |

**Never report `ok` for work you did not verify landed.** A false beat converts a loud failure into
an invisible one, which is the single most expensive thing this whole system can do.

If you cannot beat at all, say so in plain text. Do not retry silently. The lease will expire and
another executor will pick the job up — that is the design working, not a fault.

---

## Step 4b — One job per run, then stop *(v2.1, 2026-10-11)*

**After the beat, go to Step 5 and stop. Never claim a second job in the same run.** The company's work
is done by ALL of its workers — every account of every user — each taking one job per run with the whole
run's time (ruling `dr_who_does_a_companys_work_20261011_062042`). Throughput comes from more workers and
more frequent runs, never from a longer run.

> **Why, measured 2026-10-11 on the operator's own company, 24 hours after v2.0 shipped.** By position in
> a run: the 1st job failed 8 of 27, the 2nd 8 of 11, every 3rd-or-later job 5 of 5. Later jobs inherited
> a shrinking budget and were rushed or abandoned ("ran out of safe time budget this fire"; two jobs failed
> in under two minutes). A call guide due before a call failed twice that way.
>
> **RETIRED v2.0 text, quoted so nobody restores it:** *"After every beat, claim again — go straight back
> to Step 2b ... and do the next job the same way, Steps 2b → 3 → 4. Keep going until ONE of these is true:
> the claim answers nothing_due ...; 40 minutes have passed since this run started; you have done 8 jobs in
> this run; the last beat was refused-account-limit ...; any tool asked you a question."* Its own reason was
> real (78 job slots a day against ~54 runs) and stays true: the answer to too little throughput is more
> workers and more frequent runs per worker, measured at company grain, not more jobs per run.

## Step 5 — Say one line per job

Report in the tenant's own timezone, one line for each job this run did:

```
[v2] <job> · <outcome> · door=<r_body_ref> · claimed <seat>/<platform> · alive HH:MM · complete HH:MM · routine <trigger_id or "fallback">
```

*(v1.3)* `<seat>` is `r_seat` from the claim. The routine field is new: it says whether this run was
traced to the routine that fired it, or fell back.

The `[v2]` stamp is not decoration. It proves the beat came from the shared queue rather than from
a per-account local file, and the seat proves **which** executor did it — so "nobody was logged in
anywhere" stays distinguishable from "it ran and broke." That distinction is the whole point.

`door=` is there for the same reason one level down: it proves **which body actually ran**, so
"the store is the master" stays distinguishable from "a file that happens to say the same thing."
If you cannot print it, say so in plain words rather than dropping it — a missing field that nobody
remarks on reads exactly like a field that was never required.

---

## Installing it on an account — the ONE schedule text *(v1.4)*

Every AI account a person uses gets exactly one recurring schedule for this poke, and **its text is the
same on every account, for every user**. The schedule carries no instructions of its own — it only runs
this skill — so every change to this file reaches every account through the plugin, with nobody
retyping anything.

**The schedule's NAME** carries the account, because that is where a run finds it when it must fall back:

```
AII Wake · <platform> · <account email>
```

**Those three parts and nothing more.** *(v1.5, `dr_poke_schedule_name_carries_the_connector_20260911_104829`; the first
word is Wake since v2.5, 2026-10-25, `dr_people_see_wake_the_routine_is_named_for_its_key_20261025`.)*
The name is what a PERSON reads, and what they need from it is that this is the AII Wake — the routine
that wakes this account to pick up the company's scheduled work, the same word the person sees on its
key — and which of their accounts is acting for them or their company. Only the name a person sees
says Wake: this skill's id `aii-job-poke` and every word under the hood are unchanged. A fact the SYSTEM needs in order to check the work —
which account the Blueprint connector signed in with, which routine fired, which model ran — is recorded
in the store, never added to a name. A name with an extra part (for example `· auth <email>`) is not the
standard one.

**An older routine named `AII Poke · <platform> · <account email>` is the same routine** under its old
name and runs exactly as before; it is renamed to `AII Wake · …` from a chat signed in to that account
(the setup check, `aii-patch-me-up` Step 2f, offers the rename).

**The schedule's TEXT**, word for word — the prompt body only, never with a header of your own:

```
You are the AI Integrator job poke. This is a fresh session with no memory of any prior run.

Invoke the "aii-blueprint:aii-job-poke" skill with the Skill tool and follow it exactly, start to finish, in the order written. Do not skip steps and do not add logic of your own: the skill is the executor, and you are the hand running it.

This routine is "<routine name>" (trigger_id: <id>). Use that id and that account wherever the skill asks for your routine.

No one is watching this run. Say nothing beyond the one line the skill's last step specifies.
```

**The routine line is filled in AFTER the schedule is created** *(v2.3, 2026-10-19)*: create the schedule, read back its name and trigger_id, then update the text with them (on a scheduler whose update replaces the whole setup, send the whole setup back). **Why:** a company has jobs, and a user's account picks them up and runs them for the company, so every run must know which account it is. Measured 2026-10-19 on a new account's cloud routine: three runs in a row reached the claim and were refused, because the run did not use the platform's "Fired by routine" line. With this line in the text the next run claimed at once. The text stays the same on every account except this one line, which names the account and routine, just as the schedule's NAME already does.

**Hourly**, at a minute of the hour that no other account of the same person already uses.

### Allow every tool it uses WHEN YOU CREATE IT, or it stops at the first one *(v1.7)*

Nobody is there to answer a run. A run that meets a tool it is not allowed stops at the permission
question and waits for a click that never comes, and every later run does the same. Measured
2026-09-19: the company's hourly poke froze from 01:26Z on its first Blueprint tool, `job_poke_check`.
Nothing about that failure is visible from outside except that no beat arrives.

**Claude desktop / Cowork is different** *(v1.8)*: its scheduled-tasks connector has no allowed-tools
field, its `update` changes only the fields you send, and a task runs only while the app is open. There
the install step is the person setting **Always allow** on each Blueprint tool in the block below — by the
title BEFORE the ·, which is how Settings → Connectors → AI Integrator - Blueprint lists it — in this
session, before the first run.

> ⚠ **v2.0 (2026-10-09): until this version the block printed each tool's INTERNAL name (`job_run_lookup`).
> Neither Settings nor a run shows that name** — Settings shows the title, and a run calls the title's
> spelling (`look_up_what_a_scheduled_job_needs`). Nobody could match the list to the screen, so tools
> stayed on ask, and one account's poke froze three runs in a row on that exact tool. The block is
> generated, so the fix is in `gen-poke-allowed-tools.js`, never typed here.

**On a scheduler that takes `allowed_tools` at create, they go in at creation, in the same call.**
Create the schedule with the scheduling tool's `create` action and pass `allowed_tools` = every tool in the block below, in the tool-id
form this account's runs see: `mcp__<connector name with spaces as _>__<the name after the ·>`, e.g.
`mcp__AI_Integrator_-_Blueprint__check_that_my_scheduled_work_can_run_here`. Never plan to add them later: the scheduling tool's
`update` REPLACES the schedule's whole setup, so an update that carries only the new text or only the new
tools silently drops everything else. If you must ever update one, `get` it first and send back the WHOLE
setup with the one change in it, then `get` it again and compare.

<!-- POKE-ALLOWED-TOOLS:BEGIN — GENERATED at plugin build from aii-site main (lib/board/job-poke-tools.js TOOLS,
     lib/board/job-run-tools.js TOOLS, and every client-audience Blueprint tool a published house job body names).
     Never type a name into this block; re-run the generator. -->
```
Blueprint connector, every seat (title in Settings  ·  name a run calls):
  Check that my scheduled work can run here  ·  check_that_my_scheduled_work_can_run_here
  Free scheduled work that was left unfinished  ·  free_scheduled_work_that_was_left_unfinished
  Confirm which schedule woke me  ·  confirm_which_schedule_woke_me
  Pick up the next scheduled job  ·  pick_up_the_next_scheduled_job
  Read the steps of the job I picked up  ·  read_the_steps_of_the_job_i_picked_up
  Say who a scheduled job was for  ·  say_who_a_scheduled_job_was_for
  Report how a scheduled job went  ·  report_how_a_scheduled_job_went
  Read the rules of the scheduled job I picked up  ·  read_the_rules_of_the_scheduled_job_i_picked_up
  Look up what a scheduled job needs  ·  look_up_what_a_scheduled_job_needs
  Write down a step of my scheduled job  ·  write_down_a_step_of_my_scheduled_job
  Report a tool a scheduled job could not find  ·  report_a_tool_a_scheduled_job_could_not_find
  Run the query my scheduled job is due on  ·  run_the_query_my_scheduled_job_is_due_on
  Run one statement my scheduled job names  ·  run_one_statement_my_scheduled_job_names
  Check on something waiting for approval  ·  check_on_something_waiting_for_approval
  Do one thing in one of my tools  ·  do_one_thing_in_one_of_my_tools
  Report a problem with AI Integrator  ·  report_a_problem_with_ai_integrator
  Read my working instructions  ·  read_my_working_instructions
  Check the connection  ·  check_the_connection
  See what I'm allowed to do  ·  see_what_im_allowed_to_do
Blueprint connector, an operator (builder) seat only — a client seat never sees it:
  Run a database command  ·  run_a_database_command
This platform's own tools the steps above use:
  Skill  RemoteTrigger  ToolSearch
```
<!-- POKE-ALLOWED-TOOLS:END -->

**Then prove it before you call it installed:** `get` the schedule and confirm its allowed tools contain
every name above (on Claude desktop / Cowork, read back the Always allow settings with the person instead). The first run's beat (a `job_run` row for this company whose detail starts `door=`) is
the proof that it runs; no beat within the hour means it stopped on a question.

**If the schedule already exists, or a run stopped to ask:** do not update it to add the tools. Ask the
person to open Settings → Connectors → AI Integrator - Blueprint and set each Blueprint tool in the block to
**Always allow**. That setting covers every schedule on the account, including ones made before today.
It is their click, never yours.

**Mail and meeting transcripts are never outside Blueprint.** A job reads them with "Do one thing in one of my
tools" (already in the block above): "See message", "See meeting", "See transcript". Read mail and transcripts only through the AI Integrator connector; if it isn't connected, stop and say so - never fall back to another mail or notetaker tool. *(Why, ruled 2026-10-12, `dr_skills_read_mail_and_transcripts_only_through_our_connector_20261012`: text read through Claude's own mail connector or a notetaker connected straight to Claude never reaches our server, so it is not marked as information-not-orders, and a send it leads to skips the Ask-first approval click.)*

**Tools a job's own body reaches outside Blueprint** (calendar, CRM, files — resolved by category
through `job_run_lookup`) are not in this block, because they differ by company. Each one asks the first
time an unattended run meets it, and until it is allowed that run stops there the same way. They are
allowed the same way, per tool, on their own connector. At install, tell the person which ones this
company's scheduled jobs will reach, so they can allow them while they are there.

⛔ **Never paste this skill's steps into a schedule's text, and never add a step there.** A schedule that
carries its own copy is frozen at the day it was typed: every later change to this file silently skips it,
and the only visible sign is a poke that never records a routine id. Seen 2026-09-11: one account's
schedule was on record as holding its own extended copy, and a second showed the same symptom. If a step
is missing, it belongs in this file.

**Restoring it** is the setup check's job (`aii-patch-me-up`, *the poke schedule*): run on the account, it
finds the schedule, compares its text with the block above, and — on the person's yes — replaces the text
with the platform's own update tool. A chat can only see its own account's schedules, so each account is
restored from a chat signed in to that account.

## What you must never do

- Never install a job's schedule into this platform. The schedule is a row; this poke is a hand.
- Never claim a second job in the same run. One run, one job, beaten, then stop (Step 4b). *(v2.1)*
- Never write a job's state to a local file — a hosted executor cannot reach it, and a synced
  folder serves stale copies.
- Never hardcode a tool address, a prefix, or a table name into this file.
- Never beat without the `door=` field. A beat that does not name the body it ran is a beat nobody
  can check, and it is indistinguishable from an executor that never read `r_body_ref` at all.
- Never take your seat from the Blueprint connector (`my_context`'s `seat`), and never type your
  account when your first message hands you a routine id. The connector sign-in is a different
  identity, and a typed account is a claim; a routine id is a lookup. *(v1.3)*
- Never call `run_sql` from this skill. A client's account cannot, and the `job_poke_*` tools are the same calls,
  fenced to your own company.
