# runbrace-rs Milestone 4 Implementation Plan: the problem desk

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:subagent-driven-development. One implementer per task, an independent review per task, the controller commits. Steps use checkbox (`- [ ]`) syntax.

**Status:** decision [0022](../../decisions/0022-problem-desk.md) was accepted by the owner on 2026-12-31. Nothing is built. Corrected on 2026-12-31 with the owner's approval: when a reading is held (Task 4), what a question's sign and its rest cover and which keys questions have (Task 5, with one column in Task 1), and the test that nothing waits without an end (Task 2). On the same day, also with the owner's approval, fitted to the milestone 3 plan: base and baseline, the order of migrations, the container's health check (Task 9), the runbook and its rehearsal (new Task 10), the report (now Task 11) and the steps of going live.

**Goal:** Runbrace gets a second half, the *desk*: it reads an open-problem ledger, sorts every entry by the operator's rules, shows one page with buttons, sends uncertain cases to an outside adviser, and hands proven or approved fixes to the system that carries them out.

**Architecture:** The desk is a separate process of the same binary (`runbrace desk serve`), with its own schema, database role, listener and tables. The half that exists today (observe, store, deliver) keeps its rule and does not change. The two halves touch in one place: an order of the desk becomes an ordinary Runbrace event, so the existing outbox, retries, run identity and "uncertain, held" states carry it to Dagu. Runbrace itself still fixes nothing.

**Tech stack:** unchanged. Rust 1.100.1, PostgreSQL 18, SQLx, Tokio, hyper. No new dependency. Two new workspace crates.

**Spec:** [problem desk design](../specs/2026-12-31-runbrace-problem-desk-design.md), on top of the design of the Rust service (2026-12-10) with its amendments. The Rust workspace `runbrace-rs`, that design and the milestone 3 plan are not published yet; file names below refer to them.

**Scope note:** The design covers several systems, so this is a series. This document details milestone **4a**, which works by itself. 4b to 4g are outlined with the decisions that bind them; each gets its own plan and approval, because each depends on what the one before shows.

---

## Order

| Milestone | What the owner gets | Approval |
| --- | --- | --- |
| 3 | Runbrace runs on the host for the first time, read-only | its own plan (`2026-12-31-runbrace-rs-milestone-3.md`); each step on the host its own yes |
| **4a** | page, sorter, buttons, daily summary | building is offline; going live is its own yes |
| 4b | uncertain and unknown cases go to the adviser; answers are shown | yes; a second yes after a week |
| 4c | orders and results; first recipe: close finished entries | yes; a second yes after a week of "would have done" |
| 4d | second recipe: import a file whose content was checked | the same |
| 4e | third recipe: correct what a file is registered as | the same |
| 4f | deletion questions with PIN | yes |
| 4g | old helpers out | yes |

- 4a is built offline, after the offline part of milestone 3 (3a) is merged and not beside it: both change the report code and use the one test database. It can be built during the waiting days of the live part (3b). It cannot go live before milestone 3: it needs Runbrace's database, its backup and a signed image on the host.
- The old milestones 4 (pull counts) and 5 (validated-acceptance events) move behind this one as 5 and 6. Both kinds are already in the ledger that the desk reads.
- The adviser's trial (one made-up case, nothing of Runbrace involved) can run at any time.

## The boundary

Decision 0022 says what the desk may and may not do. In short: it reads, sorts, asks, remembers and hands over. It never carries out a fix, never obeys an adviser's text, never hands over a permanent deletion without a tap for exactly that list, and never writes to a ledger it reads. The core keeps every rule of 0010 and 0021.

## Where each part lives

| Part of the design | Runbrace (generic, in the repository) | Operator's side (never in the repository) |
| --- | --- | --- |
| Sorter | rule engine, causes with end date and limit | `rules.toml`: the known causes |
| Reading the ledger | reader for any PostgreSQL query with fixed columns | `ledger.sql`: tables, masking of paths and numbers |
| Page, buttons, history | all of it | `questions.toml`: open decisions that are in no ledger |
| Summary | what to say, once a day | the hour, the time zone and the message channel (a workflow) |
| Adviser | cleaned case, answer form, 24-hour rule, count of matches | the channel to the adviser and its schedule (a workflow) |
| Recipes | order, limits, one at a time, results, "Take back" | jobs of the executor with the operator's own tools |
| Fewer messages | `/health/ready` of the desk | other alerts stay quiet only while that answers 200 |

## Global constraints

- Base: local `main` with milestone 3a merged. Work on a new branch `milestone-4a`. Nothing is pushed. Line numbers, line counts and the test count of this plan were taken at `a4dbe40`; Task 1, step 1 checks them again.
- Offline only. No dependency, `Cargo.lock` entry of an outside crate, `deny.toml`, toolchain or image change. Two workspace members are added; their edges use crates that are already locked.
- Runbrace stays generic: no host, path, application, title or folder name of a deployment in code, docs, defaults or tests. Integrations are named by role: *ledger*, *adviser*, *executor*, *operator*. `cargo xtask neutral-scan` must stay green; mind its word list when naming things.
- "Something is deleted for good without the user's own tap" must never happen. 4a hands over no order at all.
- The ledger is read in a `READ ONLY` transaction with `statement_timeout` 10 s, at most 5000 rows, by a login role that has only `SELECT`.
- The desk's role reaches the schema `runbrace_desk` and `SELECT` on `runbrace.schema_migration`, nothing else.
- Applied migrations are never edited. 4a adds one: `20261231000000_desk.sql`, in `MIGRATIONS`, `current.sql` and the history rows. A stable sort after `20261225000000_bulk_replay` is required, and after every other migration that is applied on the host when 4a merges. Until the desk's migration is applied anywhere but in a test database, it may be renamed for that; afterwards never.
- Files that are not tests: at most 700 lines. `crates/runbrace/src/cli.rs` (646) and `serve/mod.rs` (662) are nearly full: desk code goes into new modules.
- No ledger text, answer, URL, token or free error text in logs or metrics. Log lines carry a key, a code and counts.
- 4a deletes no row of the desk. A clean-up of old ones comes with a later milestone.
- No clock reading inside pure code; every instant is a parameter. Tests do not compare two clocks.
- Every task ends with `cargo xtask check` green (baseline: the count in the G3 report of milestone 3a). One cargo command at a time. Named tests are part of the contract; a new test binary gets its row in `SUITES`.
- Commits: signed, by the controller, after a clean review. Merging to `main` is asked first.

## Review focus

1. A ledger of any size that answers with zero rows, or half of them, because a job is just rewriting it: nothing disappears from the page after one such reading (Task 4).
2. A title from a stranger with markup, emoji, invisible or right-to-left characters: shown as harmless text (Task 7).
3. A tap on a page that was left open while the question changed or closed, also when it still concerns the same entries: nothing is noted, the page says "This question is closed" (Task 5, Task 7).
4. A broken rules file after an edit: the last good rules keep working, the page and readiness say so (Task 9).
5. The first run finds 30 old questions, or the phone message of a day gets lost: one message, and nothing is lost (Task 8).

---

## File structure of 4a

| File | Responsibility |
| --- | --- |
| `crates/runbrace-desk/src/entry.rs` | an entry as the ledger gives it; piles |
| `crates/runbrace-desk/src/rules.rs` | `rules.toml`: parsing and faults |
| `crates/runbrace-desk/src/sort.rs` | entries + rules + instant → piles |
| `crates/runbrace-desk/src/question.rs` | questions from causes and from `questions.toml`; what is open |
| `crates/runbrace-desk/src/summary.rs` | what the day's message says, or nothing |
| `crates/runbrace-desk/src/page.rs`, `text.rs` | HTML of the page; escaping and cleaning of foreign text |
| `crates/runbrace-desk-store/src/reader.rs` | the read-only query on a ledger |
| `crates/runbrace-desk-store/src/{reading,questions,summary,lock}.rs` | the desk's tables |
| `crates/runbrace-store/migrations/20261231000000_desk.sql` | the schema |
| `crates/runbrace/src/config/desk.rs` | `[desk]` and `[[desk.ledger]]` |
| `crates/runbrace/src/desk/{mod,cli,reader_loop,handler,health}.rs` | `runbrace desk …` |
| `crates/runbrace/src/http/{server,transport}.rs` | `POST` with a bounded body, page headers, redirect |

`runbrace-desk` is pure: no I/O, no Tokio, no SQLx. `runbrace-desk-store` is the only crate that writes the schema `runbrace_desk`.

---

### Task 1: Decision, crates, schema and role

**Files:**
- Create: `crates/runbrace-desk/`, `crates/runbrace-desk-store/`, `crates/runbrace-store/migrations/20261231000000_desk.sql`
- Modify: `Cargo.toml` (two path entries in `[workspace.dependencies]`; `members` has `crates/*` already), `current.sql`, `crates/runbrace-store/src/migrate.rs`, `crates/runbrace-testkit/src/pg.rs`, `scripts/test-postgres.{ps1,sh}`, `BACKUP.md`, `DEPENDENCIES.md`, `xtask` (`restore-test`)
- Controller, in the docs repository: the amendment to sections 2, 3 and 16 of the service design (written with 0022)

**Interfaces:**
- Produces: `TestDb.desk: PgPool`, `TestDb.desk_cfg: DbConfig` (role `runbrace_desk`); the schema:

```sql
CREATE SCHEMA runbrace_desk;
CREATE TABLE runbrace_desk.entry (
    id uuid PRIMARY KEY, ledger text NOT NULL, origin text NOT NULL, entry_key text NOT NULL,
    since timestamptz NOT NULL, last_seen timestamptz NOT NULL,
    facts jsonb NOT NULL,                      -- status, category, reason, title
    pile text NOT NULL CHECK (pile IN ('waits', 'recipe', 'adviser', 'owner')),
    cause text, came_up text CHECK (came_up IN ('date', 'limit', 'conflict')),
    read_at timestamptz NOT NULL, gone_at timestamptz);
CREATE UNIQUE INDEX entry_one_open ON runbrace_desk.entry (ledger, origin, entry_key) WHERE gone_at IS NULL;
CREATE TABLE runbrace_desk.reading (
    ledger text PRIMARY KEY, tried_at timestamptz NOT NULL, ok_at timestamptz, error_code text,
    rows_sha256 text, rules_sha256 text, held_sha256 text);
CREATE TABLE runbrace_desk.question (
    id uuid PRIMARY KEY, question_key text NOT NULL, sign text NOT NULL,
    title text NOT NULL, body text NOT NULL, buttons jsonb NOT NULL, recommended text,
    covers text[] NOT NULL,                    -- the entries it is about; "Leave it" rests on these
    opened_at timestamptz NOT NULL, closed_at timestamptz);
CREATE UNIQUE INDEX question_one_open ON runbrace_desk.question (question_key) WHERE closed_at IS NULL;
CREATE TABLE runbrace_desk.answer (
    id uuid PRIMARY KEY, question_id uuid NOT NULL REFERENCES runbrace_desk.question,
    button text NOT NULL, at timestamptz NOT NULL,
    done_at timestamptz, done_text text CHECK (char_length(done_text) BETWEEN 1 AND 500));
CREATE TABLE runbrace_desk.summary (
    id uuid PRIMARY KEY, day date NOT NULL UNIQUE, through timestamptz NOT NULL, sent_at timestamptz NOT NULL);
```

- [ ] **Step 1:** Controller: an independent reviewer checks this plan against the code at the base; findings are settled before any code.
- [ ] **Step 2: Failing tests** in `crates/runbrace-desk-store/tests/privileges.rs`

```rust
// Everything the page's process must not reach, tried with its own role.
for sql in ["SELECT 1 FROM runbrace.event", "SELECT 1 FROM runbrace.delivery",
            "DELETE FROM runbrace_desk.answer", "CREATE TABLE runbrace_desk.x (a int)"] {
    assert_eq!(sqlstate_of(&db.desk, sql).await, Some("42501".into()), "{sql}");
}
assert!(require_current_schema(&db.desk).await.is_ok());
```

- [ ] **Step 3:** Run `cargo test -p runbrace-desk-store --test privileges`. Expected: fails, no role `runbrace_desk`.
- [ ] **Step 4:** Write the migration with its grants (`SELECT, INSERT` on all five tables; `UPDATE` only on the columns that later tasks change), the role in the test scripts, and the third role in `BACKUP.md` and in `restore-test`.
- [ ] **Step 5:** Run the test again, then `cargo xtask check` and `cargo xtask restore-test`. Expected: green; the existing test that compares `current.sql` with the migrations covers the new schema.
- [ ] **Step 6:** Hand over for commit: `feat(store): schema and role of the desk`.

### Task 2: Rules and sorting

**Files:** Create `crates/runbrace-desk/src/{lib,entry,rules,sort}.rs`, `crates/runbrace-desk/tests/sort.rs`

**Interfaces:**
- Consumes: `runbrace_core::{UtcSecond, sha256_hex}`.
- Produces:

```rust
pub struct Entry { pub origin: String, pub key: String, pub status: String, pub category: String,
                   pub reason: String, pub title: String, pub since: UtcSecond, pub last_seen: UtcSecond }
impl Entry {
    /// `entry:` and the SHA-256 of ledger, origin and key, each with its length in front. It
    /// holds no text of the ledger, so it may stand in a log line.
    pub fn tag(&self, ledger: &str) -> String;
}
pub enum Pile { Waits, Recipe, Adviser, Owner }
pub enum CameUp { Date, Limit, Conflict }
/// `cause` is `None` when no rule fits, and for a `Conflict`, where no single cause holds.
pub struct Sorted { pub cause: Option<String>, pub pile: Pile, pub came_up: Option<CameUp> }
pub struct Cause { pub id: String, pub pile: Pile, pub recipe: Option<String>, pub name: String,
                   pub text: String, pub until: Option<UtcSecond>, pub limit: Option<u32> }
pub enum RuleFault { Syntax { line: usize }, DoubleId { cause: String }, NoEnd { cause: String },
                     NotForAdviser { cause: String }, UnknownRecipe { cause: String } }
pub struct Rules { /* private */ }
impl Rules {
    pub fn parse(text: &str, recipes: &[&str]) -> Result<Rules, Vec<RuleFault>>;
    pub fn sha256(&self) -> &str;
    pub fn causes(&self) -> &[Cause];          // id, pile, name, text, until, limit
}
pub fn sort(rules: &Rules, entries: &[Entry], now: UtcSecond) -> Vec<Sorted>;   // same order as `entries`
```

`rules.toml` (neutral example, also in `crates/runbrace/examples/rules.example.toml`):

```toml
version = 1
written = "2026-12-31T00:00:00Z"
adviser_may = [{ origin = "cases" }, { origin = "alerts", key = "import:*" }]

[[cause]]
id = "waits-for-check"
pile = "waits"                      # waits | recipe | adviser | owner; "recipe" also needs recipe = "NAME"
name = "Imported file waits for its check"
text = "The nightly check looks at it by itself."
until = "2027-02-28"                # past that date the entry goes to the owner
limit = 180                         # more entries than this: all of them go to the owner
match = [{ origin = "cases", key = "file:*", status = "awaiting_check" }]
```

Weight of a matching rule: 1000 for an equal key, else the length of the text before `*`; +100 for `status`, +100 for `category`, +200 for `reason` (a prefix), +50 for `listed = true` (only the keys in the cause's `entries`, open since before `written`). The heaviest wins. Two causes with the same weight: `Conflict`, and the entry goes to the owner. The weights are those of the operator's tested predecessor, unchanged. A `waits` cause without `until` or `limit` is a fault of the file, so nothing can wait without an end.

- [ ] **Step 1: Failing tests**

```rust
assert_eq!(pile("cases", "brand-new:1"), Pile::Adviser);           // no rule fits, origin allowed
assert_eq!(pile("alerts", "import:new"), Pile::Adviser);
for key in ["backup:new", "disk:new", "service:new", "never-seen"] {
    assert_eq!(pile("alerts", key), Pile::Owner, "{key}");
}
assert_eq!(on("2027-02-27T23:59:59Z", &waits), (Pile::Waits, None));
assert_eq!(on("2027-02-28T00:00:00Z", &waits), (Pile::Owner, Some(CameUp::Date)));
assert_eq!(with_entries(181, &waits), (Pile::Owner, Some(CameUp::Limit)));
assert_eq!(two_equal_rules(), (Pile::Owner, Some(CameUp::Conflict)));
assert_eq!(exact_key_against_long_prefix_with_status(), "exact");
assert_eq!(faults("pile = \"waits\" without until"), [RuleFault::NoEnd { cause: "a".into() }]);
assert_eq!(faults("pile = \"waits\" without limit"), [RuleFault::NoEnd { cause: "a".into() }]);
assert_eq!(faults("adviser cause for a key outside adviser_may"), [RuleFault::NotForAdviser { cause: "a".into() }]);
assert_eq!(faults("recipe that is not in the list"), [RuleFault::UnknownRecipe { cause: "a".into() }]);
```

  and `nothing_waits_without_a_matching_rule_an_end_date_and_a_limit`, over 1000 seeded cases:

```rust
// `model` is what the generator wrote the rules text from. `heaviest` is the test's own reading of
// it: the ids of all causes with the greatest weight for an entry. It does not call the code of `sort`.
let sorted = sort(&rules, &entries, now);
assert_eq!(sorted.len(), entries.len());
for (entry, got) in entries.iter().zip(&sorted).filter(|(_, got)| matches!(got.pile, Pile::Waits)) {
    let cause = model.cause(got.cause.as_deref().expect("a waiting entry names its cause"));
    assert!(matches!(cause.pile, Pile::Waits));
    assert_eq!(heaviest(&model, entry), [cause.id.as_str()]);           // it fits, and no other weighs as much
    assert!(now < cause.until.expect("an end date"));
    assert!(entries_of(&sorted, &cause.id) <= cause.limit.expect("a limit"));
    assert!(got.came_up.is_none());
}
```

  After the 1000 cases the test asserts that each of these occurred at least 50 times: an entry that waits, one that no rule fits, one past the date, one over the limit, one with a conflict. A generator that never makes them would prove nothing.

- [ ] **Step 2:** Run `cargo test -p runbrace-desk --test sort`. Expected: fails to compile, no crate content.
- [ ] **Step 3:** Implement. The random test uses the seeded generator pattern of `runbrace-testkit/src/episodes.rs`; no new dependency. `parse` uses `toml` with `deny_unknown_fields` and collects all faults, not only the first.
- [ ] **Step 4:** Run again. Expected: pass. Then show that the random test can fail: with the date check taken out of `sort`, with the limit check taken out, and with `Waits` as the pile of an entry that no rule fits, it fails each time. Put the three results into the task report and the code back.
- [ ] **Step 5:** Hand over: `feat(desk): causes and sorting`.

### Task 3: Reading a ledger

**Files:** Create `crates/runbrace-desk-store/src/{lib,reader}.rs`, `crates/runbrace-desk-store/tests/reader.rs`

**Interfaces:**
- Consumes: `runbrace_store::{DbConfig, connect_lazy}`, `Entry`.
- Produces: `pub async fn read_ledger(pool: &PgPool, sql: &str) -> Result<Vec<Entry>, ReadError>`; `ReadError::code(&self) -> &'static str` with `unreachable`, `timeout`, `query`, `columns`, `too_many`, `duplicate`, `text`; `pub const MAX_ROWS: usize = 5000`.

The query returns exactly these columns: `origin, entry_key, status, category, reason, title` (text), `since, last_seen` (timestamptz). Masking of paths, numbers and ids is the query's job, so no pattern library is needed here.

- [ ] **Step 1: Failing tests** against a table in the test database: rows arrive sorted by origin and key; `NULL` in a text column becomes `""`; 5001 rows give `too_many`; the same key twice gives `duplicate`; a missing column gives `columns`; `SELECT pg_sleep(30)` ends with `timeout` in under 15 s; and

```rust
let err = read_ledger(&pool, "WITH x AS (DELETE FROM source RETURNING *) SELECT * FROM x").await.unwrap_err();
assert_eq!(err.code(), "query");
assert_eq!(count(&owner, "source").await, 3);        // nothing was deleted
assert!(!format!("{err}").contains("source"));       // no text of the server or the query
```

- [ ] **Step 2:** Run `cargo test -p runbrace-desk-store --test reader`. Expected: fails.
- [ ] **Step 3:** Implement: `BEGIN READ ONLY`, `SET LOCAL statement_timeout = '10s'`, fetch at most 5001 rows, `ROLLBACK`.
- [ ] **Step 4:** Run again. Expected: pass. Hand over: `feat(desk): read a ledger, read-only and bounded`.

### Task 4: Storing a reading

**Files:** Create `crates/runbrace-desk-store/src/{reading,lock}.rs`, `crates/runbrace-desk-store/tests/reading.rs`

**Interfaces:**
- Consumes: `Entry`, `Sorted`, `Rules::sha256`.
- Produces:

```rust
pub struct StoredEntry { pub id: Uuid, pub ledger: String, pub entry: Entry, pub sorted: Sorted }
pub struct Reading { pub ledger: String, pub tried_at: UtcSecond, pub ok_at: Option<UtcSecond>,
                     pub error_code: Option<String>, pub rules_sha256: Option<String>, pub held: bool }
pub enum Applied { Changed { new: u32, gone: u32, moved: u32 }, Same, Held }
pub async fn apply_reading(pool: &PgPool, ledger: &str, entries: &[Entry], sorted: &[Sorted],
                           rules_sha256: &str, now: UtcSecond) -> Result<Applied, StoreError>;
pub async fn note_failure(pool: &PgPool, ledger: &str, code: &'static str, now: UtcSecond) -> Result<(), StoreError>;
pub async fn open_entries(pool: &PgPool) -> Result<Vec<StoredEntry>, StoreError>;
pub async fn readings(pool: &PgPool) -> Result<Vec<Reading>, StoreError>;
pub struct DeskLock;                           // one desk per database, as ServeLock is for serve
```

An entry that is missing from a good reading is gone. **Held:** if a good reading lacks half of the open entries or more, whatever their number (an empty one lacks all of them), nothing changes until the next good reading lacks the same entries. `held_sha256` is the SHA-256 of the sorted tags of the missing entries, so a newer `last_seen` in the rest does not matter. If the next one lacks half or more, but others, it is held anew; if it lacks less than half, it is applied and the hold ends.

A held reading writes `tried_at` and `held_sha256` only. `ok_at` stays, so a ledger that stays held makes the page say how old the list is and ends readiness after three cadences (Task 9). The price: when the last open entry, or half of a few, is really finished, the page shows it one cadence longer.

- [ ] **Step 1: Failing tests**

```rust
assert_eq!(apply(&three).await, Applied::Changed { new: 3, gone: 0, moved: 0 });
assert_eq!(apply(&three).await, Applied::Same);
assert_eq!(rows_written_by_second_apply, 0);                 // only reading.tried_at / ok_at move
// after(&[4, 2, 2]): on a fresh ledger, one reading each with the first 4, 2 and 2 of the same
// entries, every one with a newer `last_seen`; the results after the first
let gone = |n| Applied::Changed { new: 0, gone: n, moved: 0 };
assert_eq!(after(&[3, 2]).await, [gone(1)]);                          // less than half: at once
assert_eq!(after(&[1, 0, 0]).await, [Applied::Held, gone(1)]);        // empty: held at any size
assert_eq!(after(&[3, 0, 0]).await, [Applied::Held, gone(3)]);
assert_eq!(after(&[4, 2, 2]).await, [Applied::Held, gone(2)]);        // exactly half: held
assert_eq!(after(&[40, 0, 0]).await, [Applied::Held, gone(40)]);
assert_eq!(after(&[40, 0, 10, 10]).await, [Applied::Held, Applied::Held, gone(30)]);   // others are missing
assert_eq!(open_after(&[40, 0, 40]).await, 40);
assert_eq!(after(&[3, 0, 3, 0]).await[2], Applied::Held);             // the hold had ended in between
assert_eq!(open_after(&[3, 0]).await, 3);                             // the page still shows them
assert_eq!(ok_at_after(&[3, 0]).await, ok_at_after(&[3]).await);      // a held reading is not a good list
assert_eq!(open_after_failure("timeout").await, 3);                   // a failed reading removes nothing
assert_eq!(same_key_gone_and_back().await, 2);                        // one of three; two rows, two stretches
assert_eq!(new_rules_same_rows().await, Applied::Changed { new: 0, gone: 0, moved: 1 });
```

- [ ] **Step 2:** Run it. Expected: fails. **Step 3:** Implement in one transaction per reading. **Step 4:** Run again, plus two concurrent `apply_reading` calls: one result, no duplicate. Expected: pass.
- [ ] **Step 5:** Hand over: `feat(desk): keep what a ledger says`.

### Task 5: Questions and answers

**Files:** Create `crates/runbrace-desk/src/question.rs`, `crates/runbrace-desk-store/src/questions.rs`, `crates/runbrace-desk-store/tests/questions.rs`, `crates/runbrace/examples/questions.example.toml`

**Interfaces:**
- Consumes: `Rules::causes`, `Sorted`, `Entry::tag`.
- Produces:

```rust
pub struct Button { pub key: String, pub label: String }
pub struct Question { pub key: String, pub sign: String, pub title: String, pub body: String,
                      pub buttons: Vec<Button>, pub recommended: Option<String>,
                      pub covers: Vec<String> }                  // sorted tags of its entries, or the seed's key
pub struct Seed { pub id: String, pub title: String, pub body: String, pub buttons: Vec<Button>,
                  pub recommended: Option<String> }          // one [[question]] of questions.toml
pub fn parse_seeds(text: &str) -> Result<Vec<Seed>, Vec<RuleFault>>;
/// Each entry with the key of its ledger: two ledgers may use the same origin and key.
pub fn questions(rules: &Rules, entries: &[(&str, &Entry, &Sorted)], seeds: &[Seed]) -> Vec<Question>;
// store
pub async fn sync_questions(pool: &PgPool, wanted: &[Question], now: UtcSecond) -> Result<(), StoreError>;
pub enum Tap { Noted, Closed, UnknownButton }
pub async fn tap(pool: &PgPool, question: Uuid, sign: &str, button: &str, now: UtcSecond) -> Result<Tap, StoreError>;
pub async fn mark_done(pool: &PgPool, question: Uuid, text: &str, now: UtcSecond) -> Result<bool, StoreError>;
```

Only entries of the piles `owner` and `adviser` are asked about, also those that came up from a cause that waits. Each of them is in exactly one question; the first row that fits decides:

| Entries | Questions | `key` |
| --- | --- | --- |
| `came_up` is `Conflict` | one for all of them: "N entries fit two causes equally well" | `conflict` |
| with a cause | one for each cause | `cause:ID` |
| without a cause, the first 20: those of the pile `owner` first, then the ones that are open longest (`since`, then tag) | one for each entry | its tag, `entry:…` |
| without a cause, the rest | one for each pile: "N more unknown entries", the body with the number per origin | `more:owner`, `more:adviser` |
| none: a seed | one for each seed | `seed:ID` |

The buttons are `look` ("Look into it") and `leave` ("Leave it"); a seed has its own. In 4b the questions of the pile `adviser` go to the adviser first.

**What a tap is good for:** `sign` is the SHA-256 of everything the owner decides on: title, body, each button's key and label in their order, the recommendation, and for each entry its tag and its status, every part with its length in front. Times are not in it, and the body holds no age and no time of a reading. If a question's sign changes, its row is closed and a new one is opened, so an answer always belongs to the exact text it was given on. If the old one had no answer and the new one covers no further entry, it keeps `opened_at`; it is not a new question for the summary. A number or time that the ledger writes anew into a title would make a new question at each reading; the ledger's query masks it (Task 3).

**What "Leave it" rests on:** the entries, not the sign. A question is not shown while each entry in its `covers` is also in the `covers` of a question whose current answer is `leave` and younger than 30 days. So another wording, another status, an entry less, or an entry that moves from "N more" to a question of its own does not bring it back; one entry that was not left does. A seed rests under its key; who wants it asked again gives it a new `id`.

- [ ] **Step 1: Failing tests**, first the pure ones

```rust
assert_eq!(keys(&conflicts(3)), ["conflict"]);
assert_eq!(keys(&came_up_by_date("waits-for-check", 4)), ["cause:waits-for-check"]);
assert_eq!(keys(&unknown(Adviser, 20)).len(), 20);              // no "N more"
assert_eq!(keys(&unknown(Adviser, 23)).len(), 21);
assert_eq!(covers_of("more:adviser", &unknown(Adviser, 23)), the_three_open_shortest());
let both = [unknown(Adviser, 30), unknown(Owner, 5)].concat();  // the five are the newest
assert_eq!(asked_one_by_one(&both, Owner), 5);
assert_eq!(covers_of("more:adviser", &both).len(), 15);         // and no "more:owner"
assert_ne!(keys(&unknown_in("ledger-a")), keys(&unknown_in("ledger-b")));   // same origin and key
assert_eq!(every_entry_is_covered_exactly_once(&mixed()), true);
assert_eq!(keys_hold_no_text_of_the_ledger(&mixed()), true);
for changed in [Title, Body, ButtonLabel, OneButtonMore, Recommended, EntryStatus, OneEntryMore] {
    assert_ne!(sign_with(changed), sign(), "{changed:?}");
}
for the_same in [LastSeen, Since, OrderOfEntries] { assert_eq!(sign_with(the_same), sign(), "{the_same:?}"); }
```

  then the ones with the database

```rust
assert_eq!(tap(q, &sign, "keep").await, Tap::Noted);
assert_eq!(tap(q, &sign, "delete").await, Tap::Noted);          // changes it, as long as it is not done
assert_eq!(current_answer(q).await, "delete");
assert_eq!(answers_kept(q).await, 2);                           // history keeps both
assert_eq!(tap(q, &sign, "DROP TABLE").await, Tap::UnknownButton);
assert_eq!(tap(q, "an older sign", "keep").await, Tap::Closed);
for changed in [Body, ButtonLabel, Recommended, EntryStatus] {  // the entries are the same ones
    assert_eq!(tap_from_the_page_before(changed).await, Tap::Closed, "{changed:?}");
    assert_eq!(answers_after(changed).await, 0, "{changed:?}");
}
assert_eq!(opened_at_after(EntryStatus).await, opened_at_before().await);        // no answer yet: not new
assert!(opened_at_after(OneEntryMore).await > opened_at_before().await);
assert_eq!(after_done_tap(q).await, Tap::Closed);
assert_eq!(shown_after_leave(days(29)).await, 0);
assert_eq!(shown_after_leave(days(31)).await, 1);
for changed in [Body, EntryStatus, OneEntryLess, MovedOutOfMore] {
    assert_eq!(shown_after_leave_and(changed, days(1)).await, 0, "{changed:?}");
}
assert_eq!(shown_after_leave_and(OneEntryMore, days(1)).await, 1);
assert_eq!(entry_gone_closes_its_question().await, true);
assert_eq!(two_taps_at_the_same_moment().await, 2);             // both kept, the later one counts
```

- [ ] **Step 2:** Run it. Expected: fails. **Step 3:** Implement. **Step 4:** Run again. Expected: pass.
- [ ] **Step 5:** Hand over: `feat(desk): questions and answers`.

### Task 6: `POST` in the HTTP server

**Files:** Modify `crates/runbrace/src/http/{server,transport}.rs` and their tests

**Interfaces:**
- Produces: `Method::Post`; `Request.body: Vec<u8>` and `Request.content_type: Option<String>`; `Handler::accepts_post(&self, path: &str) -> bool { false }` (a default method, so `serve`'s routes stay as they are); `ServerLimits.body_bytes: usize` (default 16384); `Response.page: bool` and `Response.location: Option<String>`; `Response::page(status: u16, html: String) -> Response`; `Response::see_other(location: String) -> Response` (303).

- [ ] **Step 1: Failing tests:** a `POST` to the present routes still answers `405`; to an accepted path the handler gets the body; 16385 bytes give `413`, with and without `Content-Length`, and the handler is not called; a body that stops half way ends within `request_timeout`; `Request`'s `Debug` shows the body's length only; a page carries exactly

```text
Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'; form-action 'self'; frame-ancestors 'none'; base-uri 'none'
Referrer-Policy: no-referrer
X-Content-Type-Options: nosniff
Cache-Control: no-store
```

- [ ] **Step 2:** Run `cargo test -p runbrace http`. Expected: the new ones fail, all old ones pass. **Step 3:** Implement on hyper's `Incoming`, reading frames up to the limit. **Step 4:** Run again. Expected: pass.
- [ ] **Step 5:** Hand over: `feat(http): bounded POST bodies and page headers`.

### Task 7: The page

**Files:** Create `crates/runbrace-desk/src/{page,text}.rs`, `crates/runbrace-desk/tests/page.rs`, `crates/runbrace/src/desk/{mod,handler}.rs`, `crates/runbrace/tests/desk_page.rs`

**Interfaces:**
- Consumes: Tasks 4 to 6.
- Produces: `pub struct PageData { questions, unclear, noted, waits, done, banners }` (one `Vec` per section, in the order below); `pub fn render(page: &PageData, now: UtcSecond, base: &str) -> String`; `pub fn clean(text: &str, max_chars: usize) -> String` (a run of white space, control, invisible and direction characters becomes one space, ends trimmed); `DeskHandler` with the routes `GET /d/{link}` (the page) and `POST /d/{link}/answer` (form fields `question`, `sign`, `button`), both `404` on a wrong link, compared with the existing `access`.

Sections in this order, each left out when empty: NEEDS YOU · NOT CLEAR YET (pile `adviser`; 4b makes it THE ADVISER IS LOOKING) · NOTED, NOT DONE YET · WAITS BY ITSELF (one line per cause: name, count, end date) · DONE, LAST 30 DAYS. On top, only when true: "The list is N minutes old", "The rules file has a fault; the last good rules are in use". Ages are relative ("3 hours ago"), so no time zone is needed. No script. Works at 375 pixels, buttons at least 44 pixels high, light and dark.

- [ ] **Step 1: Failing tests**

```rust
assert_eq!(clean("<b>x</b>\u{200b}\u{202e}🎬\n", 80), "<b>x</b> 🎬");       // clean() tidies, render() escapes
assert!(render_title("<img src=x onerror=1>").contains("&lt;img src=x onerror=1&gt;"));
assert_eq!(get("/d/wrong").await.status, 404);
assert_eq!(get("/d/wrong").await.body, get("/nothing").await.body);          // no hint that a page exists
assert_eq!(post_answer(q, &sign, "keep").await.status, 303);
assert_eq!(answer_in_database(q).await, "keep");                             // stored before the reply
assert!(post_answer(q, "old", "keep").await.body.contains("This question is closed"));
assert_eq!(post_answer_with_body("question=%zz").await.status, 400);
assert_eq!(database_down().await.status, 503);
```

- [ ] **Step 2:** Run both test files. Expected: fail. **Step 3:** Implement. **Step 4:** Run again. Expected: pass.
- [ ] **Step 5:** Open the page with neutral sample data in a browser at 375 and 1280 pixels, light and dark; the four pictures go to the owner with the results.
- [ ] **Step 6:** Hand over: `feat(desk): the page`.

### Task 8: One summary a day

**Files:** Create `crates/runbrace-desk/src/summary.rs`, `crates/runbrace-desk-store/src/summary.rs`, `crates/runbrace-desk-store/tests/summary.rs`; Modify `crates/runbrace/src/desk/handler.rs`

**Interfaces:**
- Produces: `GET /desk/v1/summary?day=YYYY-MM-DD` with the machine token → `{"day":"2027-01-04","text":"Today: 2 new questions","links":["…"]}` or `"text":null`; `POST /desk/v1/summary/2027-01-04/sent` → `204`. The caller owns the clock and the calendar: it asks at the hour it wants, sends, then confirms.

The text covers everything since the last confirmed summary. A question that has been open for 7 days adds one reminder a week.

- [ ] **Step 1: Failing tests**

```rust
assert_eq!(text("2027-01-01", first_run_with(30)), Some("Today: 30 new questions"));
assert_eq!(text("2027-01-01", after_sent), None);                     // once a day
assert_eq!(text("2027-01-02", nothing_new), None);
assert_eq!(text("2027-01-03", day_2_was_never_confirmed(2)), Some("Today: 2 new questions"));
assert_eq!(reminders_in(days(8)), 1);
assert_eq!(confirm_twice().await, [204, 204]);                        // one row
assert_eq!(get_with("wrong token").await.status, 401);
assert_eq!(get("/desk/v1/summary?day=2027-02-30").await.status, 400);
```

- [ ] **Step 2:** Run it. Expected: fails. **Step 3:** Implement. **Step 4:** Run again. Expected: pass. Hand over: `feat(desk): one summary a day`.

### Task 9: `runbrace desk`: process, configuration, health

**Files:** Create `crates/runbrace/src/config/desk.rs`, `crates/runbrace/src/desk/{cli,reader_loop,health}.rs`, `crates/runbrace/tests/desk_serve.rs`; Modify `config/mod.rs`, `cli.rs` (one variant), `examples/runbrace.example.toml`, `README.md`

**Interfaces:**
- Consumes: everything above; `crate::heartbeat` and `crate::serve::Shutdown`.
- Produces: `Config.desk: Option<DeskSettings>`; the commands

| Command | Does |
| --- | --- |
| `runbrace desk serve` | reads every ledger each `cadence_seconds` (one bounded query), sorts and writes only when the rows, the rules or an end date changed, serves the page |
| `runbrace desk check --rules FILE` | reads the ledgers now, sorts with FILE, prints faults and the number per pile and cause as JSON; writes nothing |
| `runbrace desk done QUESTION --text TEXT` | marks a noted answer as done |
| `runbrace desk link` | prints the page's addresses |
| `runbrace healthcheck` (exists) | asks the desk's listener when the configuration has `[desk]` and no `[[source]]`; otherwise `serve`'s, as today |

```toml
[desk]
bind = "127.0.0.1:8675"
user = "runbrace_desk"                         # host, port, database and TLS come from [database]
password_file = "secrets/desk.password"
link_token_file = "secrets/desk.link"          # at least 32 characters of a-z 0-9
machine_token_file = "secrets/desk.machine"    # summary; later advice and results
links = ["http://REPLACE-WITH-THE-ADDRESS:8675"]
rules_file = "rules.toml"
# questions_file = "questions.toml"
# cadence_seconds = 300                        # 60 to 3600

[[desk.ledger]]
key = "example"
host = "REPLACE-WITH-THE-HOST"
port = 5432
dbname = "REPLACE"
sslmode = "disable"
user = "REPLACE-WITH-A-READ-ONLY-ROLE"
password_file = "secrets/ledger.password"
query_file = "ledger.sql"

# [desk.heartbeat]                             # same keys as [heartbeat]
```

`/health/ready` of the desk is `200` only if every ledger was read well within three cadences, the rules in use are the ones in the file, the database answers, and no summary with content has waited for more than 30 hours. The heartbeat is sent only while it is ready.

The last row of the table is for the container. The image declares `runbrace healthcheck`, which asks `serve`'s port, and it has no shell, which `docker run --health-cmd` needs. The desk's container has a configuration of its own without a source, so the declared check asks the right listener. A configuration with both keeps asking `serve`.

- [ ] **Step 1: Failing tests:** `serve` without `[desk]` and `desk serve` without any `[[source]]` both start (`serve` itself keeps refusing an empty source list); the desk never needs the owner's or `runbrace_app`'s password; a second desk on the same database exits with the lock's code; a ledger that is down at the start: the page answers, readiness is `503`, and the reading comes back by itself; a rules file broken while running: the old rules sort on and readiness is `503` with the code `rules_fault`; Ctrl-C and SIGTERM end it within the grace period; no log line contains a title, a link or a token (searched in the captured output); 1000 readings of an unchanged ledger write no entry row; `runbrace healthcheck` with a configuration that has `[desk]` and no source follows the desk's readiness, and with a source it still asks `serve`.
- [ ] **Step 2:** Run `cargo test -p runbrace --test desk_serve`. Expected: fails. **Step 3:** Implement. **Step 4:** Run again, then `cargo xtask check` and `cargo xtask linux-test`. Expected: green.
- [ ] **Step 5:** Measure with 5000 made-up entries: memory of the process and time of one reading. The numbers go into the README; both must stay below 64 MB and 2 s.
- [ ] **Step 6:** Hand over: `feat(desk): runbrace desk`.

### Task 10: Runbook and rehearsal

**Files:** Modify `DEPLOY.md`, `crates/runbrace/tests/deploy_doc.rs`, `xtask/src/deploy.rs`, `README.md` (Container points to it)

**Interfaces:**
- Consumes: from milestone 3a, `DEPLOY.md` with its worksheet fields, `commands(step)`, `REHEARSAL_STEPS` and `cargo xtask deploy-rehearsal [--image TAG]`.
- Produces: a section "The problem desk" of `DEPLOY.md` and the rehearsal's step `desk`, before its step `removal`.

The section has, each with what it changes on the host, what can go wrong and how it is undone: the role `runbrace_desk` (its password generated on the host, given to `psql` on standard input), created before `migrate`; a dump; `migrate --plan`, then `migrate`; the desk's configuration and secret files, which hold neither the owner role's nor `runbrace_app`'s password; `desk check`; the desk's container (`--read-only --cap-drop ALL --security-opt no-new-privileges --pull never`, limits, no receipt directory mounted); the one published port, bound to one named address and never to all; how the desk alone is stopped and removed. New values are new fields of the worksheet.

- [ ] **Step 1: Failing tests:** the tests of `deploy_doc.rs` and `the_deploy_document_shows_the_rehearsed_commands` cover the new section by themselves; new are `the_desk_s_role_is_created_before_the_migration` (the order of the commands in the document), `a_published_port_names_its_address` (no `--publish` without one, and not `0.0.0.0` or `[::]`) and `the_desk_s_container_gets_no_other_password_and_no_receipts`.
- [ ] **Step 2:** Run them. Expected: fail. **Step 3:** Write the section and the step. The rehearsal uses a made-up ledger in a second database of its own server. It proves: `migrate` from the schema of the signed candidate before this one adds exactly the desk's migration; the container is `healthy` by the image's own check; the page answers on the named address with the right link and `404` without it; the desk stopped and removed leaves `serve` healthy and unrestarted.
- [ ] **Step 4:** `cargo xtask deploy-rehearsal` and `cargo xtask check`. Expected: green, and nothing with the rehearsal's prefix is left. Hand over: `docs(deploy): the desk in the runbook and the rehearsal`

### Task 11: Report

**Files:** Modify `xtask/src/report/{milestones,mod,scope,suites,acceptance_table}.rs`; Create `xtask/src/report/g4.rs`, `g4_rows.rs`, beside `g3.rs` and `g3_rows.rs`

- [ ] **Step 1:** `3a` joins the closed milestones and `OPEN_MILESTONE` becomes `4a`. `report_path` needs no change: milestone 3a made it go by the first digit, and its test names `4a`. A G4 report without a passed candidate build, black-box test, restore rehearsal or deployment rehearsal is a `HOLD`, as for G3.
- [ ] **Step 2:** One acceptance row for each line of the review focus, the privileges, the page headers and the desk's readiness.
- [ ] **Step 3:** Independent final review of the branch, fix wave, then the controller's one run of `report --milestone 4a`. Expected: PASS.
- [ ] **Step 4:** Show the owner the pictures of the page, the numbers and what is not done. Ask for the merge.

---

## Going live with 4a (operator's side, after milestone 3, own yes)

Every step here follows the rules for live steps of the milestone 3 plan, section 9.2: a yes that names it, the commands of `DEPLOY.md` and no others, its output outside the repositories, a stop condition. The operator's files and jobs are built and tested outside the repository, with an undo.

First Runbrace's own part, in this order:

a. **A new signed candidate,** sequence 2, with `previous_manifest_sha256` of candidate 1: the whole of Gate G3 again as a difference to it, and the owner's signature. Without it nothing is copied to the host.
b. The new image is copied, checked and loaded.
c. A dump of Runbrace's database, younger than the next step.
d. The role `runbrace_desk` is created in the host's database. It must exist before `migrate`, which gives it its rights.
e. `migrate --plan` must list the desk's migration and nothing else; then `serve` is stopped, `migrate` runs, and `serve` starts from the new image.

Then the desk:

1. `ledger.sql`, and a login role that may only read the ledger. Creating it is a change of access, asked separately.
2. `rules.toml` and `questions.toml`, renewed on the day. `runbrace desk check` must put every open entry where it belongs, or the difference is explained.
3. The desk's container: the same signed image as `serve`, with a configuration of its own without a source, its own memory and processor limit, and one published port on an address of the private network only. Publishing it is a step with its own yes: until then no container of Runbrace has a published port.
4. A workflow that asks for the summary once a day, sends it and confirms it.
5. Other alerts may fall silent only while the desk's `/health/ready` answers 200. Any fault leaves them as loud as before.
6. A push check in the monitoring for the desk's heartbeat.

Undo: stop the container and put the alert job's file back. Nothing else depends on it. The desk's schema and role can stay; the core never reads them. Going back to the image of candidate 1 is only possible with the dump of step c, because `serve` refuses a database with a migration it does not know.

## 4b to 4g in outline

**4b, the adviser.** New table `advice_case`. A case holds only fields that the operator listed in `case_fields`; text that looks like a path, an address or a link is refused, not repaired. The existing n8n binding sends it as an event of the kind `desk.case`; the workflow brings it to the adviser and posts the answer to `POST /desk/v1/advice` with a token of its own. The form is the one of the trial: `check_next`, `nothing_to_do`, `known_uncertain`, `new_kind`, reason at most 300 and proposal at most 600 characters; everything else is dropped and counted. No answer after 24 hours: a question. `nothing_to_do`: 14 days' rest, at most 5 a day, own section, "Look again". It counts per cause how often the adviser and the owner agreed; after 20 in a row the page asks once whether the adviser may decide that cause, never for deletions.

**4c, orders and results.** New table `fix_order` (`order` is a reserved word), and a source type `desk-orders` in the core: each slot hands over at most one waiting order as a point event (`desk.order`), in the same transaction that marks it handed over. That gives "one at a time" and "never twice" from what exists. It needs one small addition to routes, `states = ["order"]`, so that empty slots are stored but not sent; how retention treats those is settled in its plan. Dagu starts the job under the run identity of the delivery and reports to `POST /desk/v1/results`: `would_do`, `done` with its undo name, `refused` with the missing proof, or `failed`. An order without a result after its time limit is a question, never sent again by itself. The desk enforces: recipe switched on by the owner; 10 files and 25 entries a day; never split a chain; a wrong result pauses the recipe and rings; "Take back" for 30 days; "Pause all". The Dagu job enforces what needs the applications: the proof, nobody else working on the same thing, left-out folders, undo before the first change. First recipe: close finished entries; the ones that were closed by hand before must come out the same.

**4d and 4e, further recipes.** No change in Runbrace beyond rules. The proof, for example a comparison of the content, is made by the operator's own tools. A check that waits for more than three days is listed on the page.

**4f, deletions.** A question with its exact list and size, a second question, and a PIN once a month per device; five wrong tries lock it for an hour. The PIN is stored only as a salted, slow hash; which function, within the dependency policy, is an owner decision of that plan. The order carries the list's digest, and the job deletes nothing if the list on disk differs.

**4g.** Helpers of the operator that a recipe replaces are removed, after a look at what depends on them.

## Where each line of the design lands

| Design | Milestone |
| --- | --- |
| One result per entry; unknown is never quiet; backups, disks, services and security only to the owner | 4a, Task 2 |
| Page, buttons, "Noted, not done yet", history | 4a, Tasks 5 and 7 |
| Phone: one summary, silence only while the page works, a check that rings | 4a, Tasks 8 to 10, and going live |
| Adviser: what it gets, the form, 24 hours, 14 days, 20 in a row | 4b |
| Recipes: proof, undo, one at a time, limits, first week report-only, pause, "Take back" | 4c to 4e |
| Deletions: list, second question, PIN; monthly question about set-aside files | 4f |
| Adviser has no login to anything | nothing in Runbrace gives it one; the operator keeps it so |
| Old helpers out | 4g |

## Decided and recommended

1. **Decision 0022:** accepted on 2026-12-31.
2. **No interim version as host scripts.** Recommended: it would bring the page sooner, but it would be thrown away once this is live, and it is what Runbrace is meant to replace.
3. **Milestone 3 goes live before 4a.** Recommended: the first thing that runs on a host should be the smallest one. Its plan was written on 2026-12-31; the owner approved its offline part the same day.
