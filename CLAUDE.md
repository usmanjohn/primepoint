# Django Project: [Prime Point]

## Project Structure
- Custom apps (`prime`, `people`, `analytics`, `masters`, `practice`, `panda`, `homework`, `discussion`, `tutorial`) are located in the root directory.
- `templates/`: Global templates folder.
- `static/css/style.css`: Primary location for custom styles.

## Coding Standards
- Use Function-Based Views (FBVs).
- Templates must use Bootstrap CSS classes [if applicable].
- Avoid Javascript where applicable
- Make the pages mobile friendly
- Make the project support PWA
- Always in two languages: English (main) and uzbek.
## Common Commands
- Run Server: `python manage.py runserver`
- Migrations: `python manage.py makemigrations && python manage.py migrate`

## Deployment
- Deployed on railways through github repo. Railway's own deploy step (`start.sh`,
  via the Procfile) only runs `migrate` + a couple of `attach_exam_audio` calls — it does
  **NOT** run any bulk-content import command. Pushing to GitHub alone never gets new
  tutorials/lessons/stories/drills into the live DB.
- **Whenever a bulk-content task finishes (tutorials, examprep lessons, Corner stories,
  examprep writing drills, mock exams, or anything else added via a `python manage.py
  import_*` / `load_*` management command) — ALWAYS write the matching commands into
  `temporary.txt` at the repo root, without being asked.** (User's instruction,
  2026-09-21 — it replaces the older habit of printing `railway run ...` lines in chat.)
  The rules for that file:
  - **plain `python manage.py ...` lines, NO `railway run` prefix** — the user adds the
    runner himself;
  - one line per file imported, **in the order the files must be applied** (e.g. story
    data before an audio-attach step, since the collection/lesson must exist first);
  - **append, never overwrite** — lines already in the file may not have been run yet,
    and make sure the file ends in a newline first or the first new line is glued
    onto the last old one;
  - use `--author=powerty` (the production admin — local dev uses `prime` instead, see
    each toc file's AUTHOR header).
  Example shape:
  ```
  python manage.py import_corner corner/management/commands/_stories_<x>.py --author=powerty
  python manage.py import_corner_audio corner/management/commands/audio/<slug> --collection="<title>"
  ```
  Swap in `import_tutorials` / `import_examprep` / `import_writing` / `load_mock` / etc.
  as appropriate for whichever app the task touched. Still mention in chat that the file
  has been updated, but the commands themselves live there.

## Creating Tutorials (bulk) — the generic, older workflow
⚠️ Every course that exists today has its **own** section below (Prime English, Korean,
Russian, Math, SAT). Use this generic workflow only for a **brand-new subject** that has no
section yet. In particular, "make the next 5 SAT tutorials" now means **Prime SAT Math** —
see that section; `STYLE_GUIDE.md` and `toc_sat_math.txt` are superseded for SAT.
When the user asks for a subject with no section of its own:
1. Read `tutorial/management/commands/STYLE_GUIDE.md` (how to write — the generic guide).
2. Read the subject's table of contents (its header gives PREFIX, CATEGORY, AUTHOR; the
   body is the ordered topic list).
3. Find where to continue: query the DB for the highest existing number, e.g.
   `Tutorial.objects.filter(title__startswith='SAT-')`.
4. Write the next batch into `tutorial/management/commands/_tutorials_<subject>_<range>.py`
   as a `TUTORIALS = [...]` list (titles like `SAT-7: ...`, math as HTML never LaTeX).
5. Import: `python manage.py import_tutorials <that file> --author=<AUTHOR from toc>`
   (add `--republish` to overwrite existing ones).
6. Give the `railway run python manage.py import_tutorials ...` command for production
   (see Deployment section) — automatically, every time.
Other subjects: add a new `toc_<subject>.txt` with its own PREFIX/CATEGORY; same workflow.

## Creating Prime English tutorials (bulk) — English grammar
**Prime English** is the 100-lesson English-grammar course in `tutorial`, held together by a
`TutorialPlaylist` called "Prime English" (so lessons get Prev/Next and a progress bar).
Titles are `PE-1: …` It has its **own** style guide and its own CSS component kit — do NOT
write these like the SAT tutorials. When the user asks (e.g. "make the next 5 Prime English
tutorials"):
1. Read `tutorial/management/commands/STYLE_GUIDE_PRIME_ENGLISH.md` (how to write + the full
   `pe-*` component reference; section 6 holds the user's own tips once they share them).
2. Read `tutorial/management/commands/toc_prime_english.txt` (header gives PREFIX, CATEGORY,
   AUTHOR, PLAYLIST; body is the ordered 100-lesson list with `[done]` markers).
3. Find where to continue: `Tutorial.objects.filter(title__startswith='PE-')`.
4. Write the next batch into `tutorial/management/commands/_tutorials_prime_english_<range>.py`
   as `PLAYLIST = {...}` + `TUTORIALS = [...]` (copy the `PLAYLIST` dict unchanged from the
   previous batch file; each lesson carries `"order": <lesson number>`).
5. Import: `python manage.py import_tutorials <that file> --author=prime` (add `--republish`
   to overwrite). The importer **creates the playlist itself** from the `PLAYLIST` dict, so
   production needs no manual admin step.
6. Mark the range `[done]` in the toc, then give the `railway run python manage.py
   import_tutorials ...` command for production — automatically, every time.
The lessons' visual kit (`pe-formula` pattern strips, `pe-ex` colour-coded examples,
`pe-timeline`, `pe-uz` callouts, `pe-reveal` tap-to-see answers…) lives in the
**PRIME ENGLISH** section at the bottom of `static/css/style.css`. It is pure CSS — never add
JavaScript to a lesson, and never invent a `pe-*` class without adding it to that section and
to the style guide first.

### Prime English readings (the third leg) — "Prime English Readings" in `corner`
> ✅ **COMPLETE 2026-10-02** — all 100 readings written, narrated (Jenny/Guy alternating) and
> linked to their lessons. No next batch; the workflow below is for maintenance.
Like Prime Korean, **every PE lesson gets a Corner reading with audio**: the tutorial teaches
the pattern, the practice drills it, the reading shows it living in a text. Collection
"Prime English Readings" (subject **English**, `order` 6) — story `order` = the lesson number,
so PE-24's reading is order 24. When the user asks (e.g. "make the next 5 Prime English
readings"), batches of 5 matching the tutorial files:
1. Read `corner/management/commands/STYLE_GUIDE_CORNER.md` **plus the overrides in
   `corner/management/commands/toc_prime_english_readings.txt`** (that header holds the whole
   policy: language split, the cumulative rule, the PE-1…PE-8 narrative-frame exception, the
   length curve, the written-register switch at PE-83, vocab/question counts).
2. Find where to continue:
   `Story.objects.filter(collection__title='Prime English Readings').order_by('-order').first()`
3. Write `corner/management/commands/_stories_prime_english_<range>.py` as `SUBJECT = {...}` +
   `COLLECTION = {...}` + `STORIES = [...]` (copy SUBJECT/COLLECTION unchanged from the
   previous batch — `import_corner` overwrites the shelf's fields).
   **Language policy is the mirror of Prime Korean**: story text, titles and questions in
   **English**; `summary`, `cn-word data-tr` glosses, `grammar` meanings and question
   `explanation`s in **Uzbek**. Bold the focus pattern with `<strong>` where it appears
   (house style of the English collections) and never put a `cn-word` inside a `<strong>`.
4. Import, generate audio, attach it, then link the readings to the lessons:
   ```
   python manage.py import_corner corner/management/commands/_stories_prime_english_<range>.py --author=prime
   python manage.py gen_corner_audio --collection="Prime English Readings"     # en-US-JennyNeural
   python manage.py import_corner_audio corner/management/commands/audio/prime-english-readings --collection="Prime English Readings"
   ```
   then add `"stories": ["<reading title>"],` to each lesson in
   `_tutorials_prime_english_<range>.py` (right before `"content"`) and re-run
   `import_tutorials <that file> --author=prime --republish` so the Reading card appears next
   to the Practice card. The story must exist first.
5. Mark the range `[done]` in the readings toc, then give the four
   `railway run python manage.py ...` commands **in that order** (import_corner →
   import_corner_audio → import_tutorials --republish) — automatically, every time.

## Creating Prime Korean tutorials (bulk) — koreys tili grammatikasi
**Prime Korean** is the 100-lesson Korean course in `tutorial`, held together by a
`TutorialPlaylist` called "Prime Korean". Titles are `PK-1: …`. It mirrors Prime English's
machinery but **inverts the language policy**: Prime English teaches *in* English, Prime
Korean teaches **in Uzbek** (the pupil can't read Hangul in lesson 1) — Korean is only the
material. **No English anywhere**, same as `examprep` TOPIK. When the user asks (e.g. "make
the next 5 Prime Korean tutorials"):
1. Read `tutorial/management/commands/STYLE_GUIDE_PRIME_KOREAN.md`.
2. Read `tutorial/management/commands/toc_prime_korean.txt` (header gives PREFIX, CATEGORY,
   AUTHOR, PLAYLIST; body is the ordered 100-lesson list with `[done]`/`[next]` markers).
3. Find where to continue: `Tutorial.objects.filter(title__startswith='PK-')`.
4. Write into `tutorial/management/commands/_tutorials_prime_korean_<range>.py` as
   `PLAYLIST = {...}` + `TUTORIALS = [...]` (copy `PLAYLIST` unchanged from the previous
   batch; each lesson carries `"order": <lesson number>`, category `korean`).
5. Import: `python manage.py import_tutorials <that file> --author=prime` (`--republish`
   to overwrite). The importer creates the playlist itself.
6. Mark the range `[done]` in the toc, then give the `railway run python manage.py
   import_tutorials ...` command — automatically, every time.
**Each Prime Korean lesson has THREE legs, written together in batches of 3 lessons:**
1. the **tutorial** (`tutorial`, PK-n) — teaches the pattern;
2. the **practice** (`practice`, 20 questions; shorter and reading-drill style for the
   Hangul lessons PK-1…PK-8) — drills it;
3. the **reading** (`corner`, collection "Prime Korean Readings", `order` = lesson number)
   — shows it living in a text, with `cn-word` tappable vocab, a `grammar` block naming
   the focus pattern, 2-3 comprehension questions and generated audio.
So a batch = 3 tutorials + 3 practices + 3 readings + 3 mp3s, all finished together.
Writing the three side by side keeps the test and the text drilling that lesson's own
examples. Guides: `practice/management/commands/STYLE_GUIDE_PK_PRACTICE.md` and
`corner/management/commands/toc_prime_korean_readings.txt` (readings start at PK-9 —
the Hangul lessons have no grammar to embed; readings are **cumulative**: earlier patterns
free, later ones forbidden).
`Tutorial.stories` (M2M to `corner.Story`) links a lesson to its reading, mirroring
`Tutorial.practices`; `import_tutorials` accepts a `"stories": [...]` key of titles/ids and
`tutorial_detail.html` renders a **Reading** card beside the Practice one. Import order per
batch: tutorials → practices → readings → audio → re-run `import_tutorials --republish`
so the `stories` links resolve (the story must exist first).
The visual kit **reuses the whole `pe-*` component set** and adds Korean-only pieces
(`pk-hangul` alphabet cards, `pk-block` syllable diagram, `pk-batchim` 받침 fork,
`pk-conj` conjugation ladder, `pk-level` speech-level ladder, `pk-say` pronunciation arrow)
in the **PRIME KOREAN** section at the bottom of `static/css/style.css`. Pure CSS — never add
JavaScript, and never invent a `pk-*` class without adding it to that section and the style
guide first.
Prime Korean is **not** exam prep: `examprep` TOPIK = question types and strategy, the
grammar/vocab banks = lookup tables, `corner` = reading. Prime Korean = the language itself,
from zero, in order.

## Prime Workbook — the fourth leg ("Ish daftari"), piloted on Prime Korean
Started **2026-10-01**. The other three legs are recognition (read · pick A–D · read); the
**workbook** (`workbook` app, `/workbook/<pk>/`) is **production**: typed, auto-marked tasks,
one piece of writing, a real-life mission, and a **downloadable A4 worksheet PDF** per lesson.
One `Workbook` per `Tutorial`; sections always **A Isinish** (spaced review of n-1/n-3/n-7) ·
**B Mashq** · **C Qoʻllash** · **D Ijod** (write + checklist + model answer, self-marked, the
teacher reads it) · **E Missiya**. No JavaScript: one `<form>` per section, ✓/✗ from the server.
When the user asks (e.g. "make the next 5 Prime Korean workbooks"):
1. Read `workbook/management/commands/STYLE_GUIDE_PK_WORKBOOK.md` and `toc_pk_workbook.txt`
   (pilot = PK-1, PK-9, PK-10; continue in order from the `[next]` marker, batches of 5).
2. Write `workbook/management/commands/_workbook_prime_korean_<range>.py` (`WORKBOOKS = [...]`).
3. **Answer gate**: a throwaway `verify_pk_workbook_<range>.py` in the scratchpad (copy the
   pilot's shape) that re-derives keys with `tutorial/management/commands/_hangul.py` (kept
   helper, self-test: `python3 tutorial/management/commands/_hangul.py`), prints tokens outside
   the cumulative corpus, and checks tags/English/`wb-*` classes. Prove it bites, then import:
   `python manage.py import_workbook <file> --author=prime --expect-items=<N>`.
4. `python manage.py gen_worksheet_pdfs --only PK-…` (dev-only, headless Chrome) and **commit
   `static/workbook/pdf/`** — `workbook.tests.CommittedDataTests` fails until the PDF matches
   the data hash, and the site never offers a stale PDF.
5. Mark `[done]`, append the `import_workbook … --author=powerty` line to `temporary.txt`.
Marking (`workbook/grading.py`): NFC (never NFKC), trailing punctuation ignored, and a
**spacing/punctuation-only difference is RIGHT with a 띄어쓰기 note** — so never list spaceless
variants; do list every grammatical variant (subject drop, taught synonyms). Pupils can appeal
a ✗; staff accept at `/workbook/appeals/`, which re-marks everyone who typed it.
`import_workbook --republish` updates **in place** so pupils' answers survive a fix.
Worksheets are **open to everyone** (user's decision 2026-10-01 — homework, watermarked),
unlike the staff-only lesson prints. Homework carries `workbooks` too; adding a tutorial to a
homework pulls in its workbook, and the master reads each pupil's writing at
`/workbook/<pk>/pupil/<user_id>/` and leaves a note shown on the pupil's workbook.
Kit: the **PRIME WORKBOOK** (`wb-*`, `wb-ws-*`) section at the bottom of `static/css/style.css`.
⚠️ Never name a template include flag `block` — inside `{% block %}` Django's context already
has one and it is always truthy (every answer box went full-width until renamed `as_block`).

## Study abroad — "Xorijda oʻqish" (`abroad` app, `/abroad/`)
Started **2026-10-01**. How to apply to universities abroad: 10 guides (letters, documents and
apostille, certificates, money, visa, choosing), scholarships (**GKS in depth**; MEXT, Türkiye
Bursları, Stipendium Hungaricum, CSC, Chevening, Fulbright, DAAD, Erasmus Mundus, El-Yurt Umidi as
cards; MEXT, Türkiye Bursları, Stipendium Hungaricum, Chevening, CSC, **El-Yurt Umidi, DAAD and
Fulbright** and **Erasmus Mundus** got full pages the same day — no cards remain; 10 annotated samples), annotated
sample letters with printable planners, university lists by country (Korea, Japan), a "which path
fits me?" finder (GET form) and a per-user document checklist. **Import order matters** — see
`toc_abroad.txt`: a scholarship lives in exactly one data file, and full pages are imported after
the cards file, or a card republish downgrades them. Bilingual **in the data** (`*_uz`
columns, like Logic Arena), Uzbek default; no JavaScript. Kit: STUDY ABROAD (`ab-*`) at the bottom
of `static/css/style.css`.
**⛔ Never a confident wrong date.** Every date/amount/eligibility rule comes from the official
source on the day it is written and carries `source_url` + `last_checked` (the importer refuses
one without them). Unannounced dates are `is_estimate` and never count down; facts older than a
year show "check the official site". Countdowns use **Tashkent's date** (`abroad.models.today`),
not the server's UTC one.
When the user says "update the abroad deadlines": run `python manage.py abroad_check` (lists
CLOSED / ESTIM / STALE with URLs), research each on the official page (PDF → `pymupdf`), edit the
data file, run the fact gate, `import_abroad <file> --author=prime --republish`, append the line
with `--author=powerty` to `temporary.txt`. Read `abroad/management/commands/STYLE_GUIDE_ABROAD.md`
and `toc_abroad.txt` first.
Worth remembering: Uzbekistan's apostille is **not** accepted by Germany, Austria or Greece
(their 2012 objections stand; Belgium withdrew in 2025), so DAAD applicants need consular
legalisation. In GKS, TOPIK 3 = IELTS 7.0 in the language score *plus* bonus points — the
TOPIK track page and the Prime Korean playlist link to the GKS page for that reason (Prime
Japanese links to MEXT). Uzbek school is **11 years**: MEXT accepts it as upper-secondary
equivalent, but direct placement needs 12 — never write that school + lyceum "makes 12".

## Creating Prime Russian tutorials (bulk) — rus tili grammatikasi
**Prime Russian** is the 100-lesson Russian course in `tutorial`, held together by a
`TutorialPlaylist` called "Prime Russian". Titles are `PR-1: …`, category `russian`. It is the
third course built on the same machinery as Prime English and Prime Korean, and — like
Prime Korean — it **teaches in Uzbek**; Russian is only the material. **No English anywhere.**
Its two differences from Prime Korean are worth remembering:
- the alphabet block is **5 lessons, not 8** (an Uzbek pupil already reads Cyrillic — PR-1
  sorts out what they know and warns them about the seven false friends В Н Р С У Х Ы);
- **Uzbek has cases too**, so every падеж is taught beside its Uzbek kelishik
  (*kitob**ni*** → *кни́г**у***). That mapping is the course's biggest teaching lever.
When the user asks (e.g. "make the next 3 Prime Russian tutorials"):
1. Read `tutorial/management/commands/STYLE_GUIDE_PRIME_RUSSIAN.md`.
2. Read `tutorial/management/commands/toc_prime_russian.txt` (header gives PREFIX, CATEGORY,
   AUTHOR, PLAYLIST; body is the ordered 100-lesson list with `[done]`/`[next]` markers).
3. Find where to continue: `Tutorial.objects.filter(title__startswith='PR-')`.
4. Write into `tutorial/management/commands/_tutorials_prime_russian_<range>.py` as
   `PLAYLIST = {...}` + `TUTORIALS = [...]` (copy `PLAYLIST` unchanged from the previous
   batch; each lesson carries `"order": <lesson number>`, category `russian`).
5. Import: `python manage.py import_tutorials <file> --author=prime` (`--republish` to
   overwrite). The importer creates the playlist itself.
6. Mark the range `[done]` in the toc, then give the `railway run python manage.py
   import_tutorials ...` command — automatically, every time.
**Each Prime Russian lesson from PR-6 has THREE legs, written together in batches of 3:**
1. the **tutorial** (`tutorial`, PR-n) — teaches the pattern;
2. the **practice** (`practice`, 20 questions; 12 for the alphabet lessons PR-1…PR-5) —
   drills it, subject `Russian`, guide `practice/management/commands/STYLE_GUIDE_PR_PRACTICE.md`;
3. the **reading** (`corner`, collection "Prime Russian Readings", `order` = lesson number)
   — shows it living in a text, with `cn-word` tappable vocab, a `grammar` block and 2-3
   comprehension questions. Guide: the overrides in
   `corner/management/commands/toc_prime_russian_readings.txt`.
So a batch = 3 tutorials + 3 practices + 3 readings. Import order per batch: tutorials →
practices → readings → re-run `import_tutorials --republish` so the `stories` links resolve
(the story must exist first).
**⛔ NO AUDIO on Prime Russian Readings** (user's decision 2026-08-09, after hearing the
first three): edge-tts' Russian voices "read very strange". Never run `gen_corner_audio` /
`import_corner_audio` for this collection and never offer it. Korean and English keep theirs.
A useful side effect: readings no longer need to be strictly-alternating one-speaker-per-`<p>`
dialogues, so mix narration and dialogue freely and use as many characters as the story wants.
**Two rules the user set for the readings (2026-08-08), written into that toc's header:**
**CLARITY** — name characters and keep using the name, chronological order only, one thing
per sentence, a time/place word whenever the scene moves; if the text cannot be summarised
in one Uzbek sentence, rewrite it. **VERSATILITY** — rotate the genre (letter, diary, folk
tale, news item, recipe, review, interview, popular science, biography…) and never run three
of the same shape in a row; retelling real material is encouraged, and facts must be true.
The visual kit **reuses the whole `pe-*` component set** and adds Russian-only pieces
(`pr-cyr` alphabet cards with the same/false-friend/new families, `pr-gender` three-way род
fork, `pr-case` падеж table, `pr-decl` ladder, `pr-aspect` НСВ/СВ pair, `pr-say`
pronunciation arrow, `pr-stress`/`pr-pair` for ударение) in the **PRIME RUSSIAN** section at
the bottom of `static/css/style.css`. Pure CSS — never add JavaScript, and never invent a
`pr-*` class without adding it to that section and the style guide first.
Prime Russian's practices are **not** the older `Часть NN: …` Russian drills (written in
Russian, attached to no lesson) — those stay as they are.

## Creating Prime Japanese tutorials (bulk) — yapon tili grammatikasi
> ✅ **THIS COURSE IS FINISHED (2026-09-19).** All 100 lessons, 100 practices (1,904
> questions) and 88 Corner readings with audio are written and imported. Do **not**
> start a "next batch" — there is none, and all three toc files are fully `[done]`.
> The workflow below is kept for maintenance (fixing or re-importing an existing
> lesson) and as the reference for the next course built on this machinery.

**Prime Japanese** is the 100-lesson Japanese course in `tutorial`, held together by a
`TutorialPlaylist` called "Prime Japanese". Titles are `PJ-1: …`, category `japanese`.
Started **2026-09-09**, completed **2026-09-19**; it is the sixth course on the Prime machinery and — like Prime
Korean and Prime Russian — it **teaches in Uzbek**; Japanese is only the material.
**No English anywhere.** Target: noldan mustahkam **N4**, N3 ga eshik ochib.
Its three differences from Prime Korean are worth remembering:
- the script block is **12 lessons, not 8** — Japanese has three writing systems
  (hiragana, katakana, kanji) working inside one sentence, and they cannot be rushed;
- **furigana is never thrown away.** Romaji stops at PJ-21, but every kanji carries its
  reading in `<ruby>` for all 100 lessons. That is how Japanese learner material is
  actually printed;
- readings start at **PJ-13** (PJ-1…PJ-12 carry no grammar to embed), and they **have
  audio** — `ja-JP-NanamiNeural` / `ja-JP-KeitaNeural`, alternating.
When the user asks (e.g. "make the next 3 Prime Japanese lessons"):
1. Read `tutorial/management/commands/STYLE_GUIDE_PRIME_JAPANESE.md`.
2. Read `tutorial/management/commands/toc_prime_japanese.txt` (header gives PREFIX,
   CATEGORY, AUTHOR, PLAYLIST; body is the ordered 100-lesson list with `[done]`/`[next]`).
3. Find where to continue: `Tutorial.objects.filter(title__startswith='PJ-')`.
4. Write into `tutorial/management/commands/_tutorials_prime_japanese_<range>.py` as
   `PLAYLIST = {...}` + `TUTORIALS = [...]` (copy `PLAYLIST` unchanged from the previous
   batch; each lesson carries `"order": <lesson number>`, category `japanese`).
5. Import: `python manage.py import_tutorials <file> --author=prime` (`--republish` to
   overwrite). The importer creates the playlist itself.
6. Mark the range `[done]` in the toc, then give the `railway run python manage.py
   import_tutorials ...` command — automatically, every time.
**Each Prime Japanese lesson from PJ-13 has THREE legs, written together in batches of 3:**
1. the **tutorial** (`tutorial`, PJ-n) — teaches the pattern;
2. the **practice** (`practice`, 20 questions; **12** for the script lessons PJ-1…PJ-12),
   subject **`日本語`**. Guide: `practice/management/commands/STYLE_GUIDE_PJ_PRACTICE.md`,
   list: `toc_pj_practices.txt`. Always pass `--expect-questions`;
3. the **reading** (`corner`, collection "Prime Japanese Readings", `order` = lesson
   number) — the pattern living in a text, with `cn-word` glosses, a `grammar` block,
   2–3 questions and **audio**. Guide: the overrides in
   `corner/management/commands/toc_prime_japanese_readings.txt`.
Import order per batch: tutorials → practices → readings → audio → re-run
`import_tutorials --republish` so the `stories` links resolve (the story must exist first).
**⚠️ ALWAYS PREVIEW THE NARRATION BEFORE GENERATING AUDIO.** Render each story the way
`gen_corner_audio` does (strip `<rt>`, strip tags, drop the speaker tag) and read the
result. On the first batch this caught `行来ました` — a bulk `きました`→`来ました` edit had
eaten the middle of `行きました`, producing a non-word that every gate passed because it was
structurally valid ruby. One second of reading beats a wasted audio run and a broken mp3.
**⚠️ A READING'S QUIZ IS AUTHORED HTML — `story_detail.html` USED TO ESCAPE IT** (fixed
2026-09-10, regression tests in `corner/tests.py`). Question text, choices, the grammar
`pattern` and its `examples` were rendered without `|safe` on the web page while the print
sheet rendered them properly, so every Prime Japanese reading showed pupils literal
`<ruby>教室<rt>きょうしつ</rt></ruby>` markup in its quiz. Prime Japanese is the first shelf
whose questions carry furigana, which is why nothing caught it earlier.
**⚠️ A PRACTICE CHOICE IS AUTHORED HTML TOO — the same bug lived in `practice`** (fixed
2026-09-18, regression tests in `practice/tests.py`). `question_text`, `hint` and
`explanation` were rendered with `|safe` but `choice.text` was not, in
`take_practice.html`, `practice_result.html` and `review_attempt.html` (the print sheet
and Journey always rendered it), so every Prime Japanese answer showed literal
`<ruby>父<rt>ちち</rt></ruby>`. `examprep/_block.html` had it as well. And the daily
Telegram poll glued the reading onto the kanji (父ちち) until `to_text` learned corner's
`RUBY_RT_RE` — a poll option is plain text, so the furigana must be dropped, not stripped
around. The `exam` mock simulator still escapes choice text; its banks carry no markup.
**⚠️ THE SPEAKER TAG MUST BE STRIPPED FOR TTS TOO** (fixed 2026-09-10 in
`gen_corner_audio.py`, `SPEAKER_TAG_RE` + `SPEAKER_PREFIX_RE`, regression tests in
`corner/tests.py`). The markup rule was anchored at `<strong>`, but `_chunks()` splits the
body on `</p>` so every chunk still opens with its own `<p>`; the plain-text fallback that
rescued Korean in practice only started on Latin or Hangul. So Japanese speaker names were
read aloud. All 18 PJ mp3s were regenerated on 2026-09-10. The narration preview below is
what caught it: run it, and read the speaker lines too.
**⚠️ `<rt>` MUST BE STRIPPED FOR TTS** (fixed 2026-09-09 in `gen_corner_audio.py`,
`RUBY_RT_RE`, with regression tests in `corner/tests.py`). Prime Japanese is the first shelf
to use furigana; naive tag-stripping turned `<ruby>日本語<rt>にほんご</rt></ruby>` into
`日本語にほんご` and the narrator said every kanji word twice. Keep the kanji, drop the
reading — a Japanese voice needs kanji to segment words at all.
**⚠️ The narrative-frame exception RETIRES AT PJ-20.** Before it, readings may use a small
closed list of verbs (あります・います・行きます・来ました…) because no verb has been taught
yet; from PJ-20 the pupil has 〜ます, so every verb in a reading must be one the lessons
actually gave, in the form they gave it. The gate encodes this by order, not just prose —
`frame = FRAME_VERBS if story.order < 20 else SET_WORDS`. Verify it bites by injecting a
later form into a PJ-20+ story and watching it fail.
**⚠️ Practice files build their Japanese from helper constants (`W`, `HO`, `IK`…), so a
choice written as a plain string instead of an f-string ships `{AS}` literally to the pupil.**
Every practice gate now scans text/choices/explanations for `\{[A-Za-z_]\w*\}` — that caught
one in PJ-20 that all other checks passed.
**⚠️ The reading gate enforces the CUMULATIVE rule mechanically** (`verify_pj_stories_*.py`):
an explicit inventory of what is taught so far, a forbidden list of later patterns
(い-adjectives before PJ-25, も before PJ-19, 〜ます before PJ-20, 〜がほしい before PJ-39) and
an exemption list for set words that merely *contain* a forbidden string — `すみません` is not
the 〜ません verb form and `でも` is not the particle `も`. It also checks the tutorial's
`"stories": [...]` titles actually exist, because `import_tutorials` only *warns* on a typo
and the lesson then silently ships without its Reading card.
**⚠️ THE RAMP GATE** (this course's answer gate). Two things ship broken most easily here,
and both are silent: **a kana or kanji used before the lesson that teaches it**, and **an
answer key that disagrees with the kana table**. Every batch is checked twice, the second
time by throwaway scripts in the scratchpad (`verify_pj_<range>.py` for the lessons,
`verify_pj_practice_<range>.py` for the tests) that rebuild a Hepburn table from scratch,
re-derive every reading answer by that table, and refuse any character not yet taught.
They also check every `pe-*`/`pj-*` class used is defined in `style.css`, balanced `<div>`
and `<ruby>`, no `<script>`/`style=`, and no English in the prose. Run, fix, then import.
The romaniser itself is **kept**, not retyped each batch:
`tutorial/management/commands/_romaji.py` (a helper module like `_svgkit.py`, not a command).
Run `python3 tutorial/management/commands/_romaji.py` — it self-tests on 43 words across both
scripts, and each batch's throwaway gate imports `romanise` from it. Four things it must get
right, every one of them a bug that self-test caught: **`ii` and `ei` are NOT collapsed**
(大きい is `ōkii`, 先生 is `sensei` — only `aa`/`uu`/`oo`/`ou` take a macron) but the katakana
length mark **`ー` always does**; **yoon inserts a y** (き+ゃ → kya) while **small plain vowels
replace it** (フ+ァ → fa); and **`は` as a particle is a lexical exception**
(こんにちは → `konnichiwa`). Also: a question whose key is a *romanisation* of えい is ambiguous
by construction — ask about the **talaffuz** instead, since both `sensei` and `[sensē]` are
defensible. And **widen the gate's regex to `[ぁ-ゟァ-ヶー]`** for the katakana lessons: a
hiragana-only pattern silently skips every katakana question instead of failing loudly.
The depth bar counts **prose, not markup** — strip tags before measuring, or a lesson with a
31-tile kana grid is punished for the diagrams that make it good. (Do NOT also exclude tables:
PJ-5 and PJ-9 fall under 900 without them, so table text is part of the intended count.)
From PJ-10 the gate also checks **every kanji in prose sits inside `<ruby>`** — exempting only
the specimen containers (`pj-kanji__ch`, `pj-stroke__s`, a table's `pj-stem` column, the bare
radical glyphs 亻氵), since a specimen's reading is printed beside it. That check caught 20
bare kanji in one batch, mostly grammar terms in brackets.
For a numbers/date lesson, verify the **readings** too: `verify_pj12_numbers.py` reimplements
Japanese numerals from the rules (ones, tens, the 300/600/800 and 3000/8000 sound changes, the
four-gatsu/shichi-gatsu/ku-gatsu months, the ついたち…とおか days plus 14/20/24, the age
irregulars 1/8/10/20) and checks all 54 readings the lesson claims, then the practice keys
against the same reader.
**⚠️ Never cite a choice letter or position in a practice explanation** —
`PracticeQuestion.display_choices()` shuffles with a seed from the question id, so the
pupil's order is not the file's order. Quote the choice's own text in `<strong>`.
The visual kit **reuses the whole `pe-*` component set** and adds Japanese-only pieces
(`pj-kana` gojūon cards, `pj-pair` hiragana⇄katakana fork, `pj-kanji` character cards,
`pj-yomi` on/kun fork, `pj-joshi` particle strip, `pj-conj` conjugation ladder, `pj-group`
verb-group fork, `pj-level` politeness ladder, `pj-say`, `pj-stroke`, `pj-big`, plus
`pe-ex__ja` and the `.pj-dim` faint-furigana self-test) in the **PRIME JAPANESE** section
at the bottom of `static/css/style.css`. Pure CSS — never add JavaScript, and never invent
a `pj-*` class without adding it to that section and the style guide first.
Japanese punctuation is **Japanese**: 。 、 「」 — never `.` `,` `""`.
Prime Japanese is **not** Prime Korean. The two look similar on the page and the languages
genuinely rhyme, but never copy a Korean lesson across — the particles, the verb groups and
the politeness system are different systems.
⚠️ Adding this course put a **sixth subject in the Telegram rotation** (`日本語` →
"Yapon tili" 🇯🇵), so the daily channel post is now six questions, not five.

## Creating Prime Math tutorials (bulk) — maktab matematikasi, oʻzbek tilida
**Prime Math** is the 100-lesson school-maths course in `tutorial`, held together by a
`TutorialPlaylist` called "Prime Math". Titles are `PM-1: …`, category `math`. It is the
fourth course on the Prime machinery and the first that is **not a language**: it runs from
5-sinf arithmetic to a solid 9-sinf level (sonlar → kasr/foiz → algebra → funksiya va grafik
→ geometriya → statistika → matnli masalalar → mantiq), and it feeds the English-language
SAT Math tutorials (`SAT-…`) that already exist. Taught **in Uzbek**; the only English
allowed is the term equivalent in each lesson's `pe-gloss` key-words list (the SAT bridge).
When the user asks (e.g. "make the next 3 Prime Math lessons"):
1. Read `tutorial/management/commands/STYLE_GUIDE_PRIME_MATH.md`.
2. Read `tutorial/management/commands/toc_prime_math.txt` (header gives PREFIX, CATEGORY,
   AUTHOR, PLAYLIST; body is the ordered 100-lesson list with `[done]`/`[next]` markers).
3. Find where to continue: `Tutorial.objects.filter(title__startswith='PM-')`.
4. Write into `tutorial/management/commands/_tutorials_prime_math_<range>.py` as
   `PLAYLIST = {...}` + `TUTORIALS = [...]` (copy `PLAYLIST` unchanged from the previous
   batch; each lesson carries `"order": <lesson number>`, category `math`).
5. Import: `python manage.py import_tutorials <file> --author=prime` (`--republish` to
   overwrite). The importer creates the playlist itself.
6. Mark the range `[done]` in the toc, then give the `railway run python manage.py
   import_tutorials ...` command — automatically, every time.
**Each Prime Math lesson has THREE legs, written together in batches of 3:**
1. the **tutorial** (`tutorial`, PM-n) — teaches the idea, with a `pm-solve` ladder whose
   right column says *why* each line happened, and **at least one worked matnli masala
   whatever the topic**;
2. the **practice** (`practice`, 20 questions, subject **`Matematika`**) — drills it;
   **questions 19–20 are always word problems.** Guide:
   `practice/management/commands/STYLE_GUIDE_PM_PRACTICE.md`, list: `toc_pm_practices.txt`.
   Always import with `--expect-questions=20`;
3. the **reading** (`corner`, collection "Prime Math Readings", `order` = lesson number) —
   the maths doing real work in a text. Guide: the overrides in
   `corner/management/commands/toc_prime_math_readings.txt`.
Import order per batch: tutorials → practices → readings → re-run `import_tutorials
--republish` so the `stories` links resolve (the story must exist first).
**Corner has a SECOND maths shelf: "Matematika olami"** (`toc_matematika_olami.txt`) —
standalone texts bound to no lesson: buyuk matematiklar (al-Xorazmiy, Beruniy, Ulugʻbek,
Gauss, Ramanujan), tabiatdagi matematika, kundalik hayotdagi matematika, jumboqlar. This is
the shelf pupils open for pleasure; write 2–3 alongside the lesson batches or on request.
Facts must be true.
**⛔ NO AUDIO on either maths shelf** — formulas, `x²` and `3/4` do not survive TTS. Never
run `gen_corner_audio` / `import_corner_audio` for them and never offer it.
**⚠️ THE ARITHMETIC GATE (the rule that matters most).** A wrong answer key is the worst bug
this course can ship. Every numeric answer in the tutorials, the practices and the readings
is computed twice — the second time by a throwaway script in the scratchpad
(`verify_pm_<range>.py`) that recomputes each answer and prints any mismatch. Run it, fix,
then import.
The visual kit **reuses the whole `pe-*` component set** and adds maths-only pieces
(`pm-solve` solving ladder, `pm-frac` fractions, `pm-root`, `pm-num` number line, `pm-col`
column arithmetic, `pm-fig` + inline SVG figures with `pm-ln`/`pm-fill`/`pm-lbl`, `pm-model`
bar model, `pm-word` phrase→symbol table, `pm-check`, `pm-est`, plus `pe-ex__math`) in the
**PRIME MATH** section at the bottom of `static/css/style.css`. Pure CSS — never add
JavaScript, and never invent a `pm-*` class without adding it to that section and the style
guide first. Maths is written as **HTML, never LaTeX** (`x<sup>2</sup>`, × ÷ √ ≤ ≥ π °,
decimals with a comma), and geometry figures are **inline SVG**, never uploaded images.
Prime Math is **not** the SAT course (`SAT-…`, English, exam-shaped) and not the Math
Championship game (auto-generated, no explanations). It is the school course itself, from
zero, in order.

## Creating Prime SAT Math lessons (bulk) — digital SAT, ikki tilda
> ✅ **THIS COURSE IS FINISHED (2026-09-05).** All 100 lessons, 100 practices (2,000
> questions) and 100 Corner readings with audio are written and imported. Do **not**
> start a "next batch" — there is none. The workflow below is kept for maintenance
> (fixing or re-importing an existing lesson) and as the template for the next course.
> **Reading & Writing** — the other half of the same test — was started 2026-09-07 and
> lives in `examprep`, not here; see its own section below.

**Prime SAT Math** is the 100-lesson digital-SAT maths course in `tutorial`, held together
by a `TutorialPlaylist` called "Prime SAT Math". Titles are `SAT-1: …`, category `math`.
It is the fifth course on the Prime machinery and the **only bilingual one**: the exam
speaks **English**, the teacher speaks **Uzbek**.
⚠️ **This is a REWRITE, not a new course.** `SAT-1 … SAT-100` already exist in the DB from
an older, thinner generation (English prose, two Uzbek asides, no playlist, no practice).
The new lessons carry **the same titles** and go in with `--republish`, overwriting them.
**Never reword a title** — the title is the importer's match key, and a changed one creates
a duplicate lesson instead of upgrading the old one. ⚠️ **Take titles from the DB, not from
the toc.** On 2026-09-04, 45 of the 100 titles in `toc_prime_sat_math.txt` differed from the
live ones (dashes, "Vertices" vs "Vertex", trimmed subtitles); the toc has been realigned and
carries a warning in its header, but always confirm with
`Tutorial.objects.filter(title__startswith='SAT-')` before writing a batch.
When the user asks (e.g. "make the next 5 Prime SAT lessons"):
1. Read `tutorial/management/commands/STYLE_GUIDE_PRIME_SAT.md` (§0 is the language split,
   §0.1 the American number format, §0.2 the facts about the test, §7 the answer gate).
2. Read `tutorial/management/commands/toc_prime_sat_math.txt` (header gives PREFIX, CATEGORY,
   AUTHOR, PLAYLIST; body is the ordered 100-lesson list with `[done]`/`[next]` markers).
   The old `toc_sat_math.txt` is marked SUPERSEDED — do not write from it.
3. Find where to continue: `Tutorial.objects.filter(title__startswith='SAT-')` plus the
   toc's `[next]` markers (the DB alone lies here — all 100 titles already exist).
4. Write into `tutorial/management/commands/_tutorials_prime_sat_<range>.py` as
   `PLAYLIST = {...}` + `TUTORIALS = [...]` (copy `PLAYLIST` unchanged from the previous
   batch; each lesson carries `"order": <lesson number>`, category `math`).
5. Import with **`--republish`** (not optional — the old lesson is already there).
6. Mark the range `[done]` in both tocs, then give the two `railway run python manage.py …`
   commands — automatically, every time.
**Each Prime SAT lesson has THREE legs, written together in batches of 5:**
1. the **tutorial** (`tutorial`, SAT-n) — teaches the idea in Uzbek, with at least two
   `.ps-stem` exam questions in English and their traps named;
2. the **practice** (`practice`, 20 questions, subject **`Math`** — Telegram shows it as
   "Matematika (SAT)"; NOT `Matematika`, which is Prime Math's) — drills it. Guide:
   `practice/management/commands/STYLE_GUIDE_PS_PRACTICE.md`, list: `toc_ps_practices.txt`.
   Questions in English, explanations in Uzbek. Always `--expect-questions=20`.
3. the **reading** (`corner`, collection "Prime SAT Readings", `order` = lesson number)
   — the maths doing real work in an **English** text, with `cn-word` Uzbek glosses,
   an "Exam English" block and **audio**. Guide: the overrides in
   `corner/management/commands/toc_prime_sat_readings.txt`.
   ⛔ **No algebraic notation in a reading's body** — no x, no equations. Quantities are
   English ("a joining fee of $30 and $8 for each event"). Two reasons, both hard: it is
   the skill being trained (turning an English sentence into maths), and an equation does
   not survive TTS. Spell units out (millilitres, degrees) so the narrator reads them.
   ⚠️ **Always pass `--voice` explicitly.** This shelf sits under the *Matematika* subject,
   whose `gen_corner_audio` default voice is not English — an unattended run narrates an
   English text with a Korean voice. Alternate `en-US-JennyNeural` / `en-US-GuyNeural`.
Import order per batch: tutorials → practices → readings → audio → `import_tutorials
--republish` (so the `"stories": [...]` links resolve; the story must exist first).
```
python manage.py import_tutorials tutorial/management/commands/_tutorials_prime_sat_<range>.py --author=prime --republish
python manage.py import_practices practice/management/commands/_practice_ps_<range>.py --master=prime --expect-questions=20
python manage.py import_corner corner/management/commands/_stories_prime_sat_readings_<range>.py --author=prime
python manage.py gen_corner_audio --collection="Prime SAT Readings" --only <n> --voice en-US-JennyNeural
python manage.py import_corner_audio corner/management/commands/audio/prime-sat-readings --collection="Prime SAT Readings"
python manage.py import_tutorials tutorial/management/commands/_tutorials_prime_sat_<range>.py --author=prime --republish
```
**Corner has a SECOND SAT shelf: "SAT olami"** (`toc_sat_olami.txt`, subject Matematika,
order 4) — standalone Uzbek texts about the **exam itself**, bound to no lesson: how the
adaptive module works, how 1,600 is put together, Desmos, test day, why the test changed in
2024. This is the shelf a pupil opens to understand what they have signed up for. ⛔ **No
audio** (the prose is Uzbek, the English in it is single terms — same as Koreya olami), and
⛔ **never invent fees, test dates, centre names or university cut-offs**: describe the
process and send the reader to the official source. Write 2–3 alongside the lesson batches
or on request. Facts must be true.
**⚠️ THE ANSWER GATE** (inherited from Prime Math and extended). Every numeric answer in the
lessons and all 20 keys of every practice are computed twice, the second time by throwaway
scripts in the scratchpad (`verify_sat_<range>.py` for the practices, plus one for the
tutorials) that recompute each answer by a **different route** — brute force over
`Fraction`s, or a numeric fingerprint of the expression at three sample points — and print
any mismatch. They also check the key is among the choices, no two choices are equal, and
numeric choice lists are sorted. Then re-read each English stem and ask whether a careful
reader could defend a second answer: **ambiguity is a bug**. Run, fix, then import.
The visual kit **reuses the whole `pe-*` set and the whole `pm-*` maths set**, and adds the
`ps-*` pieces an exam course needs (`ps-stem` + `ps-ch` + `ps-sol` the exam question card,
`ps-tactic` the move, `ps-trap` the planted wrong answer, `ps-desmos` the keystrokes,
`ps-gridin` the answer box, `ps-phrase` exam English → what it asks, `ps-time` the pacing
chip) in the **PRIME SAT** section at the bottom of `static/css/style.css`. Pure CSS — never
add JavaScript, and never invent a `ps-*` class without adding it to that section and the
style guide first. Maths is **HTML, never LaTeX**; figures are inline SVG.
**⚠️ THE DOLLAR-SIGN TRAP (fixed 2026-09-04, do not reintroduce).** `tutorial_detail.html`
renders a lesson through the `render_math` filter, and MathJax is loaded on that page. Both
used to treat `$…$` as inline maths — so in a lesson full of prices, everything between two
amounts was read as a formula and **stripped of its markup**: paragraphs merged and the rest
of the page collapsed into one grey block (it hit SAT-3, SAT-5, SAT-10 and eight older
lessons). The fix is in place — `render_math` now refuses a region that crosses a block
boundary, runs past 200 characters or opens mid-markup, and `inlineMath` no longer lists
`['$','$']` — with regression tests in `tutorial/tests.py`. Write prices normally (`$12`);
never "fix" this by escaping them, and if real LaTeX is ever needed use `\( … \)`.

**Numbers use the SAT's own convention — `3.5` and `1,200`, decimal point and comma
thousands** — the exact opposite of Prime Math's `3,5`. A pupil who types a comma into a
grid-in loses the mark, so the habit is broken inside the course.
Prime SAT is **not** Prime Math (Uzbek school maths, from zero) and not the Math
Championship. It is the exam itself: its sentences, its traps and its clock.

## Creating Prime GMAT lessons (bulk) — GMAT Focus Quant, ikki tilda
> ✅ **THE QUANT BLOCK IS FINISHED (2026-10-02).** GMAT-1…25, 25 practices (500 questions;
> GMAT-25's is a mixed review of the whole course) and 25 Corner readings with audio.
> **DATA INSIGHTS is in progress in the same playlist** (user's choice 2026-10-02):
> **✅ completed the same day: GMAT-26…35** (Data Sufficiency ×5, Table Analysis, Graphics
> Interpretation, Two-Part Analysis, Multi-Source Reasoning, strategy) — 35 lessons, 700 practice
> questions and 35 readings with audio in the whole course. **Verbal Reasoning lives in
> `examprep`** (track `GMAT`, completed 2026-10-02) — see "Creating GMAT Verbal lessons" below.
> The multi-part formats are rebuilt as single-answer practice questions that keep the "no
> partial credit" rule: three statements → "I and III only", two columns → a PAIR per choice,
> drop-downs → one blank. Tables and charts come from `tutorial/management/commands/_dikit.py`
> (never hand-typed); `verify_gmat_31_35.py` parses them back out of the HTML and re-measures
> every bar and dot. `.pm-fig` / `.pe-table-wrap` now carry the chart palette themselves, so a
> chart in a practice question is no longer drawn black.
> ⚠️ **Every Data Sufficiency practice question is imported with `"fixed_order": True`**
> (`PracticeQuestion.fixed_order`, migration `practice/0007`): the five DS verdicts are
> always A–E on the real test and must not be shuffled. Production needs that migration
> before `import_practices` can write the flag — deploy the code first.
> ⚠️ **The DS gate derives every verdict by brute force** (`verify_gmat_26_30.py`): a model
> per question — worlds, the asked quantity, the two statements as predicates. Two lessons
> from batch 1: it caught **three questions whose statements contradicted each other**
> (the real GMAT never does that), and a **too-narrow world set can fake sufficiency** —
> widen it, and hand-check every "sufficient" claim is mathematically forced.

**Prime GMAT** is the course for MBA / business-master's applicants, in `tutorial`,
playlist "Prime GMAT", titles `GMAT-1: …`, category `math`. **Started 2026-10-01 as a
5-lesson Quant pilot; Quant block (GMAT-1…25) completed 2026-10-02.** It is Prime SAT Math's machinery and language
split (exam English, teacher Uzbek, `3.5` / `1,200`), with these differences:
- **five** answer choices;
- no calculator, so no `ps-desmos`;
- no grid-ins;
- no geometry;
- **no Data Sufficiency**: in the Focus Edition that lives in Data Insights.

The pupil is an adult, so examples are business-shaped. When the user asks (e.g. "make
the next 5 Prime GMAT lessons"):
1. Read `tutorial/management/commands/STYLE_GUIDE_PRIME_SAT.md` **and then**
   `STYLE_GUIDE_PRIME_GMAT.md` (only the differences, plus §0.1 the test facts).
2. Read `toc_prime_gmat.txt` (`[done]`/`[next]`) and `corner/…/toc_prime_gmat_readings.txt`.
3. Write the three legs together, batches of 5:
   - `_tutorials_prime_gmat_<range>.py`;
   - `practice/…/_practice_pg_<range>.py` (subject **`GMAT`**, 20 questions);
   - `corner/…/_stories_prime_gmat_readings_<range>.py` (collection "Prime GMAT Readings",
     subject Matematika, business genre).
4. Run the answer gate `verify_gmat_<range>.py` in the scratchpad. It brute-forces every
   "must be true" item over negatives, 0, 1 and fractions, and it checks days of the week
   against `datetime`. Copy `verify_gmat_21_25.py`'s shape (the latest: it enumerates sample spaces for probability, flags tables that will overflow a phone, and a trap card naming a value that is not among the choices), because it also enforces the
   **depth bar**: ≥ 900 words of prose, ≥ 3 `pe-uz`, and the counts of every other piece.
   The pilot's gate did not, and GMAT-4/5 shipped thin until batch 2 caught them.
   **Screenshot any table at 390px.** `pm-word` cells do not wrap, so a 3-column table with
   sentences in it runs off a phone screen; prefer 2 short columns or plain paragraphs.
   Prove the gate bites, fix, then import:
```
python manage.py import_tutorials tutorial/management/commands/_tutorials_prime_gmat_<range>.py --author=prime
python manage.py import_practices practice/management/commands/_practice_pg_<range>.py --master=prime --expect-questions=20
python manage.py import_corner corner/management/commands/_stories_prime_gmat_readings_<range>.py --author=prime
python manage.py gen_corner_audio --collection="Prime GMAT Readings" --only <n> --voice en-US-JennyNeural   # odd n; GuyNeural for even
python manage.py import_corner_audio corner/management/commands/audio/prime-gmat-readings --collection="Prime GMAT Readings"
python manage.py import_tutorials tutorial/management/commands/_tutorials_prime_gmat_<range>.py --author=prime --republish
```
5. Mark `[done]` in both tocs, then append the production lines (`--author=powerty`,
   `--master=powerty`) to `temporary.txt`.

Subject `GMAT` is **not** in the Telegram `ROTATION`. Add it only if asked. Data Insights
is done (GMAT-26…35, same playlist); Verbal lives in `examprep` — see its own section.

## Creating Logic Arena puzzles (bulk) — sealed-answer logic problems
**Logic Arena** (`logic` app, `/logic/`, uz "Mantiq maydoni") is the weekly logic-puzzle
section: nine coins and two weighings, the wolf/goat/cabbage, the twelve-coin problem. Its
one idea is that **you answer but you are not told whether you were right until the reveal
date** — a puzzle opens, everyone seals an answer, and a week later the solution and the
wall of solvers appear for everyone at once. Answering while sealed is worth full points;
solving an old one from the archive is worth half. Guests may read; only logged-in users
may answer. No JavaScript anywhere — the countdown is a server-rendered number and the
hint/solution are native `<details>`.
Puzzles are **bilingual in the data itself** (English + `*_uz` columns on the model), not
through gettext: the bodies are content, not interface. Figures are **inline SVG built by
`logic/figures.py`** — never an uploaded image.
When the user asks (e.g. "make the next 4 logic puzzles"):
1. Read `logic/management/commands/STYLE_GUIDE_LOGIC.md` (how to choose a puzzle, why the
   typed answer must be a short unguessable value, the figure kit; section 12 holds the
   user's own tips once they share them).
2. Read `logic/management/commands/toc_logic_puzzles.txt` (header gives AUTHOR, SCHEDULE;
   body is the ordered list with `[done]`/`[next]` markers and a candidate pool).
3. Find where to continue: `LogicPuzzle.objects.order_by('-number').first()`.
4. Write `logic/management/commands/_puzzles_logic_<range>.py` as `SCHEDULE = {...}`
   (copied unchanged from the previous file — one season, one schedule) + `PUZZLES = [...]`,
   **two puzzles per round**, one gentler and one harder.
5. Import: `python manage.py import_logic <file> --author=prime` (`--republish` to
   overwrite, `--draft` to import unpublished). The importer refuses a puzzle whose Uzbek
   title/body/solution is missing.
6. Mark the range `[done]` in the toc, then give the `railway run python manage.py
   import_logic ...` command — automatically, every time.
**⚠️ THE ANSWER GATE.** A wrong answer key is the worst bug this section can ship — the
pupil is told they were wrong a week after they were right, in public on the solvers wall.
Every answer is computed twice, the second time by a throwaway script in the scratchpad
(`verify_logic_<range>.py`) that derives each answer independently (brute force, BFS over
states, or an explicit formula) and prints any mismatch. Run it, fix, then import.
**Keep at least four rounds ahead of today** or the Arena runs out of live puzzles.
The visual kit is the `lg-*` section at the bottom of `static/css/style.css` (`lg-hero`,
`lg-card`, `lg-status`, `lg-rule` constraint box, `lg-ask` "what to type" box, `lg-fold`
hint/solution `<details>`, `lg-envelope` wax seal, `lg-steps` numbered solution ladder,
`lg-moral` the-trick line, `lg-fig` + `lg-ln`/`lg-fill`/`lg-lbl` for figures). Pure CSS —
never add JavaScript, and never invent an `lg-*` class without adding it to that section
and to the style guide first.
Logic Arena is **not** the Math Championship (auto-generated, instantly marked) and not a
practice test. It is one hard, beautiful problem a week with a real explanation attached.

## Creating GMAT Verbal lessons (bulk) — GMAT Focus Verbal Reasoning, ikki tilda
> ✅ **THIS TRACK IS FINISHED (2026-10-02).** 24 lessons, 129 questions, 16 real-fact RC passages:
> strategy 1–3, Critical Reasoning 10–13 + 20–26, Reading Comprehension 30–36, timed drills 40–42.
> With Prime GMAT (Quant + Data Insights, GMAT-1…35) **all three GMAT Focus sections are covered.**
> Do not start a "next batch"; the workflow below is for maintenance or extra drills on request.
**GMAT Verbal** is the fourth `ExamTrack` in `examprep` (name `GMAT`, slug `gmat`, order 4),
**started 2026-10-02**: the third section of the test whose Quant and Data Insights are the
`tutorial` course Prime GMAT. Titles `GMAT Verbal N: …`, all `skill: reading`. It lives in
examprep for the SAT R&W reason (one passage + one graded question = one `LessonBlock`).
The section: **23 questions / 45 min, Critical Reasoning + Reading Comprehension, five
choices, NO Sentence Correction** (mba.com, checked 2026-10-02).
When the user asks (e.g. "make the next 5 GMAT Verbal lessons"):
1. Read `examprep/management/commands/STYLE_GUIDE_SAT_RW.md`, then
   `STYLE_GUIDE_GMAT_VERBAL.md` (only the differences: adult pupil, 5 choices, CR ≤ 100 words,
   RC passage in its own block + 2–4 question blocks, the five CR traps, the negation test).
2. Read `toc_gmat_verbal.txt` (`[done]`/`[next]`, topic decades 1/10/20/30/40).
3. Write `examprep/management/commands/_lessons_gmat_verbal_<range>.py` — **load** `TRACK`, the
   `TOPIC_*` dicts and the `cr()` / `ask()` / `why()` / `steps()` / `cards()` helpers from
   `_lessons_gmat_verbal_1_12.py` by path, as `_lessons_gmat_verbal_3_22.py` does (never copy
   them — one definition). New topics are defined in the batch that first uses them. ≥ 5 answerable questions per lesson (≥ 4 in strategy).
4. Gate: `verify_gmat_verbal_<range>.py` in the scratchpad (copy `verify_gmat_verbal_1_12.py`
   — 5 choices / one key / every choice named once in the `.sr-why` with the right tag / no
   letters / no Uzbek in `.sr-passage` / CR 25–100 words / kit classes / ASCII `'` in Uzbek).
   Prove it bites, then **re-argue every distractor by eye** — batch 1 lost a key that a
   careful reader could argue against (the Saturday-survey question), batch 2 a distractor
   that was secretly relevant (survivorship: "whether any hires have since left"). Gate on the
   script's **exit code** — piping it through `tail` once let a failing batch import.
5. `python manage.py import_examprep <file> --author=prime`, mark `[done]`, append the
   `--author=powerty` line to `temporary.txt`.

## Creating SAT Reading & Writing lessons (bulk) — digital SAT, ikki tilda
**SAT Reading & Writing** is the site's third `ExamTrack` (`examprep`, slug `sat`, beside
TOPIK and IELTS) and the sixth course on the Prime machinery — **started 2026-09-07**.
Titles are `SAT R&W 1: …`. It is the other half of the test Prime SAT Math prepares, and it
inherits that course's language rule: **the exam speaks English, the teacher speaks Uzbek**,
numbers the American way (`3.5`, `1,200`).
It lives in `examprep` and **not** in `tutorial` where Prime SAT Math lives — decided
2026-09-06, do not re-litigate. The reason is the content's shape: every digital-SAT R&W
question comes with its *own* 25–150-word passage and is answered on the spot, which is
exactly one `LessonBlock` (`rich_text` + `choices` + `explanation`) — graded, scored,
tracked. In `tutorial` the lesson is one HTML field, so questions would be dead `<details>`
boxes. Accepted cost: SAT is split across two apps; `prime/subjects.py` and site search
already join them for the pupil.
When the user asks (e.g. "make the next 5 SAT reading lessons"):
1. Read `examprep/management/commands/STYLE_GUIDE_SAT_RW.md` (§0 the language split, §0.2
   the facts about the test, §1 the one-passage-one-question rule, §3 the `sr-*` kit,
   §4 the trap taxonomy, §8 the answer gate).
2. Read `toc_sat_reading.txt` or `toc_sat_writing.txt` (header gives TRACK, SKILL, AUTHOR;
   body is the ordered lesson list with `[done]`/`[next]` markers). The two tocs are the
   two halves of **one** 54-question exam section — the split is ours, not the exam's:
   Craft and Structure + Information and Ideas → `reading`; Standard English Conventions +
   Expression of Ideas → `writing`.
3. Find where to continue:
   `Lesson.objects.filter(track__name='SAT', skill='reading').order_by('-order').first()`
4. Write `examprep/management/commands/_lessons_sat_<skill>_<range>.py` as `TRACK = {...}`
   + one `TOPIC_* = {...}` dict per question type + `LESSONS = [...]` (copy `TRACK`
   unchanged from the previous batch). **Minimum 4 answerable questions per lesson** — a
   lesson that only explains has failed, whatever the prose is like.
5. Import: `python manage.py import_examprep <file> --author=prime` (`--republish` to
   overwrite). No new importer, no audio pipeline — R&W has no listening component and
   no essay.
6. Mark the range `[done]` in the toc, then give the `railway run python manage.py
   import_examprep ...` command — automatically, every time.
**⚠️ THE DEFENSIBILITY GATE** (this course's answer gate). Prime Math has arithmetic;
R&W has this: **a question a careful reader can defend two answers to is a bug**. Every
batch is checked twice, the second time by a throwaway `verify_sat_rw_<range>.py` in the
scratchpad that checks four choices with exactly one key, no duplicates, an explanation on
every question, no choice **letters** in it, every choice named at its **opening words**,
no Uzbek inside `.sr-passage`, passages inside 25–150 words, balanced `<div>`s, and no
undefined `sr-*`/`pp-*` class. Then re-read every stem by eye and argue for each distractor.
**⚠️ NEVER write "Choice A" / "(B)" in an explanation.** `LessonBlock.display_choices()`
**shuffles** choices with a seed from the block id, so the pupil's order is unknowable —
quote the choice's opening **text** in bold instead. Easiest way to ship a broken lesson.
The visual kit is the **SAT READING & WRITING** (`sr-*`) section at the bottom of
`static/css/examprep-kit.css` — `sr-passage` the Bluebook passage pane (+`--verse`),
`sr-blank` the gap, `sr-focus` the underlined stretch, `sr-notes` the Rhetorical Synthesis
notes card, `sr-data` the scrollable table/figure, `sr-why` the choice autopsy, `sr-time`
the pacing chip — used alongside the shared `pp-*` kit (`pp-steps`, `pp-flashcards`, and
the automatic MCQ) and the inline-styled callouts TOPIK and IELTS use. Pure CSS — never
add JavaScript, and never invent an `sr-*` class without adding it to that section and the
style guide first.
The banks are ready but empty: `examprep/banklabels.py` has a `sat` block (English `en_*`
grammar categories, Latin/Greek root families, levels read `SAT 650`), so a grammar or
vocab bank for this track needs entries written, not plumbing. Their cards only appear on
the track page once rows exist.
Corner's **"SAT olami"** shelf (`toc_sat_olami.txt`) is the companion: Uzbek prose *about*
the exam, bound to no lesson, no audio.
SAT R&W is **not** Prime SAT Math (`tutorial`, `SAT-1…100`, finished) and not the `exam`
mock simulator — questions here are practice, and the key being visible in the page source
is fine.

## Creating digital-SAT mock exams (bulk) — the `exam` app
**Mock 1 shipped 2026-09-21.** `exam` is the timed, scored test simulator (TOPIK II
mocks live there too). A digital-SAT mock is **adaptive**: 147 questions written, 98 seen.
```
RW Module 1  27 Q / 32 min  ──┬─ ≥18 correct ─→ RW M2 upper   27 Q / 32 min
                              └─ <18        ─→ RW M2 lower   27 Q / 32 min
                                    ↓ BREAK 10 min (the only one)
Math Module 1 22 Q / 35 min ──┬─ ≥14 correct ─→ Math M2 upper 22 Q / 35 min
                              └─ <14        ─→ Math M2 lower  22 Q / 35 min
```
Scoring is **400–1600**, not a percentage: `exam/satscore.py` holds two raw→scaled
curves per section, and **the lower route cannot pass ~600**. The score report says that
out loud — it is the most useful thing a pupil learns from a mock.
When the user asks (e.g. "make SAT mock 2"):
1. Read `exam/data/STYLE_GUIDE_SAT_MOCK.md` (§0 the language split, §2 the blueprints,
   §3 what "upper" vs "lower" actually means, §5 the answer gate).
2. Read `exam/data/toc_sat_mocks.txt` (exam numbers, route thresholds, the subject pool
   so no two mocks read alike — never reuse a passage subject).
3. Find where to continue: `Exam.objects.filter(exam_format='sat')`. Mock N is
   `exam_number = 200 + N`; TOPIK owns 96 and 101–110, never collide.
4. Write **six** files, `exam/data/sat<N>_{rw1,rw2_easy,rw2_hard,math1,math2_easy,math2_hard}.py`,
   each repeating `EXAM_META` + `MODULES` unchanged (copy them from the previous file —
   a test asserts the six agree) plus `QUESTIONS`.
5. Load each with `--expect-questions` (27 or 22). **Never omit it** — a file that
   silently loses a question still loads, still scores, and is quietly wrong.
6. Mark the mock `[done]` in the toc, then append the six `python manage.py load_mock ...`
   lines to `temporary.txt` (see Deployment) — automatically, every time.
**Language split (inherited from Prime SAT Math, not negotiable):** every passage, stem
and choice in **English**; every `explanation` in **Uzbek**; `skill` in English (it is
College Board's own domain name). **No Uzbek anywhere inside a module** — not a gloss,
not a hint. A word the pupil does not know is part of the measurement. Numbers the SAT
way: `3.5` and `1,200`.
**⚠️ THE ANSWER GATE (both halves).** A wrong key in a mock is worse than in a lesson —
the pupil changes what they study because of it. Two throwaway scripts in the scratchpad
per mock, per §5 of the guide:
- `verify_sat_mock<N>_math.py` — **recomputes every numeric answer by a different route**
  (brute force over `Fraction`s, never by re-reading your own working), plus sorted
  numeric choice lists, grid-ins parseable and at 18–22, blueprint counts.
  This caught mock 1's Q17: the vertex of (x−3)(x+5) is at x = **−1**, so k = −16, not −12.
- `verify_sat_mock<N>_rw.py` — four choices with exactly one key, every explanation
  quoting the key's **opening words**, no choice letters, passages 25–150 words,
  balanced tags, domains in Bluebook order, **no Cyrillic inside the Uzbek** (that check
  exists because `vergulдан` shipped past a human proof-read).
Then re-read every English stem by eye: **a question a careful reader can defend two
answers to is a bug**, not a hard question.
**Grid-ins** (`answer_type: 'grid'`, ~23% of Math, always questions 18–22) are graded by
`exam/gridin.py`, by **value not string**: 2/3, 4/6, .6666, .6667, .666 and 0.667 all
pass; .67 does not. ⛔ **A comma, a % or a $ is a WRONG answer, never a typo to forgive** —
Prime SAT breaks that habit on purpose, so the mock bites too.
**⛔ Never cite a choice letter in an explanation.** Quote the choice's own opening words
in `<strong>`; the loader refuses a file that does otherwise.
**The engine is shared with TOPIK.** `ExamModule` generalised "section": a TOPIK exam has
three stage-1 modules, an SAT exam has two plus four branches, and one code path serves
both (`exam/views.py`, migration `0006` moved the ten TOPIK mocks across). If you add a
format, add modules — do not fork the views or the templates.
**⚠️ A mock is not a lesson.** No teaching inside a module, ever; the `explanation` is
shown only on the result page. And never reuse a passage or a question from
`tutorial` SAT-1…100 or the `examprep` `sat` track — a mock made of material the pupil
has already met measures their memory, not their reading.

## Creating GMAT Focus mock exams (bulk) — the `exam` app
**Mock 1 shipped 2026-10-03** (user's choice after the GMAT course was complete). Same
engine as the TOPIK and SAT mocks, with a `gmat` format: **three 45-minute sections —
Quant 21, Verbal 23, Data Insights 20 — in the order the TAKER chooses** (a select on the
exam page; `ExamAttempt.section_order`), **one optional 10-minute break** offered after
section 1 and, if skipped, after section 2 (`break_used`; modules carry `break_minutes = 0`),
**five choices** (`load_mock` refuses four), calculator only in DI. Scores 60–90 per section
and 205–805 total from `exam/gmatscore.py` — **always labelled an estimate**: the real test
adapts per question and GMAC publishes no conversion. Result page: `exam_result_gmat.html`
(shares `_score_report_css.html` with the SAT report).
When the user asks (e.g. "make GMAT mock 2"):
1. Read `exam/data/STYLE_GUIDE_GMAT_MOCK.md` and `toc_gmat_mocks.txt` (never reuse a
   subject — the toc lists every passage and setting used).
2. Write `exam/data/gmat<N>_{quant,verbal,di}.py` (exam_number 300 + N), each repeating
   `EXAM_META` + all three `MODULES` unchanged. Never reuse Prime GMAT or examprep material.
3. Three scratchpad gates, copied from `verify_gmat_mock1_{quant,verbal,di}.py`: Quant keys
   recomputed by a second route; DS verdicts from world models (and statements must not
   contradict — mock 1's first DS7 did); tables/charts parsed back out of the HTML and
   measured; every two-part pair tested. Prove each bites, then re-read every stem.
4. ⚠️ **Choices are shown in FILE ORDER** (that is what keeps DS in A–E). Mock 1's first
   Verbal draft put every key at A, and its Quant never had a key at E. Set Verbal key
   positions with `KEY_POS`, spread Quant keys through the distractors; the gates and
   `exam.tests.GmatMockContentTests` refuse a letter that is never the key.
5. `load_mock … --expect-questions=21/23/20`, mark `[done]`, append the three lines to
   `temporary.txt`.

## Creating examprep lessons (bulk) — TOPIK etc.
`examprep` holds detailed, by-skill exam prep (`ExamTrack` → skill → `Topic` (question-type
card, e.g. Reading → "Reklama va e'lonlar (광고)") → `Lesson` → ordered `LessonBlock`s with
rich text + optional inline MCQ). Use this — not `tutorial` — for TOPIK
reading/writing/listening prep. When the user asks (e.g. "make the next 5 TOPIK reading lessons"):
1. Read `examprep/management/commands/STYLE_GUIDE_TOPIK.md` (how to write — section 7 holds
   the user's own TOPIK tips once they share them; their tips override the generic advice).
2. Read the skill's table of contents, e.g. `examprep/management/commands/toc_topik_reading.txt`
   (header gives TRACK, SKILL, AUTHOR; body is the ordered lesson list).
3. Find where to continue: query the DB for the highest existing `order` in that track+skill, e.g.
   `Lesson.objects.filter(track__name='TOPIK', skill='reading').order_by('-order').first()`.
4. Write the next batch into `examprep/management/commands/_lessons_topik_<skill>_<range>.py`
   as a `TRACK = {...}` dict + `TOPIC = {...}` dict + `LESSONS = [...]` list (each lesson
   carries `"topic": TOPIC` and is a list of `blocks`; Korean as Hangul, with inline Uzbek
   per the style guide). The toc's `## TOPIC:` headers say which topic each lesson is in.
5. Import: `python manage.py import_examprep <that file> --author=<AUTHOR from toc>`
   (add `--republish` to overwrite existing ones — it rebuilds each lesson's blocks).
6. Give the `railway run python manage.py import_examprep ...` command for production
   (see Deployment section) — automatically, every time.
Other exams/skills: add a new `toc_<exam>_<skill>.txt` with its own TRACK/SKILL; same workflow.
Note: `exam` (the timed, scored test simulator) is separate — keep mock-test questions there.

## Creating grammar-bank entries (bulk) — TOPIK grammatika jadvali
`examprep`'s `GrammarPoint` is the grammar summary table at `/examprep/<track>/grammar/`
— a filterable, printable, downloadable (xlsx/csv) reference of every grammar pattern,
grouped either by grammatical type (`category`) or by MEANING (`function`), which is what
puts near-synonyms side by side. Each row expands to examples, nuance, common mistakes and
`GrammarSynonym` rows whose notes say how the similar patterns DIFFER; the importer
cross-links those into clickable pairs. This is a **reference**, not lessons — teaching a
pattern in depth still belongs in an `examprep` Lesson.
**Access:** reading the table is open to everyone, but the **print sheet and the
xlsx/csv download are staff-only** (`_require_staff` in `examprep/views.py`; the buttons
are hidden from non-staff). The print sheet is watermarked. Keep this split for any
similar take-away reference added later. When the user asks (e.g. "add the
TOPIK conjunctive adverbs to the grammar table"):
1. Read `examprep/management/commands/STYLE_GUIDE_GRAMMAR.md` (how to write — field
   meanings, the synonym rule, section 12 holds the user's own tips once they share them).
2. Read `examprep/management/commands/toc_topik_grammar.txt` (header gives TRACK, AUTHOR;
   body is the group list with each group's `order` decade and `[done]`/`[next]` status).
3. Find where to continue:
   `GrammarPoint.objects.filter(track__name='TOPIK').order_by('-order').first()`
4. Write `_grammar_topik_<group>.py` as `TRACK = {...}` + `POINTS = [...]` (Korean patterns
   and examples, Uzbek meanings/notes — no English).
5. Import: `python manage.py import_grammar <that file> --author=<AUTHOR from toc>`
   (add `--republish` to overwrite — it rebuilds examples + synonyms and re-resolves every
   cross-link across the whole track).
6. Give the `railway run python manage.py import_grammar ...` command for production
   (see Deployment section) — automatically, every time.
Another exam: add a `toc_<exam>_grammar.txt` with its own TRACK; same workflow.

**IELTS has its own grammar bank** at `/examprep/ielts/grammar/` (116 patterns, 11 groups —
tenses, modals/hedging, clauses, conditionals, passive, articles, prepositions, comparison,
verb patterns, cohesion, advanced). Same models and importer, different wording:
- write with `STYLE_GUIDE_GRAMMAR_IELTS.md` + `toc_ielts_grammar.txt` (NOT the TOPIK ones);
- patterns and examples in **English**, every explanation in **Uzbek**;
- `category` uses the `en_*` values (`en_tense`, `en_clause`…), never TOPIK's;
- `level` 1-6 renders as **Band 5 … Band 7.5+**, not TOPIK levels.
The per-track labels live in `examprep/banklabels.py` — that module decides which choice
values a track shows, what they are called, and the page wording (Band vs TOPIK, root
origin vs Hanja, "English" vs 한국어). **Adding a track means adding a block there, not
forking the models or templates.**

## Creating vocab-bank entries (bulk) — TOPIK lug'at
`examprep`'s `VocabEntry` is the vocabulary table at `/examprep/<track>/vocab/`, sibling of
the grammar bank (same access rules: open to read, **staff-only + watermarked** to print or
download). Its own idea is **root families** (`VocabRoot`) at
`/examprep/<track>/vocab/roots/` — most TOPIK II vocabulary is Sino-Korean, so 출(出) once
gives 출구·출근·출발·출석·제출·수출. Words carry `hanja` + `roots` (M2M), plus
`VocabExample`s and `VocabRelation`s (synonym / antonym / related, cross-linked on import).
When the user asks (e.g. "add the TOPIK adverbs to the vocab table"):
1. Read `examprep/management/commands/STYLE_GUIDE_VOCAB.md` (field meanings, the root rule,
   the "state the DIFFERENCE" rule for relations; section 12 holds the user's own tips).
2. Read `examprep/management/commands/toc_topik_vocab.txt` (header gives TRACK, AUTHOR and
   the **required import order**; body is the group list with `order` decades and status).
3. Find where to continue:
   `VocabEntry.objects.filter(track__name='TOPIK').order_by('-order').first()` and
   `VocabRoot.objects.filter(track__name='TOPIK').values_list('syllable', flat=True)`.
4. Write `_vocab_topik_<group>.py` as `TRACK = {...}` + optional `ROOTS = [...]` + `WORDS = [...]`
   (Korean words and examples, Uzbek meanings — no English).
5. Import: `python manage.py import_vocab <that file> --author=<AUTHOR from toc>`
   (add `--republish` to overwrite — it rebuilds examples, root links and relations).
   ⚠️ **Each root is defined in exactly one file, and files must be imported in the toc's
   order** — `import_vocab` errors out on a root it cannot find rather than silently
   dropping the word from its family. Never copy a root definition into a second file.
6. Give the `railway run python manage.py import_vocab ...` commands **in that same order**
   for production (see Deployment section) — automatically, every time.

**IELTS has its own vocab bank** at `/examprep/ielts/vocab/` (167 words, 31 root families,
7 groups). The root-family idea carries over from Hanja to **Latin/Greek roots**: `spect`
once gives inspect · spectator · perspective · prospect. Same models and importer:
- write with `STYLE_GUIDE_VOCAB_IELTS.md` + `toc_ielts_vocab.txt` (NOT the TOPIK ones),
  and follow that toc's import order — roots files 1-3 before the thematic files 4-7;
- words and examples in **English**, meanings and notes in **Uzbek**;
- `syllable` holds the root (`spect`, `re-`, `-ion`), `hanja` holds the **origin**
  (`specere (lat.) — qaramoq`) on roots and the **build** (`in- + spect`) on words;
- prefixes and suffixes count as roots on this track;
- `topic` adds `academic` and `data` (Task 1 trend language); `level` renders as a Band.
Each data file ends with a loop stamping its `order` decade onto `WORDS` — keep it, and
give a new file an unused decade.

## Creating Corner stories (bulk)
`corner` is the reading library at `/corner/` (`Subject` → `Collection` → `Story`, plus
`WritingTemplate` files uploaded via admin). Writing drills are **not** here — they live in
`examprep`; see the writing-drills section below. Story vocabulary is marked inline as
`<span class="cn-word" data-tr="uzbekcha tarjima">한국어</span>` — tappable highlights and
the end-of-story flashcards are auto-generated from those spans on save.
When the user asks (e.g. "make the next 5 Keimyung stories"):
1. Read `corner/management/commands/STYLE_GUIDE_CORNER.md` (how to write — section 6 holds
   the user's own tips once they share them; their tips override the generic advice).
2. Read the collection's table of contents, e.g. `corner/management/commands/toc_keimyung_korean.txt`
   (header gives SUBJECT, COLLECTION, AUTHOR; body is the ordered story list).
3. Find where to continue: query the DB for the highest existing `order` in that collection, e.g.
   `Story.objects.filter(collection__title='Keimyung Korean Readings').order_by('-order').first()`.
4. Write the next batch into `corner/management/commands/_stories_<collection>_<range>.py`
   as `SUBJECT = {...}` + `COLLECTION = {...}` dicts + a `STORIES = [...]` list
   (story text in the target language, translations/summaries in Uzbek per the style guide).
5. Import: `python manage.py import_corner <that file> --author=<AUTHOR from toc>`
   (add `--republish` to overwrite existing ones — it rebuilds each story's word list).
6. Give the `railway run python manage.py import_corner ...` command for production (and
   the matching `import_corner_audio` one if audio was generated too) — see Deployment
   section — automatically, every time.
Other collections: add a new `toc_<collection>.txt` with its own SUBJECT/COLLECTION; same workflow.

## Creating exam-prep writing drills (bulk) — TOPIK 쓰기 53 etc.
`examprep`'s `WritingDrill` is the interactive exam-writing trainer at
`/examprep/<track>/drills/` (exam question + HTML/SVG chart → fill-in scaffold with
`wp-blank` gaps → model answer reveal → auto flashcards from `cn-word` spans). It lives
under the exam track it belongs to — TOPIK drills at `/examprep/topik/drills/`, IELTS at
`/examprep/ielts/drills/`. (Moved out of `corner` in July 2026: Corner is the reading
library. Old `/corner/writing/...` URLs 301-redirect here.) When the user asks (e.g. "make
the next 5 TOPIK 53 writing drills"):
1. Read `examprep/management/commands/STYLE_GUIDE_WRITING.md` (how to write — chart markup,
   blank/expression conventions; section 8 holds the user's own tips once they share them).
2. Read the question type's toc, e.g. `examprep/management/commands/toc_topik_writing_53.txt`
   (header gives TRACK, QTYPE, AUTHOR; body is the ordered drill list).
3. Find where to continue: query the DB for the highest existing `order`, e.g.
   `WritingDrill.objects.filter(qtype='53').order_by('-order').first()`.
4. Write the next batch into `examprep/management/commands/_writing_<exam><qtype>_<range>.py`
   as `TRACK = {...}` + `PRACTICES = [...]` (Korean exam text, Uzbek translations/tips).
   `TRACK` is the ExamTrack (matched by name, e.g. "TOPIK") — not a Corner subject.
5. Import: `python manage.py import_writing <that file> --author=<AUTHOR from toc>`
   (add `--republish` to overwrite existing ones — it rebuilds each drill's word list).
6. Give the `railway run python manage.py import_writing ...` command for production
   (see Deployment section) — automatically, every time.
Question types 51/52/54: add a new `toc_topik_writing_<qtype>.txt`; same workflow.
Adding drills for another exam: add its `qtype` codes to `QTYPE_CHOICES` in
`examprep/models.py` (IELTS `t1`/`t2` are already there) and point `TRACK` at that exam.

## The Telegram channel (`telegrambot/`) — outbound-only bot
`telegrambot` posts site content to the Telegram channel **@powertyuz** through the bot
**@PowertyuzBot**. It is **outbound only**: no webhook, no public endpoint, nothing stored
about who reads the channel. Read `telegrambot/README.md` before touching it.
- **Daily 22:00 Tashkent (`0 17 * * *`, Railway cron is UTC)** — **one `PracticeQuestion`
  per subject** as native quiz polls (Ingliz tili, Koreys tili, Matematika, Rus tili,
  Matematika (SAT)), 3s apart. Never repeats (`TelegramPost`); the guard is per subject
  per day, so a re-run sends only what is missing.
- ⛔ **Never post from the local database.** `DATABASES` silently falls back to sqlite
  without `DATABASE_URL`, and posts built from dev rows carry dev ids in every link —
  this shipped once (2026-09-02). `api.refuse_local_database()` blocks it; use
  `--dry-run` to preview locally.
- **Weekly** — the Logic Arena puzzle when it opens and its answer when it reveals.
- **Monthly** — study-abroad deadlines (`post_abroad_deadlines`, run inside `telegram_daily`):
  a digest on the first run of each month, and a "⏰ N kun qoldi" reminder 7 days before each
  confirmed open deadline. Estimates never count down; stale facts are never posted.
- The channel is **Uzbek only**; only the material (an English sentence, a Korean line) is not.
- Always `--dry-run` before sending: `python manage.py post_daily_quiz --dry-run`.
  `telegram_ping` checks the token; `telegram_daily` is what Railway cron runs.
- **`SITE_URL` must be set in Railway** — a cron command has no request to build links from,
  so if it is wrong every button in every post is dead.
- The cron is its **own Railway service**, confusingly named **`primepoint`** (the web
  server is `web`). It does **not** inherit the web service's variables — `DATABASE_URL`,
  `TELEGRAM_BOT_TOKEN` and `SITE_URL` must be set on it too.
- ⚠️ **Every service starts through `start.sh`, which branches on the `ROLE` variable**
  (`ROLE=cron` on the cron service → `telegram_daily`; unset on `web` → migrate + serve).
  The repo can name only one start command (the toml did; now the Procfile does), so a cron service on the default config starts **gunicorn** and sits there as
  a second web server, posting nothing and never exiting — which also swallows the next
  day's trigger. That silenced the channel from 2026-09-02 to 2026-09-07. Never set
  `ROLE=cron` on `web`. The schedule stays in the dashboard (`0 3 * * *` = 08:00 Tashkent).
- ✅ **`railway.toml` was deleted 2026-11-28** (Railway stopped reading config-as-code
  2026-12-01). The `Procfile` is now `web: bash start.sh` — Nixpacks' fallback for both
  services — and `start.sh` runs `collectstatic` itself (it used to be the toml's build
  command). Each service's dashboard Custom Start Command should also be `bash start.sh`.
- Railway's **private network is not up when a cron container starts**, so `telegram_daily`
  waits for the DB before working; otherwise it dies on `postgres.railway.internal`.
- ⛔ Never add user tracking / account linking to this bot without being asked: the user
  chose outbound-only deliberately (2026-09-02).

## The hand-out kit (`prime/kit.py`) — printable business card + flyer
The pieces a teacher prints and carries into an educational centre. Three public
pages, open to everyone on purpose (a staff gate would defeat the point — we *want*
these walking off the site):
- `/kit/card/` — the business card, **90 × 50 mm**, front and back at true size;
- `/kit/card/sheet/` (`?side=front|back`) — **ten cards on one A4** with cut guides;
- `/kit/flyer/` — the **A4 two-page flyer** for centres.
There is no PDF library: like every other print sheet on the site, the page *is* the
document and the visitor presses Ctrl+P → "Save as PDF" (A4, margins **None**,
"Background graphics" **on** — the toolbar says so).
**Where things live.** Words: `prime/kit.py` (`COPY['uz']` / `COPY['en']`). Paper:
`templates/kit/*`. Ink: the `kt-*` kit in `static/css/kit.css` — standalone, it does
**not** sit on `style.css`, because a marketing piece must not inherit the app
chrome. Numbers: `prime.views._platform_stats()`, the same live counts the About
page prints, so a flyer and the site can never disagree.
**⛔ NO PARTNER LOGOS ON THE FLYER** (user's decision 2026-09-18) — the state-agency
wall lives on the About page and nowhere else; page two closes on a three-question
**Savol-javob** strip instead. And **only claim what a centre can actually do**: the
lesson print sheets and the A5 books are `is_staff`-gated (`prime/printing.py`), so a
master who signs up cannot print them — the flyer promises the **mock exams** (open,
11 of them, TOPIK II with audio) and offers printed copies on request instead.
**⛔ NOTHING ON THESE PIECES MENTIONS THE PRICE** (user's decision 2026-09-18). No
"bepul", no "100% free", no "costs nothing" — not on the card, not in the flyer's
stat band, not in the closing note (which is "Nega buni qurdik?", not "Nega bepul?").
Free makes a centre director suspicious; a shorter working day makes them curious.
The site's own older copy (the About stat bar, "Join Free") is a separate question
and was left alone. The **slogan on these pieces** is
«Kuchli fikrlar chegaralarni kengaytiradi» — the card sets it `nowrap` at a size
measured against the left column (48.9 mm), so a longer slogan does not wrap, it
slides under the QR silently. Measure it.
**The copy is bilingual data, not `{% trans %}`** — the Logic Arena's call: a
headline is content, not interface. `?lang=en|uz` switches the *piece* and is
deliberately independent of the visitor's own EN/UZ switch (the card is for the
centre director, not for the person at the keyboard). Default is **Uzbek**.
Only the About page's section around them is gettext.
**⚠️ THE PAPER GATE.** Both failure modes here are silent and expensive — a
hundred cards come off the printer wrong. Measure, do not eyeball:
- **Page one of the flyer must be ≤ 297 mm.** It shipped at 317 mm once, which
  prints as three pages. Check with `document.querySelector('.kt-flyer').scrollHeight`.
- **The card back has a 50 mm budget and clips.** At 52.9 mm the navy contact bar
  was cut in half and nothing warned. Every millimetre in `.kt-card--back` is spent
  against that budget.
- The real check is `--headless --print-to-pdf` in Chrome, then look at the pages:
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless
  --no-pdf-header-footer --print-to-pdf=out.pdf --virtual-time-budget=8000 <url>`.
  The card sheet must be **1** page, the flyer exactly **2**.
**The QR codes are committed files, not runtime work** — `static/images/qr/*.svg|png`,
regenerated by `python manage.py gen_qr` (dev-only, `pip install segno`, like
`gen_icons`). Error correction **H**, a white quiet zone, and **no logo in the
middle**. They point at `https://www.powerty.uz/` — **with the www**: the apex has no
HTTPS certificate and a printed QR cannot be corrected afterwards. Scan a new code
with a real phone before printing anything.
The About page previews both pieces in an iframe using `?bare=1` (no toolbar, no
stage), which is why the three views carry `@xframe_options_sameorigin` — the
project default is `X-Frame-Options: DENY`. A live preview beats a screenshot that
goes stale the moment a lesson is added.
Tests: `prime/tests.py` — the two languages' key sets must match, the QR files must
exist, the sheet must hold ten cards, the pages must stay public.

## Social accounts (`prime/social.py`)
Telegram `@Albetta` (contact) + channel `@powertyuz`, Instagram `@powerty.uz`, YouTube
`@powertyuz`, e-mail `powertyuz@gmail.com` live in **one** registry, `prime/social.py`,
exposed to every template by `prime.context_processors.social` and rendered by
`templates/includes/social_links.html` (`style="compact"` = icon row, default = full cards).
Change a handle there and the sidebar, About, Help and the schema.org `sameAs` block all
follow. Never hard-code a handle in a template.

## Making videos (`storyvideo/`) — Shorts/Reels animatics
`storyvideo/` is a plain Python package at the repo root (**not** a Django app, never
imported by Django, costs production nothing). It turns a Corner reading into a
1080x1920 animatic with TTS narration and a synthesised sound layer.
⚠️ Always `cd storyvideo && python3 cli.py …` — `python -m storyvideo` is broken.
- **`storyvideo/SERIES.md`** — ⚠️ **READ THIS FIRST when making any video.** The
  series («Tutilgan xato», «Nega shunday?»), the subject accent registry
  (`Video(subject=...)`), the `cover()` contract (frame 0 IS the thumbnail), the echo
  policy, the sound level, the inventory, and the Instagram posting policy. It holds the
  decisions that are invisible in any single spec: ⛔ **no viral meme GIFs** (reactions go
  INSIDE a scene, never as a new scene), **never give a subject its own background** (change
  the accent, keep the paper), and **`--sfx-gain` default is 1.5**.
- **`storyvideo/README.md`** — the renderer, the `seek(t)` contract, the **four** lint
  gates, the maths/history beat vocabulary.
- **`storyvideo/STYLE_GUIDE_KOREAN_VIDEO.md`** — read this before writing ANY language
  video (Korean now, English later): the full loop, the language beats, the three
  narration rules (never send Hangul; hanja and lone jamo are refused; digits become
  words), the native-Korean `echo` beat, and the two fault classes `cli.py check` tells
  apart. Its checklist is the definition of done.
- **`cli.py check <slug> --audio …` before EVERY render** — one second against six
  minutes. It has already caught two recordings that would have shipped broken.
- ⚠️ **Before touching the shared kit (`stage.css`, `primitives.py`), lint the WHOLE
  catalogue.** A one-line `min-width:0` fixed ko08 and silently broke mo01.
- ⚠️ **`korean.py` had no ㅅ-palatalisation rule until 2026-09-13** — 시 came out `si`, not
  `shi`, and all fifteen self-tests were green because not one contained 시. The user's ear
  caught it. 26 cases now. **When you add a sound rule, first write the case that fails
  without it.**
Source shelves: "Prime Math Readings" + "Matematika olami" (maths),
**"Koreya olami"** (`toc_koreya_olami.txt`, Uzbek prose about Korean — the language is
the material, each word a `cn-word` span, ⛔ no audio). Those import through
`import_corner`, so they DO need a `railway run` line; the videos themselves do not.

## Flow Studio (`flowstudio/`) — daily AI-video packages to Telegram
Started **2026-10-03**. A cloud Claude routine (claude.ai/code/routines, daily 08:00 Tashkent =
`0 3 * * *` UTC, Opus) reads `flowstudio/GUIDE.md`, writes one Google Flow production package
(R1… reference images for Nano Banana, then per-scene Flow mode + Veo prompt with the
characters' Uzbek lines inside it; short Uzbek, no facts/explanations sent) as JSON, gates it with `python3 flowstudio/send.py <json> --check`, and
sends it to the private Telegram channel «Creative» through a **separate** bot (`FLOW_BOT_TOKEN` / `FLOW_CHAT_ID`,
set in the cloud environment, never in the repo) — **not** @PowertyuzBot, which stays the
channel's outbound-only bot. History lives on the branch `claude/flowstudio-log`
(`sent.tsv` + `packages/`), never on `main`. Not a Django app. `flowstudio/example.json` is the
quality reference (the Amudaryo episode). Facts come only from repo files (§3 of the guide).
**Two packages a day since 2026-10-04**, one per brother — `"for": "Inom"` then `"Jonibek"`
(the gate refuses any other name), different series; each opens «👤 <name> uchun» with `#Inom`/`#Jonibek`
and ends «✅ … 👍 bosing» — the 👍 reaction is the "done" mark (no buttons: the bot is send-only).
**⛔ No language videos since 2026-10-05** — the channel is logic, maths, science and Corner stories
told in Uzbek (Mantiq maydoni · Bobolar sirri · Buyuk kashfiyot · Nega shunday? · Hayotdagi
matematika · Hayot hikoyasi · Special). Mixing in Korean lessons loses retention. The pools are
Logic Arena + Matematika olami + Wonders + Life Stories — new puzzles/stories there feed the videos.
**«Sonlar imperiyasi» (2026-10-05)** — the user's own number-system fairy tale (`Zero gravity.docx`)
as a comic SERIES: bible `flowstudio/series/sonlar_imperiyasi.md` (two laws: mathematically true
AND funny — the joke is the maths), 10 Corner episodes (`_stories_sonlar_imperiyasi_01_05/06_10.py`,
shelf «Sonlar imperiyasi», all published at once, no audio) and a weekly Saturday Flow episode
`"for": "Birga"` (GUIDE §2b) with a FIXED cast (`sonlar_imperiyasi_cast.json`, refs reused with
`"saved": true`). Episode 1's package is pre-written (`sonlar_imperiyasi_ep01.json`). Season 2 = i.
