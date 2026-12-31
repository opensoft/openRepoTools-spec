# Contract: exit codes (feature 007)

- **Owner of the `lanes-index` section:** lane 1 (`[L1]`), task T102. Each other lane adds its callers' arms in a section of its own below that section (plan.md's tree; [README.md](README.md)). A change to a `lanes-index` row goes through lane 1.
- **Keyed to commit Y, `a6497d00`.** `Y:<n>` is a line of Y's `design.md`, and `ops:<n>` a line of Y's `operations.md` (the contract writes `Y-ops:<n>`). `code/lanes-index:<n>` is the code leg at the pin Y cites.
- **The contract** is [register-cli.md](register-cli.md), lane 1's contract between groups A and B and the readers' forms, cited by section. This file was written against its draft 4.5, and checked against draft 4.6 (sha256 `028937e6…`), which keeps every line number and changes only lines of §3.6; a cite "draft 4.6, :n" is a line of draft 4.6. The copy in this branch is draft 4.32 (sha256 `50a1abb6…`; lane 1's draft 4.27, #165 6834642319, with lane 3's K9, #165 6870473237, K10, #165 6877889644, K11, O16's `w_s_ms` qualifier, lane 3's fold of Codex's re-review r6 of spec#17 at `870ed1fb`, its finding 2, K12, the same qualifier on O16's `c` = 2 clause, lane 1's words, #165 6881658031, and K13, the private-file rule as the code has it, lane 3's words, #165 6899567732 and 6900107119), which keeps every line of drafts 4.16, 4.15, 4.14, 4.13 and 4.12, with §10, from draft 4.15, and §11, from draft 4.17, after the last line; draft 4.12 keeps every section, and every line to :637, and from :638 on each line is one below draft 4.11's. Its §2.7 75 row (:337) gives an LR004's moved head as lane 3's ruling (#165 6771318480), with no [P]. Where a row here and the contract differ, the contract holds, and the row is a fault in this file.
- **By lane openRepoTools-1, 2026-11-09.** It answers PC-10 (research.md's Part 3; plan.md) and the test plan's open point 1, "The tests read the design's constant".

**The marks:**
- **[Y]:** Y fixes it, at the line cited.
- **[C]:** the contract fixes it, at the section cited.
- **[T]:** lane 1's task text fixes it (block v4.5, as tasks.md carries it).
- **[P]:** Y leaves it open, and this is lane 1's proposal.
- **[open]:** nobody has fixed it yet; the task named fixes it here.

---

## The `lanes-index` section (lane 1, T102)

### 1. The codes, and their named constants

Each code is a named constant in `lanes-index`, and the tests read the constant, never a literal (T102 [T]; test-plan open point 1). The names are lane 1's proposal [P].

| Code | Constant [P] | sysexits | What it means from `lanes-index` | Source |
|---|---|---|---|---|
| 0 | `EXIT_OK` | — | done: committed, already committed, read, found or absent, written, or `mode index` | `code/lanes-index:72–76`; contract §2.7 |
| 1 | `EXIT_FAILED` | — | #160's: a read or a write failed, with nothing half-written, on `sync`, `reconcile`, `status` and `export`. Under `register read --for guard` only, a refused configuration (O14). From any other register command, a crash, which is not a contract code | `code/lanes-index:72–76`; contract §2.7 [C] |
| 2 | `EXIT_REFUSED` | — | a refusal, with nothing written, or, after `rollback`'s step 1, nothing more | ops:402; contract §2.7; T326's review, point 4 |
| 3 | `EXIT_IN_DOUBT` | — | it cannot be confirmed whether it landed: a commit call in doubt, a lookup that settled nothing, an operator push that its read-back cannot confirm. `export` keeps #160's own 3, "the index cannot answer" | D8 (Y:463); Y:3157–3159; ops:116; `code/lanes-index:72–76` |
| 64 | `EXIT_USAGE` | `EX_USAGE` | usage, raised before any connection is opened | ops:402; contract §2.7 |
| 69 | `EXIT_UNAVAILABLE` | `EX_UNAVAILABLE` | the database cannot be reached, or refuses | D10 (Y:511–512); ops:402 |
| 75 | `EXIT_BUSY` | `EX_TEMPFAIL` | a lost turn, "register busy", with nothing written | D7 (Y:455–456); contract §2.7 |
| 78 | `EXIT_CONFIG` | `EX_CONFIG` | Q6(c)'s refusal of `mode=primary`, from `mode` and `register read` only | D3 (Y:368–382); Y:4873 |

**PC-10's two constants** [P], each 2 (section 4):
- `EXIT_IMPORT_REFUSED`, the refusal of `import --at`;
- `EXIT_CUTOVER_ABORTED`, the cutover's abort, once it has completed.

**How the constants are kept** [P]:
- They sit beside `SCHEMA_VERSION` and `RENDER_GIT_HALF` (Y:4872), as module-level names the tests import.
- The task that first exits with a code defines its constant. Every exit of a new subcommand uses its constant. #160's own exits may keep their literals.
- Two constants may share a value. A test asserts the constant, and stderr tells two refusals with one code apart.
- At the pin, `lanes-index` exits only 0, 1, 2, 3 and 64 (Y:4873). 69, 75 and 78 are new to it.

### 2. Rules for every subcommand

- **A refused configuration is 2** (`code/lanes-index:72–76`; Y:4872). The contract fixes three exceptions: 3 on `journal --write-id` (CO-3, §3.4); 1 under `register read --for guard` (O14, §2.7); and 0 from `set-mode index`, which writes the `mode=` line, or finds it already `index`, and notes on stderr that the file is still refused (§3.3; lane 3's ruling 1, #165 6769217709). `lanes-index mode` refuses one with 2 (Y:4830). [config.md](config.md) §4 lists the refusals.
- **Q6(c), while `RENDER_GIT_HALF` is False** [Y]:
  - `mode=primary` makes `mode`, and `register read` in every form, exit 78 (Y:2449–2451; Y:4872);
  - every other subcommand refuses it with 2, "as the configuration parser does" (Y:2451–2453), `serve` among them (FR-003);
  - under `register read`'s form 4, a 78 is a log that could not be read (contract §3.6, B4).
- **A schema that is not a scratch schema, while the constant is unset:** `cutover`, `rollback` and `set-mode primary` exit 2 (Y:4872) [Y].
- **Usage is 64,** raised before any connection is opened (contract §2.7; ops:402) [C].
- **A database that cannot be reached, or refuses, is 69** on every register subcommand (D10, Y:511–512) [Y], but for two ends:
  - `register commit`'s and `journal --write-id`'s in-doubt ends are 3 (contract §2.7, §3.3, §3.4);
  - `outage declare`'s probe, on Brett's word, is answered by the database's silence: the declaration is written (D9, Y:3535).
- **No other code.** A crash (1, or 128+n), or a code outside these rows, is not a contract code. Its caller reads it as the contract's "No other code" says (§2.7) [C].
- **Nothing secret on stderr:** no URL and no password (contract §2.6; Y:3797–3799) [Y].

### 3. The rows, by subcommand

#### 3.1 `mode`, and the register commands the contract fixes

These rows restate the contract's exits, one row per code. The contract's text governs each.

| Subcommand | Code | When | Source | Task |
|---|---|---|---|---|
| `mode` | 0 | prints one line, `index` or `primary` | Y:4830; contract §3.1 | T105 |
| `mode` | 2 | a refused configuration | Y:4830; contract §3.1 | T105 |
| `mode` | 78 | `mode=primary` while Q6(c)'s refusal is built in, with its fixed text | Y:4830; Y:4872; contract §3.1 | T105 |
| `mode` | 64 | usage | contract §2.7 | T105 |
| `register snapshot` | 0 | read; with `found=` where the write id is this write's own | contract §3.2 | T111 |
| `register snapshot` | 2 | check 1 (`LR007`, `DETAIL:  generation`) or check 2′ (`another-write`); a refused configuration; Q6(c) | contract §3.2 | T111 |
| `register snapshot` | 69 | check 3, the version window, or check 4, the switch not `primary` with the marker `present`; a database it cannot reach; any failed read, a 55P03 included; its timer `S` | contract §3.2; Y:3522 | T111 |
| `register snapshot` | 64 | usage: `--write-id <uuid>` without `--generation`; `--at` without `--tree`, or without `--generation`; a `--tree <dir>` that exists and is not an empty directory, or is a symbolic link; a `--checkout` that is not a directory | contract §3.2; lane 1's review of T111, #165 6775233959 (NITs 2 and 4); lane 3's post on round B13, #165 6779518728, and its batch 7, #165 6780364102 (item (2)) | T111 |
| `register snapshot --files` or `--all`, with `--out <dir>` | 0 | the images written, with `image=` rows | contract §3.6 | T111 |
| `register snapshot --files` or `--all`, with `--out <dir>` | 2 | a refused configuration, Q6(c)'s included, at load | contract §3.6 (C13) | T111 |
| `register snapshot --files` or `--all`, with `--out <dir>` | 69 | checks 3 and 4; a database it cannot reach; a failed read | contract §3.6 | T111 |
| `register snapshot --files` or `--all`, with `--out <dir>` | 64 | usage | contract §3.6 | T111 |
| `register commit` | 0 | `committed <seq>`; or `already <seq>` on LR006 | contract §3.3; Y:4832 | T112 |
| `register commit` | 2 | LR005, LR007, LR009 or LR010; a malformed attempt directory; a shipped `repos.tsv` that exists but cannot be read; a `msg` that holds a scissors line, or whose final trailer block already holds a `Register-Seq`, refused before it journals; a refused configuration; nothing sent, or nothing written | contract §3.3; lane 3's NIT, #165 6768006915 (item 4); lane 3's post on round B13, #165 6779518728, after its renderer ruling (`render-commit.md` §1) | T112 |
| `register commit` | 3 | every end of its `psql` but 0 and an exit 3 with a SQLSTATE: exit 1 or 2, a signal, the timer `C`, or an exit 0 whose answer it cannot read; LR004 makes one re-read and no resend, so no second call (lane 3, #165 6755615338) | contract §2.7, §3.3 (CO-6) | T112 |
| `register commit` | 69 | LR002, LR003, LR004 after its one re-read, or any other SQLSTATE, each under `psql`'s exit 3; a `psql` that cannot be started or is too old. An unreachable database is 3 here, never 69. After LR004, one re-read and no resend: a moved head is 75; a base that differs is 69, naming the image cache; equal bases are 69, naming the entry and LR004's own message; and a re-read that fails is 69 (lane 3, #165 6755386771, reading 2) | contract §2.7, §3.3 (CO-5, CO-6); lane 3's ruling, #165 6755615338 | T112 |
| `register commit` | 75 | LR001, 40001, 40P01, 55P03 or LR008, or an LR004 whose one re-read finds the head moved: a lost turn, nothing written | contract §2.7, §3.3; D7; FR-014; DEC-07; lane 3's rulings, #165 6755386771 (reading 1) and #165 6771318480 | T112 |
| `register commit` | 64 | usage; group B reads it as an internal error | contract §2.7 (CO-5) | T112 |
| `journal --write-id` (the in-doubt lookup) | 0 | `found <seq>` with its `workstation=` and `utc=` lines and its rows, or `absent` with the lock held | contract §3.4; lane 3's ruling, #165 6770688147 (T418 item 1) | T114 |
| `journal --write-id` | 2 | LR007 only, and Q6(c)'s refusal | contract §3.4 (CO-3) | T114 |
| `journal --write-id` | 3 | LR011; no try in the window gave an answer; any other SQLSTATE but 55P03 and 57014, which are tried again in the window; a refused configuration other than Q6(c)'s, the TLS refusal included; no `psql`, or one older than 15, with nothing sent; a crash or a code outside the contract's, with the record kept | contract §2.7, §3.4 (CO-2, CO-3); Y:3524; lane 3's ruling, #165 6755922262 (reading 3, and 57014 for lane 4); lane 3's NIT, #165 6768006915 (item 5) | T114 |
| `journal --write-id` | 64 | usage | contract §2.7 | T114 |
| `register classify` | 0 | one line out for each line in | contract §3.5 | T122 |
| `register classify` | 2 | a refused configuration, Q6(c)'s included | contract §3.5 | T122 |
| `register classify` | 64 | usage | contract §3.5 | T122 |
| `register read`, forms 1 to 3 | 0 | the text read, at `n` in forms 1 and 2 and at `n′` in form 3; or `mode index` | contract §3.6 | T113 |
| `register read`, forms 1 and 3 | 2 | a refused configuration, the TLS refusal included | contract §3.6 | T113 |
| `register read`, form 2 (`--for guard --prefetch`) | 2 | only "too late to verify" (Y:4344's row) | contract §2.7, §3.6 | T113; lane 5's T507 |
| `register read`, form 2 | 1 | a refused configuration, the TLS refusal included (O14) | contract §2.7, §3.6 | T113 |
| `register read`, forms 1 to 3 | 69 | `refuse db <cause>`, a failed direct read, or, in forms 1 and 3, its timer, form 2's timer being 2, too late to verify (:94); by either path, a switch not `primary` or a `REGISTER_SCHEMA_VERSION` outside the readers' window (draft 4.6, :653). Under `--for guard`, its first stderr line is the cause: through the service `lanes-index: refuse db <cause> <SQLSTATE>`, `<cause>` one of `unreachable`, `auth`, `switch-files` and `schema`, and the same line, with `-`, from a direct read that found the switch or the window failing (draft 4.6, :767). From form 2, with `.outage` where a declaration applies ([config.md](config.md) §6), and there too, where an unexpired declaration that is not a rollback's names this database, for a timer cut at the declared cap, `T0` + 3.65 s, which is 69 and not form 2's 2 (contract §3.6, draft 4.19, :776; lane 3's ruling, #165 6807694145) | contract §3.6 (draft 4.6, :653, :767; draft 4.17, :776); lane 1's review of T113, #165 6774791202 (MUST-2), which lane 3 takes, #165 6774846004 | T113; T507 |
| `register read`, forms 1 to 3 | 78 | Q6(c) | contract §2.7; Y:2449–2451 | T113 |
| `register read`, forms 1 to 3 | 64 | usage, an empty `--lane=` in form 2 included | contract §2.7, §3.6 | T113 |
| `register read`, form 4 (`--for guard --at <n>`) | 0 | the one log's files written | contract §3.6 (B4) | T113 |
| `register read`, form 4 | 69 | a log that could not be read: a missing `.head`, a generation that differs, an `--at <n>` above the head or below the generation's first seq, two logs that differ from the key only by case, a switch not `primary` or a `REGISTER_SCHEMA_VERSION` outside the readers' window (draft 4.6, :653), or a failed read | contract §2.7, §3.6 (B3, B4, C11; draft 4.6, :653) | T113; T507 |
| `register read`, form 4 | 2 | too late to verify: a log that could not be read, which the guard notes and does not refuse | contract §2.7, §3.6 (B4; O19) | T113; T507 |
| `register read`, form 4 | 1 | a refused configuration, the TLS refusal included: a log that could not be read | contract §2.7, §3.6 (B4; O14) | T113; T507 |
| `register read`, form 4 | 78 | Q6(c): a log that could not be read | contract §2.7, §3.6 (B4) | T113; T507 |
| `register read`, form 4 | 64 | usage, an empty `--lane=` included: a log that could not be read | contract §2.7, §3.6 (B4) | T113; T507 |
| `journal --since <m>` | 0 | the entries above `<m>` | contract §3.6 | T114 |
| `journal --since <m>` | 2 | a refused configuration, Q6(c)'s included | contract §3.6 | T114 |
| `journal --since <m>` | 69 | a failed read | contract §3.6 | T114 |
| `journal --since <m>` | 64 | usage | contract §3.6 | T114 |
| `journal --last` | 0 | read, with or without a `seq=` line | contract §3.6 (C7) | T114 |
| `journal --last` | 2 | a refused configuration, Q6(c)'s included | contract §3.6 | T114 |
| `journal --last` | 69 | a failed read; with `--at <n>`, an `n` above the head or a generation that differs; a replay mismatch | contract §3.6 (C8); lane 3's ruling, #165 6755922262 (reading 5) | T114 |
| `journal --last` | 64 | usage; `--at` without `--generation`; `--generation` without `--at`, an empty `--grep`, and an empty `--path` or one holding a control character | contract §3.6 (C8); lane 3's ruling, #165 6755922262 (reading 5) | T114 |
| `render --images --at <k> --out <dir>` | 0 | the images at `k` written, with `file=` rows | contract §3.6 | lane 3's T301 |
| `render --images` | 2 | a refused configuration, Q6(c)'s included | contract §3.6 | T301 |
| `render --images` | 69 | a failed read; an image that could not be written under `<dir>`, which is left as it was; and [P] a `k` it cannot render, above the head or before the latest import's baseline, which tasks.md's T301 leaves to this file. It is 69 as form 4 and `journal --last --at` end 69 for an `--at` outside the generation's seqs. [P] An image whose path holds U+0000–U+001F, U+007F, U+0085, U+2028 or U+2029 cannot be a `file=` row, and ends 69. | contract §3.6; line R's merge11, `15d1662b` (lane 1's `f1a2a2d`), for lane 5's NIT 3, #165 6779760684; lane 3's post, #165 6783185080 | T301 |
| `render --images` | 64 | usage | contract §3.6 | T301 |
| `render --checkout`, before T321 | 64 | a form this build does not have | contract §3.6; lane 3's ruling, #165 6754819099 (choice 4) | group C (lane 3) |
| `render --checkout <c>`, in group B's phase-2 tests | 69 | "git half not installed": the answer of group B's test stub, T207's `contract_stub`, which stands in for the form in group B's phase-2 tests; not an answer of the real `lanes-index` | contract §3.6, §3.7; lane 3's ruling, #165 6755449007, item 1 | lane 2's T207 |
| `render --checkout <c>`, from T321 on | 2 | Q6(c)'s refusal, at load, before any answer | contract §3.6 (C13); Y:4872 | group C (lane 3) |

#### 3.2 The operator commands: `import`, `cutover`, `rollback` and `outage`

Each runs with `LANES_LANE=<operator lane>`, through that lane's checkout (D24, Y:653; ops:115).

| Subcommand | Code | When | Source | Task |
|---|---|---|---|---|
| `import --at <C>`, and with `--after-loss` | 0 | the proof passed, and the proved entry was committed (ERR-55), in one short transaction; a rerun proves and swaps again; with `--dry-run`, the proof passed and nothing was swapped in | Y:3169–3175; contract §11 | T115 |
| `import --at <C>` | 2 | `EXIT_IMPORT_REFUSED`, PC-10's code, with nothing swapped in: a render that is not byte-identical to `C`'s render set by R3's three-part proof, stderr naming the first differing path; a key not well formed (LR010); a source that is not origin; the switch not at `files` (section 4); and T115's own refusals, which contract §11 lists: no usable `LANES_LANE`, workstation name, checkout of the operator lane's own (a `LANES_REPO` that names W among them, and, from T115's follow-up 1, a W that cannot be read while `LANES_REPO` is set) or git author; a failed or timed-out fetch, never 69; a file of `C`'s render set that the register cannot hold; `--after-loss` over a chained journal, or at an `M` with no `Register-Seq`; and a plain import over an after-loss root | Y:3169–3173, Y:3178–3179 [Y, the refusal]; T102, T115 [T, the code]; contract §11; lane 3's batch 9, #165 6781033556 (item (2)) | T115 |
| `import --at <C>` | 2 | a refused configuration; Q6(c) | section 2 | T115 |
| `import --at <C>` | 69 | the database cannot be reached or refuses, or the 330 s timer expires: nothing is swapped in, but where the swap's own call gave no answer, whether it committed is not known, and a rerun reads the register again and replaces it | D9 (Y:3530); T115; contract §11 | T115 |
| `import --at <C>` | 64 | usage | section 2 | T115 |
| `cutover`, in every form | 0 | the entry committed, its marker commit pushed as a fast-forward and confirmed by read-back, and the marker recorded `present`. Until T327, T116's 0 is the transaction alone: nothing pushed, the marker `adding` [T] | Y:3185–3196; lane 3's ruling, #165 6770600106 (T116's point 1) | T116; lane 3's T327 |
| `cutover` | 2 | `EXIT_CUTOVER_ABORTED`, PC-10's code: the abort, once it has completed (section 4) | Y:3197–3203; D24 (Y:653); T102, T116 [T, the code] | T116; T327 |
| `cutover` | 2 | its label refusals (N4, S-2): a file with no `register_label=`, before it connects; at `files`, a `register_label=` that is not the switch's label, before it sends anything; at `primary`, an entry whose label does not differ from the switch's, which the transaction refuses with LR004 | ops:379 | T116 |
| `cutover` | 2 | a schema that is not a scratch schema, while the constant is unset | Y:4872; T116 | T116 |
| `cutover` | 2 | a refused configuration; Q6(c) | section 2 | T116 |
| `cutover` | 2 | a `HOLD` take in `main_slots` more than 30 minutes old, or with no readable time (a NULL `utc_ts` counts), is open, for only a run that will make step 1: never a rerun that finds its own entry, the no-op, or the after-loss forms: before its step 1 it sets nothing, and lists each such line with its lane, repository and time, or with "time unreadable" in place of the time | Brett's "Holders release + check (Recommended)", 2026-11-10T22:58:57Z, as lane 3 relays it, #165 6782534165; lane 3, #165 6813195977 | T116 |
| `cutover` | 2 | while `RENDER_GIT_HALF` is False, an origin URL git would reach that is not an absolute path or a `file://` URL, or one it cannot read (act 3 step 8; Q6(c)); it lifts with T328 | ops:229; Y:4872; lane 3's ruling on T327's review, MUST-2 | lane 3's T327 |
| `cutover` | 3 | a push that its read-back cannot confirm: the marker's, or, in the abort, the proof that the marker is absent from origin. The rerun reads origin back before it acts | Y:3157–3159, Y:3195–3196; ops:116 | T327 |
| `cutover` | 69 | its transaction's timer expired, with the switch unknown: the rerun reads the switch and the journal first, and goes on from its own entry where it finds one | D9 (Y:3532) | T116 |
| `cutover` | 69 | `switch_to_files`'s timer expired, so the abort has not completed: the rerun reads the switch. At `files`, or back at the restored generation with the head at `b`, the abort is done; otherwise it runs again | D9 (Y:3533) | T116 |
| `cutover` | 69 | `record_marker`'s timer expired: the push stands, the marker stays `adding`, and the rerun reads origin back and records it again | D9 (Y:3534) | T327 |
| `cutover` | 69 | the database cannot be reached or refuses | D10 (Y:511–512) | T116 |
| `cutover` | 64 | usage | section 2 | T116 |
| `rollback` | 0 | done, through step 4; or `--hold-marker`, stopped after step 2; or a rerun whose read-back before step 2 finds the removal on origin, which records the marker `absent` and pushes nothing, `--hold-marker`'s included, which says it has no marker left to hold and that the ruleset comes off now; or a run that loses the race to `record_marker` (LR002) and, reading the switch again, finds the marker `absent` at its entry: another run recorded it; or a run whose read finds the marker already `absent`, at a rerun's read-back or at step 4's start | ops:337–340; Y:3250; T326's review, MUST-1 and NIT-1, and its delta reviews | lane 3's T304, T326 |
| `rollback` | 2 | step 0: `diverged at` recorded, or found by its fresh fetch, or LR012 inside step 1's transaction; or a fetch or walk at step 0 that failed, or a render lock it cannot use (`OSError`), with nothing written | Y:3227–3236; ops:330–331; T326's review, point 4 | T304; T326 |
| `rollback` | 2 | a schema that is not a scratch schema, while the constant is unset | Y:4872; T304 | T304 |
| `rollback` | 2 | a refused configuration; Q6(c) | section 2 | T304 |
| `rollback` | 2 | after step 1, with seq `k+1` standing and the marker `removing`: step 2's render that ends without proof (a failed fetch, walk, build or push, six rejections, a stray at `files`, the render lock held past the wait or one it cannot use, `OSError`), a first run's failed fetch among them, since only a rerun reads origin back before step 2; step 4's push that pushed nothing, but where origin's tip or its read-back cannot be read (the 3 row); or a rerun's git preflight, made after it declares again, that refuses, the declaration its one write. The rerun reads origin back first, then goes on from step 2 | ops:336–340; Y:3264–3266; T326's review, point 4 and SHOULD-1, and its delta reviews | T326 |
| `rollback` | 3 | step 4's push, which its read-back cannot confirm; step 4's tip that it cannot read before it pushes: whether the tip moved since step 2's proof is not known; nothing pushed; and a rerun's read-back before step 2 that cannot tell whether the removal is on origin. Each rerun reads origin back before it acts | ops:340; Y:3157–3159; T326's review, MUST-1 and NIT-2, and its delta review | T326 |
| `rollback` | 69 | the database unreachable at step 1, with neither the switch nor the marker changed; a call's timer | ops:335; D9 (Y:3529) | T304 |
| `rollback` | 69 | after step 1: step 2's or step 4's read of the register that fails; `record_marker` that does not answer `absent`, the removal standing, but for an LR002 whose read of the switch again finds the marker `absent` at its entry (the 0 row); a failed re-read keeps 69 | D9 (Y:3529); T326's review, point 4 and NIT-1, and its delta review | T326 |
| `rollback` | 75 | D7's 30 s deadline across step 1's retries, with nothing written and the switch still `primary` | ops:331; D9 (Y:3529) | T304 |
| `rollback` | 75 | step 0: the operator lane's render lock held by another render to D7's deadline, with nothing written | ops:331; D9 (Y:3529); T326's review, point 4 | T326 |
| `rollback` | 64 | usage | section 2 | T304 |
| `outage declare` | 0 | the declaration written ([config.md](config.md) §6) | ops:496–500 | T121 |
| `outage declare` | 2 | each of ops §2.5's refusals, in its order: the database answers from this host (but for the `--rollback` form while the switch reads `files`); no `--until`, on Brett's word; `--rollback` without `--mirror-seq <k>`; with it, a switch at `files` whose entry at `set_seq` is not a `rollback`, or `<k>` not `set_seq - 1`; with it, a probe that cannot read the switch; Brett's word while the probe reads `files` after a rollback, which prints the line to run instead | ops:502–507 | T121 |
| `outage declare` | 2 | no `mirror-seq`: a host that cannot fetch, with no `--mirror-seq <m>` | ops:497 | T121 |
| `outage declare` | 2 | a `--why` that holds a line break | DEC-21; T121 | T121 |
| `outage declare` | 2 | [P] a configuration directory it cannot write, such as a bench's read-only mount: declare it from the host, as `set-mode` refuses (ops:470). Nothing is left half-written, since the file goes in by temp file and rename | ops:470; ops:500 | T121 |
| `outage declare` | 2 | a refused configuration; Q6(c) | section 2 | T121 |
| `outage declare` | 64 | usage | section 2 | T121 |
| `outage clear` | 0 | the file removed; and [P] where none is recorded, saying so, so a clear on every host can be repeated | ops:541 | T121 |
| `outage clear` | 2 | [P] a configuration directory it cannot write, as `outage declare`'s; a refused configuration; Q6(c) | ops:470; section 2 | T121 |
| `outage clear` | 64 | usage | section 2 | T121 |

`outage declare` never exits 69 for a database that does not answer: on Brett's word that silence is the declaration's premise, and its probe's every end before the read completes counts the same (D9, Y:3535). In the `--rollback` form, the same silence is 2 (ops:506).

#### 3.3 The operator tools: `bootstrap`, `login`, `ready` and `set-mode` (ops §2.4)

ops §2.4's four rules hold for each (ops:402–405) [Y]:
- **Exits:** `lanes-index`'s own 0, 2 for a refusal and 64 for usage, plus 69 where the database cannot be reached or refuses (ops:402);
- **Secrets:** none read from the environment (ops:403);
- **Connections:** no connection string in any argument list; the admin connection only as `PGSERVICE=<service>` (ops:404);
- **Bounds:** D9's, set when each connection is made (ops:405).

| Subcommand | Code | When | Source | Task |
|---|---|---|---|---|
| `bootstrap` | 0 | each object `created` or `unchanged` | ops:422–425 | T109 |
| `bootstrap` | 2 | an argument carrying a connection string or a password; an admin that may not create roles or schemas, or does not own the database; a schema newer than this build's `REGISTER_SCHEMA_VERSION`; a role holding a privilege outside its scope; an existing `lanes_index` where `lanes_indexer` does not hold the privileges of its owner, or of a relation's in it, before any write, but not under `--roles-only` or with the switch at `primary`; `store=sqlite` | ops:429–433; research.md's ERR-63 | T109 |
| `bootstrap` | 2 | stdout not a terminal | ops:426, with ops:402's 2 for a refusal | T109 |
| `bootstrap` | 2 | an existing `lanes_indexer` that cannot log in (`rolcanlogin` false), named, before any write and under `--roles-only` too: the bootstrap never grants LOGIN, and changes no existing role's attributes | lane 3's ruling, #165 6894116246 | T109 |
| `bootstrap` | 69 | the admin connection fails; [P] a migration's lock wait refused, which D9 says to rerun (Y:3531), since ops:402 gives 69 where the database refuses | ops:428; ops:402 | T109 |
| `bootstrap` | 64 | usage. An unknown argument, positional or not, is quoted only where all of it matches `--?[A-Za-z][A-Za-z-]{0,30}`, as `bootstrap: unknown argument '<arg>'`, and is otherwise named `bootstrap: unknown argument that is not one of its flags`, so that an argument holding a digit, `=` or any symbol but `-`, or longer than 33 characters, is never shown (Form 2, as `ready` names one). An argument carrying a connection string or a password is refused with 2 before usage is read (the first 2 row) | ops:402; lane 3's ruling, #165 6894208108 | T109 |
| `login` (`add` and `rotate` for an engineer or `--dump-job`, `rotate` for `--indexer` (research.md's ERR-64), `revoke` for an engineer) | 0 | each step's result printed | ops:482–484 | T110 |
| `login` | 2 | an engineer name that is not `^[a-z][a-z0-9_]{0,40}$`; an argument carrying a connection string or a password; for `add` or `rotate`, stdout not a terminal, because those forms print a password, under the bootstrap's rule for a secret; `rotate` of a login that does not exist; `rotate --indexer` of a `lanes_indexer` that cannot log in; `add` or `rotate` of an existing login that was revoked (refused after the read-only probe and before any SQL write, so nothing is written) | ops:481, ops:487; T110; `lanes-index` at `208a955e`, :13982–13985 (a stdout that is not a terminal is refused for `add` and `rotate` only; research.md's ERR-59), :13993 (the read-only probe, :13827–13839), :14007–14014 (the refusals) and :14040 (the first SQL write) | T110 |
| `login` | 69 | the admin connection fails; `revoke`, where the login still holds a membership that another role granted, named with its grantor and the statement that ends it, after every step has run | ops:487; research.md's ERR-62 | T110 |
| `login` | 64 | usage; `add` or `rotate` with neither an engineer nor `--dump-job`, or with both, but for `rotate --indexer`, which takes neither; `--indexer` with `add` or `revoke`; `revoke` with `--dump-job`, or with no engineer; an unknown argument that starts with `-`, named as the `bootstrap` row says, as `login: unknown argument '<arg>'` or `login: unknown argument that is not one of its flags`. A word that does not start with `-` is the action or the engineer: a word too many, or a first word that is not `add`, `rotate` or `revoke`, is usage whose message shows no word but the action | ops:402; T110; lane 3's ruling, #165 6894208108, and #165 6933947760 for `revoke --dump-job`; `lanes-index` at `941caa67`, :13922–13924 | T110 |
| `ready` | 0 | every check passed | ops:458 | T119 |
| `ready` | 2 | any check failed, each failure named. A database it cannot reach fails check 4, so `ready` exits 2, never 69 (ops:458 over ops:402; section 5's note) | ops:458 | T119 |
| `ready` | 64 | usage | ops:458 | T119 |
| `set-mode primary` | 0 | the `mode=` line rewritten; where the file already says `primary`, nothing is written, every other check is still made, and it exits 0 with its line, ending `: the file says so already; nothing was written` | ops:465–466; lane 3's ruling, #165 6769217709 (reading 4); lane 3's ruling, #165 6778959652 (T120 fu1 Q1) | T120 |
| `set-mode primary` | 2 | the switch not `primary` with the marker `present`, or a fetched `origin/main` with no `lanes/STORE` naming this database, which needs `store=primary` and a `database=` equal to the configured `register_label=` and to the switch's `database_label`; `register_label=` absent, or not the switch's label; its own fetch of `origin` failed or timed out, a fetch bounded by `LANES_GIT_TIMEOUT` and made under `LANES_NO_FETCH` too, never 69; the configuration as it would be written, at `mode=primary`, refused by `load_config`; Q6(c)'s refusal still built in; where a write is needed, a file it cannot rewrite (a read-only mount, or a file or directory this account cannot write); `store=sqlite` | ops:468–471; lane 3's rulings, #165 6769217709 (readings 1 to 3); lane 3's rulings, #165 6778959652 (T120 fu1 Q3, Q4) | T120 |
| `set-mode primary` | 69 | the database is unreachable | ops:472 | T120 |
| `set-mode index` | 0 | rewritten, with a warning where the switch still reads `primary`, and a note on stderr, not a refusal, where `load_config` still refuses the file as written; where the file already says `index`, nothing is written, and it exits 0 with its line, ending `: the file says so already; nothing was written` | ops:473; lane 3's rulings, #165 6769217709 (readings 1 and 4); lane 3's ruling, #165 6778959652 (T120 fu1 Q1) | T120 |
| `set-mode`, either | 64 | usage; `set-mode index` refuses on nothing else but one ground, which is 2: a file it cannot rewrite, where a write is needed, or cannot read as a regular UTF-8 file, as on a read-only mount, a file that is not regular or not UTF-8, or a named `--config` that does not exist; it never refuses on the configuration's other keys | ops:473; lane 3's ruling, #165 6769217709 (reading 1); lane 3's ruling, #165 6778959652 (T120 fu1 Q3) | T120 |

#### 3.4 #160's subcommands, extended: `status`, `reconcile`, `sync` and `export`

The index half keeps #160's codes, 0, 1, 2 and 64, and `export` its 3 (`code/lanes-index:72–76`). The rows below are the register half's.

| Subcommand | Code | When | Source | Task |
|---|---|---|---|---|
| `status` | 0 | read: the switch, `n`, the generation, the mirror's last `Register-Seq` and the lag, `diverged at`, the pending records and a declaration left in place | Y:4853; T117 | T117 |
| `status` | 69 | the register cannot be read, or its timer expires; it still prints the lag from git where it can read it; 69 whatever #160's half gave, and where the register reads, `status` keeps #160's own 0 or 1 | D9 (Y:3528); lane 3's ruling, #165 6770600106 (T117's point 1) | T117 |
| `status` | 2 | a refused configuration; Q6(c) | section 2 | T117 |
| `reconcile` | 0 | the read-only check done; with `--dry-run` that alone, and a mirror that differs from SQL is reported on stdout with exit 0, as `status` reports a lag. [P] Without `--dry-run`, after every check that was made, T325 runs T322's pass in the lane's own register checkout, which fetches origin itself, and the exit is the render's: 0 where it rendered, nothing was missing, an operator entry is next, the switch is at `files`, or another render holds the lock | Y:4854; `code/lanes-index:2563`; T322 | T117; lane 3's T325 |
| `reconcile` | 1 | [P] without `--dry-run`, a stop the re-render records with the mirror state: `diverged at`, a failed fetch, walk, build or push, or six rejected pushes; or a render lock or rerun mark that cannot be used, as `render --checkout`'s 1 (AT-6's stop; lane 3, #165 6809045090, L2-6) | T322; TP:1284; T325's review, NIT-3 | lane 3's T325 |
| `reconcile` | 69 | the register cannot be read, or its timer expires; and, without `--dry-run`, its rows do not replay (Y:3527: the render ends, and the lag stays), as `render --checkout`'s 69 | D10 (Y:511–512); D9 (Y:3527); T325's review, NIT-3 | T117; lane 3's T325 |
| `reconcile` | 2 | a refused configuration; Q6(c) | section 2 | T117 |
| `reconcile` | 2 | without `--dry-run`, after the check has printed its result and before any git act of the re-render: `LANES_LANE` unset or not a lane's name; no register checkout of the lane's own (`LANES_REPO`, else `lanes-edit.sh lane-checkout <lane>`); or a `LANES_REPO` that is W, or set where W cannot be read. Nothing is re-rendered; `--dry-run` needs no lane | Amendment 23 S2 item 3 and S5; design:688-691 | lane 3's T325 |
| `sync` of the register's source (none, `register`, or this workstation's `register:<owner/repo>`), on primary | 0 | nothing done, and it says so | Y:4854; lane 3's ruling, #165 6770600106 (T117's point 2) | T117 |
| `export` | 0, 1, 2, 3, 64 | #160's, unchanged | `code/lanes-index:72–76` | — |

#### 3.5 Other lanes' `lanes-index` subcommands

Y fixes these codes, and the owner's task fixes the rest. The owner adds or corrects its rows here, through lane 1.

| Subcommand | Code | When | Source | Owner |
|---|---|---|---|---|
| `render --revert <sha>`, `import --single <sha>` | 0 | the entry stands: `committed <seq>`; or `already <seq>`, where LR006 or the snapshot's `found=` finds this write's own entry, as a rerun under D8's id does; or, after a commit call in doubt, F3's lookup finds it. The render that follows, in the operator lane's checkout, is the renderer's row (Y:3537): [P] where it ends other than 0 the way out still exits 0, with a note that names `status` and `reconcile`. And `-h` or `--help`, which prints the form. Any other command line is §2's 64, raised before anything is read | Y:2947–2949; Y:3537; tasks:1535 at `6e534355`; as built, `35894fe:lanes-index:15802–15809, 16005–16015` | lane 3's T324 |
| `render --revert <sha>`, `import --single <sha>` | 2 | a refusal, with nothing written, that §2 does not already give, before the commit call: the operator's inputs as `import --at`'s row (:128) lists them (no usable `LANES_LANE`, workstation name or checkout of the operator lane's own, or git author), read before the way out clears `GIT_*` (D12), and a workstation name with white space; `LANES_WRITE_ID` and `LANES_WRITE_GENERATION` that are not two UUIDs; a shipped `repos.tsv` that exists and cannot be read; a `<sha>` that the way out's own fetch of origin `main` does not prove on origin, a failed or timed-out fetch being 2, never 69, as :128's; a `<sha>` already resolved, but for a rerun under D8's id, which finds its own entry; a `<sha>` that is not the divergence, which is the one `status` prints as `diverged at`, or `R`, the commit that carries origin's last `Register-Seq` `m`, where `m` is above the head (R2's N6), or the oldest commit after `R` that changes the render set; and a `<sha>` with no first parent. The check on `<sha>` is made again inside each attempt, so a `<sha>` that another entry has resolved since is 2 too | Y:2935–2938; Y:2951–2958; tasks:1535 at `6e534355`; as built, `35894fe:lanes-index:15829–15838, 15855–15919, 15967–15975, 15984, 16243–16246` | lane 3's T324 |
| `render --revert <sha>`, `import --single <sha>` | 2 | the register's refusals, each with nothing written: a commit call's LR005, LR007, LR009 or LR010, and the snapshot's check 1 (`LR007`, `DETAIL:  generation`) or check 2′ (`another-write`), as `register commit`'s 2 row (:80) and `register snapshot`'s (:72) give them. `import --single` adds a line naming `render --revert <sha>` beside LR005 and LR010, a stray that revives a pair of live claims among them (`one-live-claim`, with `held-by=`) | tasks:1534 at `6e534355`; as built, `35894fe:lanes-index:16256–16271` | lane 3's T324 |
| `import --single <sha>` | 2 | the stray's line edits cannot be loaded as one write, each refusal naming `render --revert <sha>` as the way out (PC-4), with nothing sent: a render-set file of the stray or of its first parent that is not UTF-8, holds a CR or a NUL, or sits under a path with a control character (lane 1's loader, T115); and edits that no longer apply to SQL's images at the head (L2-8): a path the stray adds that SQL holds; a path it edits that SQL does not hold; a path it removes that SQL does not hold as the parent did; a replace or delete whose line in SQL's file is not the parent's text; a change of a final newline where SQL's file does not end as the parent did; and a mix of replaces or deletes with appends where SQL's file has more lines than the parent's. Appends that are a file's only edits apply at SQL's current end, as step 6 takes an append with no line number (lane 3's ruling, #165 6812459759) | Y:2940–2942; tasks:1534 and tasks:2486 at `6e534355`; design:1837–1839 at `6e534355`; as built, `35894fe:lanes-index:16084–16120, 16149–16196` | lane 3's T324 |
| `render --revert <sha>` | 2 | the render sets of the stray and of its first parent cannot be read, or a path the revert would restore is not UTF-8 in SQL's image at the head: nothing sent. The revert carries no edits, so it has no refusal of a stray's edits | Y:2943–2945; as built, `35894fe:lanes-index:16024–16043` | lane 3's T324 |
| `render --revert <sha>`, `import --single <sha>` | 3 | their commit call in doubt, with D8's rerun, as a writer's commit; and, once any commit call of the entry was in doubt, an end but 0 waits for F3's lookup (D8), whose ends are a writer's (Y:5240–5245): found, 0; LR007, 2; absent with the head row's lock held, the code the last attempt earned, or [P] 75 where that attempt was itself the one in doubt; and, where it settles nothing, 3. That 3 prints the rerun, `LANES_WRITE_ID=<id> LANES_WRITE_GENERATION=<generation>` before the same command, which writes the entry once or finds it | D9 (Y:3536); Y:5240–5245; T324; as built, `35894fe:lanes-index:16283–16303, 16306–16327` | lane 3's T324 |
| `render --revert <sha>`, `import --single <sha>` | 69 | their other calls: a failed read; the switch not `primary`, which a way out needs (Y:2935–2938), as a writer's snapshot ends on it (§3.1); a head, or a schema outside this client's window, that its first read cannot take; a commit call's LR002, LR003, LR004 after its one re-read, or any other SQLSTATE, and a `psql` that cannot be started, as `register commit`'s 69 row (:82) gives them; and an attempt that cannot be made (a file it cannot write, or an answer it cannot read), with nothing sent. Where an earlier commit call of the same entry was in doubt, F3's lookup decides first, and its ends are the 3 row's | D9 (Y:3537); as built, `35894fe:lanes-index:15818–15821, 15867–15874, 16256–16263, 16280–16282` | lane 3's T324 |
| `render --revert <sha>`, `import --single <sha>` | 75 | D7's 30 s deadline across the attempts' lost turns, with nothing written: a commit call's LR001, 40001, 40P01, 55P03 or LR008, or an LR004 whose one re-read finds the head moved, each answered by a fresh snapshot under the same write id until the deadline, as `rollback`'s step 1 is (:153); and the absent end of the 3 row. The way out's own snapshot never ends 75: its 55P03 is 69 (:73) | Y:3525; design:1558–1559 at `6e534355`; as built, `35894fe:lanes-index:16211–16212, 16283–16291, 16326` | lane 3's T324 |
| `render --checkout`, `--until` | — | phase 3's ends are group C's; phase 2's answer is section 3.1's | contract §3.6, §3.7 | lane 3's T321 to T323 |
| `render --checkout <c>`, from T323 on | 0 | rendered, nothing missing, an operator entry next, or the switch at `files`; or another render holds the lock and renders again for this one | `cmd_render_checkout`'s docstring (`lanes-index:7578–7594` at lane 3's local `40a1f5e`); lane 3's ruling on its review's open point 6 | lane 3's T321 to T323 |
| `render --checkout <c>`, from T323 on | 1 | a stop that is recorded with the mirror state (`diverged at`, a failed fetch, walk, build or push, six rejected pushes), a render lock or rerun mark that cannot be used, or a `StoreUnusable` no pass caught | `cmd_render_checkout`'s docstring (`lanes-index:7578–7594` at lane 3's local `40a1f5e`); lane 3's ruling on its review's open point 6 | lane 3's T321 to T323 |
| `render --checkout <c>`, from T323 on | 2 | a refused configuration (Q6(c)'s refusal of `mode=primary` included, at load, before any answer: C13; a push `render_push` refuses), or a `<c>` that is no git checkout | `cmd_render_checkout`'s docstring (`lanes-index:7578–7594` at lane 3's local `40a1f5e`); lane 3's ruling on its review's open point 6 | lane 3's T321 to T323 |
| `render --checkout <c>`, from T323 on | 64 | usage | `cmd_render_checkout`'s docstring (`lanes-index:7578–7594` at lane 3's local `40a1f5e`); lane 3's ruling on its review's open point 6 | lane 3's T321 |
| `render --checkout <c>`, from T323 on | 69 | the register could not be read, or its rows do not replay (Y:3527: the render ends, and the lag stays) | `cmd_render_checkout`'s docstring (`lanes-index:7578–7594` at lane 3's local `40a1f5e`); lane 3's ruling on its review's open point 6 | lane 3's T322 |
| `serve` | 2 | unless the configuration says `primary`, Q6(c)'s refusal included | Y:3948–3953; FR-003 | lane 5's T512 |
| `serve` | 2 | a run directory that fails its check, which is never stamped: `serve` exits 2 naming the directory, and `lanes-index status` reports the failure itself (lane 3's OP-9, #165 6746215510, against Y:3928's `dir-check`); a socket path over 103 bytes, with its stamp, `path-too-long` | Y:3765; Y:3779–3780; Y:3926–3930; OP-9 | lane 5's T512 |
| `serve` | 2 | [P] the stamp `config-refused`: a refused configuration, or a URL parameter SVC-2 does not map, as every refused configuration is 2 | Y:3812–3815; Y:3928–3929 | lane 5's T512 |
| `serve` | 2 | [P] the stamp `no-psql`, lane 5's proposal (#165 6746631207), which lane 1 takes: as with `path-too-long`, the directory check and `config-refused`, it is an end before the socket listens. `serve` never answers without `psql`, `refuse` included; OP-10 is closed (lane 3, #165 6754633102; T511 draft 8; ERR-45) | Y:3926–3929 | lane 5's T512 |

### 4. PC-10: the import's refusal and the cutover's abort, each 2

The test plan's open point 1 left both unnamed, and plan.md's PC-10 gives them to this file. Lane 1 proposes 2 for each (T102, block v4.5:89–90) [T].

**`import --at`'s refusal: 2, `EXIT_IMPORT_REFUSED`.**
- **What it covers:** a failed proof, a bad key (LR010), a source that is not origin, or a switch not at `files` (T102). The proof is Y's: the render byte-identical to `C`'s render set, by `git diff --quiet` and R3's three-part proof (Y:3169–3172). Stderr names the first differing path (AT-7's oracle).
- **What it leaves:** nothing swapped in. The import "only then swaps the staged tables in, in one short transaction" (Y:3172–3173), so a refusal leaves the tables, and any earlier import's seq 0, as they were.
- **Not 69:** a database that cannot be reached or refuses is 69, as D9's import row says (Y:3530). So the runbook tells "the files and SQL differ" from "the database is away" by the code alone.

**The cutover's abort: 2, `EXIT_CUTOVER_ABORTED`, once the abort has completed.**
- **What it covers:** step 2's read-back finds the entry's commit absent from origin, and this run pushes it no more, on any of these grounds (T327's `operator_entry_push`): the tip's `lanes` tree has moved since `C` (in the restore form, the tip's render set is not the images at `b`); the tip does not descend from `C`; the render lock cannot be taken, or another render holds it past the wait; the commit cannot be built on the tip; the push is refused before it is made; a push was made and failed, and a read-back proves the marker absent from origin; six pushes were rejected, each read back without the commit; or, after a rejected push, whether the tip descends from `C` cannot be read. Then `switch_to_files`, in one transaction, sets the switch back to `files` with the marker `absent`, deletes the cutover's entry and sets the head back to the import's seq (Y:3197–3202). A restore's abort leaves no seq after `b` and changes nothing else (Y:3202–3203; D24).
- **When it is 2:** only once `switch_to_files` has committed. The operator then reruns the import at the new tip (Y:3202), which is the operator's act to redo, as D10 gives 2 to an act a lane must redo (Y:508–511).
- **When it is not 2:**
  - a push that its read-back cannot confirm is 3, in either branch, and the rerun reads origin back first (Y:3157–3159; S5);
  - a `switch_to_files` call whose timer expired is 69, and the rerun reads the switch (D9, Y:3533).
- **Telling it from `cutover`'s other 2s:** its label refusals and its scratch-schema refusal are 2 too (section 3.2). Stderr's first line names the abort and its ground, the moved tip among them [P].

**Why 2 for both:** each ends with nothing changed in the register: the import swaps nothing in, and the abort undoes the cutover's entry. That is the contract's 2, "a refusal, with nothing written" (§2.7).

### 5. D9's expiries, as codes

D9's table gives each path's expiry (Y:3516–3537) [Y]. For `lanes-index`'s own calls the code is:

| D9 row | Line | The code on expiry |
|---|---|---|
| the guard's direct read | Y:3518 | form 2: 2, too late to verify, but 69, with `.outage`, where an unexpired declaration that is not a rollback's names this database and the read is cut at the declared cap, `T0` + 3.65 s (contract §3.6, draft 4.19, :776; lane 3's ruling, #165 6807694145); form 4: a log that could not be read (contract §2.7) |
| the mode query, `lanes-index mode` | Y:3521 | the caller's 2 s timer kills it, and the verb runs files mode with a warning (F8, section 6) |
| a writer's snapshot, and `act-begin`'s | Y:3522 | 69, a failed read; the caller makes F3's lookup first where an earlier commit call of the write was in doubt |
| a writer's commit | Y:3523 | 3, in doubt |
| the in-doubt lookup | Y:3524 | a try with no answer, tried again in the window; then 3, the record kept |
| a reader | Y:3526 | 69, a failed read |
| the renderer's reads, and `reconcile` | Y:3527 | 69 (D10); "the render ends; the lag stays" |
| `status` | Y:3528 | 69, with the lag from git where it can read it |
| `rollback`, each call | Y:3529 | 69; at D7's deadline across its tries, 75 |
| `import` | Y:3530 | 69, nothing swapped in |
| a migration | Y:3531 | refused, and rerun; [P] 69, by ops:402 |
| `cutover`'s transaction | Y:3532 | 69, the switch unknown |
| `switch_to_files`, the cutover's abort | Y:3533 | 69 |
| `record_marker` | Y:3534 | 69 |
| `outage declare`'s probe | Y:3535 | on Brett's word, the declaration is written; in the `--rollback` form, 2 |
| `import --single` and `render --revert`, their commit call | Y:3536 | 3, in doubt |
| `import --single` and `render --revert`, their other calls | Y:3537 | 69, or in doubt where an earlier commit call of the same entry was |

The rows for a whole write (Y:3525), the service's connection (Y:3519) and the guard's answer 2 (Y:3520) are `lanes-edit.sh`'s and the service's, so their codes are lane 4's and lane 5's sections.

**One reading, against ops:402.** ops §2.4's first rule gives the operator tools "plus 69 where the database cannot be reached or refuses". `ready`'s own exits are 0, 2 and 64 (ops:458; T119), and a connection that fails is a failed check 4. This file takes `ready`'s own line: its check reports the database, and it never exits 69.

### 6. F8: the ends a caller of `lanes-index mode` reads

F8's table (Y:5707–5716) [Y] is the callers' map, and each caller's arm belongs in its lane's section (lane 4's T409; lane 5's T504). `lanes-index`'s side is:

| `lanes-index mode`'s end | What the caller does (Y) |
|---|---|
| 2: a named file that is missing; a key, line or file-permission check refused (not a regular file, or any group or other permission bit); a mode value other than `index` or `primary` | files mode, with a warning |
| 64, from a `lanes-index` too old to have `mode` | files mode, with a warning |
| 127, `lanes-index` or `python3` missing | files mode, with a warning |
| 1, or 128+n: a crash, a signal | files mode, with a warning |
| the caller's 2 s timer | files mode, with a warning |
| 0 with stdout that is not exactly one line, `index` or `primary` | files mode, with a warning |
| any other code, 69, 75 and 3 included | files mode, with a warning |
| 78 | the writer exits 69, writing nothing |

In files mode the marker check then refuses on a SQL estate (D3; Y:5718).

### 7. Other sections

Each lane adds its callers' arms below, in a section of its own, keyed to Y and to the rows above. D10's map is the frame for them: a refused direct write exits 2, 69 tells a lane to stop and tell Brett, and the guard maps 69, 75 and 3 to 2 (Y:508–514).

## The answer-2 section (lane 5, T502, T510 and T514)

- **Owner:** lane 5 (`[L5]`), tasks T502, T510 and T514 (T502's parts 8 to 63 since spec#74's split). Section 5 above leaves the codes of the guard's answer 2 (Y:3520) to this section (lane 3's ruling, #165 6879754335, point 24).
- **The source is [bind-record.md](bind-record.md) section 7,** `guard-bind`'s exits, which this section copies. Where the two differ, that table holds, and the row here is a fault in this file. Its cites of `lanes-edit.sh` at line R's `bc9ed80b` are given there and not here. T502's hygiene exit table takes the same table.
- **The hook's own exit is 2.** Answer 2 exits 2 with "BINDING", and each of the bind's cases at the offer site exits 2 (Y:3520; bind-record.md section 5). The guard maps 69, 75 and 3 to 2, as section 7 above gives (Y:508–514). Since T502's part 25, an answer `2` or `1` that finds its offer has become an allowance does not consume the prompt: the guard judges the prompt afresh, as for a stale offer, and the hook's exit is that judgement's, 0 where the allowance still fits (bind-record.md section 5).
- **The outer and the body are not hooks.** They run detached after the hook has exited, so no runner reads their codes. The outer reads the body's code as the bind record's `rc`, and a person reads that in the guard's next answer (bind-record.md sections 3 and 5).

| Process | Exit | When, and the record after |
|---|---|---|
| `guard-bind <uuid>`, the outer | 2 | its usage, not one argument; an argument that is no safe name for `offers/<uuid>`; no record there, or one it cannot open; a record not in `mode=binding`; or one that already holds a `pid`, an outer before it. Nothing ran, and the record is as it was |
| | 2 | since T502's part 21, at its start: the record was gone at its start rewrite's test that it exists or at its open, or no longer said `mode=binding`. Nothing was written to it, and nothing ran: no record is made, and an offer that took the record's place is left as it is (bind-record.md sections 1 and 7) |
| | 1 | the record could not be rewritten at its start. Nothing ran, and the guard reads the `binding`, which holds no `pid`, as bind-record.md section 5 gives |
| | 1 | the outcome could not be written: its rewrite's 1, an I/O failure. This rewrite did not change the record; it is as another writer may have left it. The outcome is in its `.out` only, and its facts file is removed (bind-record.md section 1) |
| | 0 | the outcome is written: the bind's own code is the record's `rc`, a `TERM` its trap caught included, and its facts file is removed (bind-record.md section 1) |
| | 0 | at its read before the outcome, the record was no longer its own `binding`. It is left as it was, the outcome is in its `.out` only, and its facts file is removed (bind-record.md section 1). After T502's round 2, the same where its rewrite's own test fails, the rewrite's 2, and where the record's `host` or `container` is not its own (bind-record.md section 1). Since T502's part 17, the same where the record is gone when the rewrite opens it, the rewrite's 2 (bind-record.md section 1) |
| | 128 + N | a signal that ends it, `KILL` among them: its trap catches `TERM` alone, and the hook starts it under `nohup`, which ignores `HUP`. No outcome is written, and the guard's cases 2, 3 and 9 answer (bind-record.md section 5) |
| `guard-bind --body <uuid>`, the body | 2 | its usage, not two arguments; an argument that is no safe name for `offers/<uuid>`; or a record it cannot read, or not in `mode=binding`, with a `why=` saying so in its facts file where a valid facts path was supplied or derived, and none where it has no facts path. Its other `why=` lines, below, are written on the same condition |
| | 3 or 2, in phase 2 | T510's lookup before `lane-start` (bind-record.md section 3): 3 where it settles nothing, a copy cannot make it, or the pending record found cannot be rerun or settled; 2 on LR007 `another-write` or `generation`; or the found rerun's own code. Each comes with its `why=` |
| | `lane-start`'s code | `lane-start --no-launch --bind` ended non-0, and its last line is the `why=` |
| | 0 | `lane-start` ended 0. An act after it that fails, the lane left's `set-row-state` and the bound check among them, is a `note=`, never an exit (lane 3's ruling, #165 6841918192, point 4(b)) |
