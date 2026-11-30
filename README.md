# eit-screening

Prototype that assists with pre-screening applications to the MEST AI Startup
Program.

This version contains eleven components:

- **import**: reads an application exported as PDF from SurveyMonkey Apply and
  turns it into structured data;
- **synthetic application generator**: produces applications in the same
  format, with deliberately planted anomalies, to test the system without real
  personal data;
- **eligibility checks**: age, citizenship and answers to the eligibility
  questions, reported as findings for the reviewer;
- **assessment matching**: links each row of the test platform export to the
  right application and flags tests that are missing, late or too fast;
- **attachments and videos**: reads CVs and certificates (including OCR) and
  transcribes videos, with a timestamp for each segment;
- **anonymization**: produces, for each application, the text sent to the
  language model, free of personal data, under a random pseudonym;
- **indexing**: splits anonymized applications into passages and stores them
  in Qdrant with their bge-m3 embeddings;
- **search**: dense and lexical search within one candidate's application, RRF
  fusion and re-ranking, measured on a set of questions with known answers;
- **verdict**: a score, a reason and a verified quote per criterion, and a
  decision proposed by an explicit rule;
- **API and interface**: applications table, application view with evidence,
  validation or change by the reviewer;
- **evaluation**: a single export of all measurements.

## Installation

Python 3.11 or later, with FFmpeg installed on the machine.

```bash
pip install -e ".[dev]" --extra-index-url https://download.pytorch.org/whl/cpu
```

The extra index installs the CPU build of PyTorch (required by Docling).
Without it, pip installs the CUDA build, which weighs several gigabytes. The
Docling, RapidOCR and Whisper models are downloaded on first use and then
cached.

## Importing an application

```bash
eit-import path/to/application.pdf -o dossier.json
```

The JSON file contains the identity, the eligibility answers, education,
experience, the five free-text answers, uploaded files, references and the text
of the attachments. Attachments without text (a scanned certificate, for
example) are marked `needs_ocr`.

From Python:

```python
from eit_screening.ingestion.smapply_pdf import parse_application

dossier = parse_application("application.pdf")
print(dossier.personal.country_of_citizenship, len(dossier.essays))
```

The importer does not rely on the wording of the questions to find the answers:
it uses the layout of the export (answer in a grey box, label above it). If
MEST changes its form, every question is still read and kept in `items`; those
the module cannot classify are reported in `warnings`.

## Checking eligibility

```bash
eit-eligibility data/fictifs/dossiers --scenarios data/fictifs/scenarios.csv -o data/resultats/eligibilite.json
```

For each application, the module computes the age at the reference date,
checks that the citizenship belongs to the eligible region, checks the
graduation year and records every "No" answer to the eligibility questions. The
rules follow the 2027 evaluation guide (aged 21 to 35 on 1 January 2027, West
or East Africa, graduation before 2028). It produces **findings**, never a
rejection: each finding has a code, a severity (`alert` or `to_check`), a
message and the application answers that support it, quoted verbatim.

| Code | Severity | Case |
|---|---|---|
| `age_out_of_range` | alert | Age outside the range |
| `age_borderline` | to_check | Borderline age flagged by the 2027 guide (20 at submission, 35) |
| `age_unknown` | to_check | Date of birth missing or unreadable |
| `graduation_after_cutoff` | alert | Graduation in 2028 or later |
| `graduation_review` | to_check | Graduation in 2027: month to be reviewed |
| `citizenship_outside_region` | alert, or to_check if dual citizenship | Citizenship outside the region |
| `citizenship_unknown` | to_check | Citizenship missing or unreadable |
| `eligibility_answer_no` | alert | "No" answer to an eligibility question |
| `eligibility_answer_unreadable` | to_check | Answer missing or unreadable |
| `eligibility_answers_missing` | to_check | No eligibility answers in the application |

The parameters are in `src/eit_screening/screening/eligibility.toml` (values
from the 2027 guide, assumptions marked). To try other rules (those of the 2026
form, for example), copy this file, edit it and pass it with `--config`. The
`--scenarios` option compares the findings with the anomalies planted in the
synthetic applications.

## Linking the assessment export

```bash
eit-assessment data/fictifs/dossiers data/fictifs/assessment_results.csv --scenarios data/fictifs/scenarios.csv -o data/resultats/appariement.json
```

Each row of the export is linked to an application by email address, then by
swapped first and last names, then by a similar name (case- and
accent-insensitive, adjustable threshold). A row that could belong to two
applications is linked to neither: the module refuses to guess.

| Code | Severity | Case |
|---|---|---|
| `assessment_not_found` | alert | No row in the export for this application |
| `assessment_late` | alert | Test completed after the deadline (deadline day included) |
| `assessment_too_fast` | to_check | Duration below the threshold; the score is quoted |
| `assessment_match_ambiguous` | to_check | A row could be this candidate's or someone else's |
| `assessment_multiple_results` | to_check | Several rows for this application |
| `assessment_date_unreadable`, `assessment_duration_unreadable` | to_check | Cell missing or unreadable |

The parameters are in `src/eit_screening/screening/assessment.toml`: column
names, value formats, deadline, minimum duration, name similarity threshold.
When MEST provides a real bulk export, only this file should need to change.

An individual ClassMarker result sheet from the 2027 cohort was observed on
22 November 2026. It establishes the **value formats**, which the module now
reads as they are:

| Field | Actual format |
|---|---|
| Score | `Points: 46 / 50` and `92%`; the percentage is derived from the points if its column is missing |
| Duration | `00:38:06` (`hh:mm:ss`); `mm:ss` and a number of minutes are still accepted |
| Dates | `Tue 21 Jul '26 5:52pm` (`datetime_format = "classmarker"`), parsed independently of the machine's locale |
| Test | 50 one-point questions in four categories (`[test]` in `assessment.toml`) |

The **column names** of the bulk export (ClassMarker, Results → Download) are
still unknown: those of the file produced by `eit-generate` serve as defaults.
A missing column is declared with an empty string.

## Reading attachments and transcribing videos

```bash
eit-media data/fictifs/dossiers -o data/resultats/extraction.json
```

For each application, the module writes `extraction.json` next to the PDF:

- **attachments**: the pages appended after the form (CV, certificates) are
  read by Docling. Scanned pages go through OCR (RapidOCR by default, Tesseract
  as an option). Each page keeps its number and the origin of its text
  (`docling` or `ocr`);
- **videos**: FFmpeg extracts the audio and faster-whisper transcribes it on
  the CPU. Each segment keeps its start, its end and Whisper's confidence
  values.

The export only contains protected links to the videos: the module does not
download them. It looks for the video next to the PDF, named
`personal_statement.mp4` or `assessment_reflection.mp4` (other extensions are
allowed in `media.toml`). Failing that, it reads the written transcript
(`personal_statement.txt`), as for the synthetic applications; its segments
then have no timestamps.

`eit-anonymize` reads `extraction.json` if it exists. Text produced by OCR or
speech recognition goes through one extra layer: a word that resembles a name
from the application ("Mensa" for "Mensah") is masked, because a misread name
escapes exact matching.

The parameters are in `src/eit_screening/media/media.toml`.

## Anonymizing applications

```bash
eit-anonymize data/fictifs/dossiers -o data/anonymises --table ~/.local/share/eit-screening/pseudonymes-fictifs-2027.json
```

For each application, the module gathers the text relevant to the evaluation
(free-text answers, transcripts, attachments, education, experience, file
names) and masks personal data in four layers:

1. the identifiers the application itself provides, for the candidate and for
   third parties (sponsor, references): name, each word of the name, emails,
   phone numbers, links;
2. any other email address, phone number or link;
3. countries, cities, nationalities and local languages, so that the model
   cannot infer the candidate's nationality;
4. person names and places not known from the application, detected by
   Presidio and spaCy.

The candidate becomes `[CANDIDAT]`, third parties `[PERSONNE_1]`,
`[PERSONNE_2]`…, places `[PAYS]`, `[VILLE]`, `[NATIONALITÉ]`, `[LANGUE]` or
`[LIEU]` (these markers stay in French in the data; the interface displays them
in English: `[COUNTRY]`…). Names of institutions and employers declared in the
application are kept as they are ("University of Ghana"): they describe the
candidate's background, but sometimes hint at the country. Gender, age and
citizenship are kept as metadata, alongside the text.

Each application is written under a random pseudonym (`C-1A2B3C4D.json`),
without its application number. The mapping table is written separately, with
read permission restricted to the user; the module refuses to place it in the
output directory. Running the anonymization again keeps the same pseudonyms.

The parameters are in `src/eit_screening/privacy/anonymize.toml`. The spaCy
model `en_core_web_md` (MIT licence, about 55 MB) is installed with the
project.

## Indexing passages

```bash
docker compose up -d qdrant
eit-index data/anonymises --qdrant-url http://127.0.0.1:6333 -o data/resultats/indexation.json
```

The module reads the anonymized applications and splits them into passages of
at most 120 words. Each passage keeps its provenance: section, question, page,
timestamp and exact position in the anonymized text. Timestamped video
segments are grouped together. Each passage gets a dense vector and lexical
weights computed by bge-m3 (about 2.3 GB, downloaded on first use), and is then
stored in Qdrant under the candidate's pseudonym. The command then checks that
every passage read back from Qdrant points exactly to its text.

Qdrant runs in Docker (`docker-compose.yml`, port open on the local machine
only, data in `data/qdrant`). The container restarts with the machine;
`docker compose down` stops it. The files in `data/qdrant` belong to root
(created by the container): to delete them, use `sudo` or
`docker run --rm -v "$PWD/data:/d" busybox rm -rf /d/qdrant`. Without
`--qdrant-url`, the database is local and serverless (`data/qdrant-local`). The
parameters are in `src/eit_screening/search/search.toml`.

## Searching an application

```bash
eit-search C-1A2B3C4D --qdrant-url http://127.0.0.1:6333
eit-search-eval --qdrant-url http://127.0.0.1:6333 -o data/resultats/recherche.json
```

`eit-search` runs, within one candidate's application, one query per criterion
of the grid (`src/eit_screening/grille.toml`) and shows the passages found with
their provenance. Each query goes through a dense search and a lexical search
restricted to the candidate's pseudonym, fused by Qdrant (RRF), then through
bge-reranker-v2-m3 re-ranking (about 2.3 GB, downloaded on first use).

`eit-search-eval` measures four pipelines (dense, lexical, hybrid, hybrid with
re-ranking) on a set of questions whose relevant passages follow from the
structure of the application (`search/questions.toml`). On the reference
cohort, dense search alone performs best; re-ranking makes the result worse
(see `docs/feuille-de-route.md`, step 6).

## Proposing a decision

```bash
eit-verdict data/anonymises --qdrant-url http://127.0.0.1:6333 --table ~/.local/share/eit-screening/pseudonymes-fictifs-2027.json
```

For each anonymized application, the module retrieves the passages for each
criterion of the grid, then asks the language model, for each criterion, for a
score, a reason and a quote copied word for word. The model also says whether
the free-text answers are generic. The output is constrained by a JSON schema
and validated; a non-conforming answer is requested again.

The code then checks every quote: if it is not found word for word in the
application, it is marked "not found" and does not count as evidence. The
proposed decision comes from an explicit rule (`verdict/verdict.toml`) that
combines the scores, the eligibility and assessment findings (steps 1 and 2)
and the quotes. 2027 guide: three decisions (`Interview Invitation`,
`Interview Reject`, `Waitlist`) and a separate boolean,
`request_further_review`. A finding that excludes the candidate under the guide
leads to a proposed `Interview Reject`; a flagged finding, a Concern or a quote
not found requests further review. Every call is logged
(`<pseudonym>.appel.json`: messages sent, passages, raw responses).

The client speaks the OpenAI-compatible protocol. By default, it targets Ollama
on the local machine (`llama3.2`, standing in for the hosted model planned in
the scoping document): no text leaves the machine. For a hosted provider,
change `base_url` and `model` and put the key in the `EIT_LLM_API_KEY`
variable. Only anonymized text is sent: no gender, age, citizenship or
application number.

`--dossier-entier` runs the comparison variant without retrieval (the whole
application in the prompt).

`eit-verdict-recalcul` recomputes the findings, the Concerns raised by the
checks and the proposed decision from existing verdicts, without calling the
model again: useful after a change to the checks, the decision rule or the
displayed texts.

## API and interface

```bash
docker compose up -d postgres
eit-api-load --verdicts data/verdicts --anonymises data/anonymises
eit-api                                   # http://127.0.0.1:8000/docs
cd ui && pnpm install && pnpm dev --port 3100   # http://localhost:3100
```

The API (FastAPI, PostgreSQL) serves the list of applications and the detail of
an application, and records the reviewer's decision: accept the proposed
decision, or change it with a mandatory comment. Each decision keeps the
reviewer, the date, and the proposed and final decision and review request; the
log is never rewritten. There is no authentication in the prototype: the
reviewer enters their name.

The interface (Next.js, TypeScript, Tailwind CSS, shadcn/ui) is in English, as
are the API messages and the displayed texts: it is meant for MEST's
reviewers. It has two screens, plus the decision log (`/decisions`):

- **applications table**, sortable (total, alerts, Concerns, age) and
  filterable (verdict, status, gender);
- **application view**: verdict, applied rule, findings and reasons on the
  left; anonymized application on the right, with verified quotes highlighted;
  buttons to accept or change the decision, and decision history.

The **Test session** button in the sidebar opens a guided tour of the test
session: at each step, the reviewer performs the described action and says
whether the expected result happened. At the end, their answers and feedback
are saved in the `tour_feedback` table (`GET /api/feedback` to read them).

### Hosted database (Supabase), synthetic data only

The database address is set with `EIT_DATABASE_URL`; the format given by
Supabase (`postgresql://…`) is accepted as is. Keep this address, which
contains the password, out of the repository, for example in
`~/.config/eit-screening/supabase.env`:

```bash
export EIT_DATABASE_URL='postgresql://postgres.<project>:<password>@<pooler host>:5432/postgres'
```

```bash
. ~/.config/eit-screening/supabase.env && eit-api-load --donnees-fictives
. ~/.config/eit-screening/supabase.env && eit-api
```

Without `--donnees-fictives`, loading into a non-local database is refused:
real applications do not leave the machine.

### Deploying on Vercel (synthetic data only)

`vercel.json` declares a single Vercel project with two services, served under
the same address: the interface (`ui/`, Next.js) and the API
(`src/vercel_app.py`, FastAPI), which receives the `/api/*` paths. The API only
installs `src/requirements.txt` (about 70 MB, under the 500 MB limit for a
Python function); `.vercelignore` keeps `data/` and local environments out of
the upload.

Environment variables of the Vercel project, entered by the person in charge:

| Variable | Value |
|---|---|
| `EIT_DATABASE_URL` | Supabase pooler address in **transaction** mode (port 6543), password included |
| `EIT_ACCESS_CODE` | Access code given to testers; without it, anyone with the link can record decisions |

Set the functions region to Dublin (`dub1`), next to the Supabase database
(`eu-west-1`). On Vercel, the interface calls the API with a relative path;
locally, `NEXT_PUBLIC_API_URL` keeps the address `http://127.0.0.1:8000`. The
access code is asked once per browser; it does not replace the reviewer's
name, which signs the decisions.

### Live platform

Online since 24 November 2026, for test sessions with MEST's recruitment team:

| | |
|---|---|
| Address | https://eit-screening.vercel.app |
| Hosting | Vercel, free plan (Hobby); API functions in Dublin (`dub1`) |
| Database | Supabase, project `eit-screening`, region `eu-west-1` (Ireland), free plan |
| Data | The 40 synthetic applications of the 2027 cohort (`eit-api-load --donnees-fictives`) |
| Deployment | Automatic on every push to `main`, the repository's default branch |

Per-deployment addresses (`eit-screening-<id>-….vercel.app`) are protected by
Vercel login; testers only use the main address and the access code.

To work locally on the same database, run the API with the pooler address in
session mode (port 5432), kept out of the repository:

```bash
. ~/.config/eit-screening/supabase.env && eit-api
```

Decisions and guided-tour feedback recorded online stay in Supabase: read them
in the Supabase table editor, or through `GET /api/feedback` with the
`X-Access-Code` header. Decisions made during a test session count towards the
log's alignment figure; decide before the thesis's measured sessions whether to
keep them or start from an empty database (no command clears the log yet).

## Evaluating

```bash
eit-evaluate --table ~/.local/share/eit-screening/pseudonymes-fictifs-2027.json
```

Gathers the measurements from every step into
`data/resultats/evaluation.json` (date, code version, models, seed) and
compares the findings with the anomalies in `scenarios.csv`. Measurements that
require reviewers (alignment, inter-rater agreement, time, SUS) are listed as
not measured.

## Generating synthetic applications

```bash
eit-generate -n 40 --graine 2026 -o data/fictifs
```

The same seed (`--graine`) always yields the same cohort.

| File | Content |
|---|---|
| `dossiers/<number>/application.pdf` | Application in the export format |
| `dossiers/<number>/reference.json` | Exact data used to build the PDF |
| `dossiers/<number>/personal_statement.txt` | Transcript of the personal statement video |
| `dossiers/<number>/assessment_reflection.txt` | Transcript of the reflection video |
| `dossiers/<number>/pieces_jointes.json` | Expected text of each certificate, to measure OCR |
| `assessment_results.csv` | Test platform export |
| `scenarios.csv` | Tier and anomaly of each application, address of its row in the test export (`email_test`) |

### Tiers and anomalies

Each application has a tier (`fort`, `moyen`, `faible`: strong, average, weak)
that sets the quality of the answers, of the background and of the test score.
Forty percent of the applications also carry an anomaly:

| Code | Anomaly |
|---|---|
| `assessment_name_swapped` | First and last names swapped in the test export, with a different email address |
| `assessment_not_found` | No test result |
| `assessment_late` | Test submitted after the deadline (21 or 22 July 2026) |
| `assessment_too_fast` | Test completed in an abnormally short time with a high score |
| `generic_ai_answers` | Generic free-text answers, without any personal fact |
| `age_out_of_range` | Date of birth outside the range, despite a "Yes" answer |
| `age_borderline` | 20 at submission and 21 on 1 January 2027, or 35 on 1 January 2027 |
| `citizenship_outside_region` | Citizenship outside West and East Africa, despite a "Yes" answer |
| `graduation_after_cutoff` | Graduation in 2028 |
| `graduation_review` | Graduation in 2027 |
| `missing_resume` | No CV provided |
| `poor_audio` | Personal statement video almost inaudible |

`scenarios.csv` states what the system must find. It does not replace a
reviewer's score: it only describes what was built.

## Tests

```bash
pytest
```

The tests generate 40 applications, read them back with the import module and
check that every field read back is identical to the reference.

The step 4 tests load real models: Docling on one application, and Whisper
"small" (about 460 MB, downloaded on first run) on a short video whose voice is
synthesized by FFmpeg. They require an FFmpeg build with the `flite` filter
(the Ubuntu package has it). The step 5 tests load bge-m3, those of step 6 the
re-ranker. Total duration: about 3 minutes, 4.4 GB of memory at most. Do not
run anything heavy alongside.

Leak check over the whole anonymized cohort (code independent of the
anonymization module):

```bash
eit-leak-check data/fictifs/dossiers data/anonymises --table ~/.local/share/eit-screening/pseudonymes-fictifs-2027.json
```

The importer was also checked on a real application from the 2026 cohort: 73
questions read, no warnings. That application is not in the repository.

## Assumptions to confirm with MEST

- **Bulk export columns.** The value formats are known (2027 ClassMarker sheet
  observed); the column names of the bulk export are not. Those of
  `assessment_results.csv` remain a guess.
- **Test deadline.** 2027 guide: 20 July at 23:59 GMT; the year (2026) and the
  time zone of the export dates (GMT) are assumptions (`assessment.toml`). The
  observed sheet, completed on 21 July at 17:52, confirms that the platform
  accepts submissions after the deadline.
- **Expected test duration.** The 70 minutes come from the 2026 TestGorilla
  test and have no basis for ClassMarker; the "too fast" threshold of
  20 minutes depends on it. The only real duration known: 38 min 06 s, for one
  candidate.
- **Concern detection.** Eight flags, taken from the 2027 review dashboard.
  The prototype produces four of them: "Assessment not found", "Assessment
  concerns", "Assessment submitted after deadline" (step 2 checks) and "Generic
  or potentially AI-generated responses" (model, with a verified quote). The
  other four are declared `detection = "manuel"`: the reviewer ticks them.
- **Rules not specified in the 2027 guide** (programme dates, list of East
  African countries, grid domains): see `docs/cadrage.md`.
- **Missing file.** The real export of an unanswered file question has not
  been observed; the generator writes "(No response)".
- **Conditional questions.** The sponsorship fields and "If Other" are only
  written when they apply.
- **Attachments.** The export does not say which file each appended page
  belongs to; the importer keeps them in order, without linking them.

## Limits of the synthetic applications

- The free-text answers come from a bank of texts (`content.py`). Across 40
  applications, the same text can appear up to four times. The bank must be
  enriched before having reviewers score the applications.
- The videos are not generated: the `.txt` files stand in for the speech
  recognition output.

## Privacy

- All names, addresses and numbers in the synthetic applications are made up
  (`example.*` domains, numbers with the `000` prefix).
- The `data/` directory is never versioned. Real applications must not leave
  the machine of the person authorized to process them.

## Further reading

- `CLAUDE.md`: project rules, read by Claude Code on startup.
- `docs/cadrage.md`: scope, decisions made, points to confirm with MEST.
- `docs/feuille-de-route.md`: upcoming steps and acceptance criteria.
