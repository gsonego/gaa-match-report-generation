# Project Journal

One entry per week, newest first. Meetings with the supervisor are recorded in [`meetings.md`](meetings.md).

Template:

```
## Week YYYY-Www (dd Mon - dd Mon)
### Done
### Problems / decisions
### Next week
```

---

## Week 2026-W49 (30 Nov - 6 Dec)

### Done

- Study design revised in response to the interim feedback:
  - Input detail becomes a central factor, with three levels: N1 result only; N2 result and scorers; N3 match context (venue, half-time score, red cards, score sequence where available).
  - Pre-computed facts (totals, winner, margin) kept as a secondary analysis on N2 only, to separate arithmetic errors from invention.
  - Fewer matches analysed in depth: 9 development matches (the pilot) and a test set of 10 matches already validated against RTE Sport.
  - Reference annotation done by the author; written verdict criteria per claim type; about 10% of reports re-annotated to measure intra-rater agreement.
  - Two evaluation modes: all verifiers judge the same author-extracted claims (primary); each verifier reads the full report and flags errors (secondary, publication-gate use).
  - Hypotheses rewritten as measurable statements; generation parameters to be fixed and logged.
- Project plan updated with these changes and a new schedule to the final submission.

### Problems / decisions

- No source of structured match context exists for N3; it will be built by hand from published match reports for the test matches, after a feasibility check on two matches. If it cannot be documented reliably, the study stays with N1 and N2 and states this as a limitation.
- The schedule is tight: about four weeks of experiments, including Christmas. Optional work (hurling extension, published human-written reports, clean-room matches) is cut first.

### Next week

- Seal the test set in a dated commit.
- N3 feasibility check on two test matches.
- Check the full scorer lists of the test matches against RTE Sport.
- Write the verdict criteria per claim type and commit the pre-registration before any main-run generation.

---

## Week 2026-W48 (23 Nov - 29 Nov)

### Done

- Interim marking sheet received and read with both assessors' comments.
- Each comment turned into an action: wording, factual fix, method gap or extension.

### Problems / decisions

- Two passages in the interim need clearer wording: the fall from 131 to 122 included matches (9 of the 10 newly found extra-time matches had been included), and the validation bound (computed on the 20 validated matches, while 19 remain in the eligible pool).
- Method gaps raised: rule precision is measured against the input data, which is itself unverified for scorer allocation; the "unmarked points are from play" convention is unchecked; the pilot used default generation parameters.

### Next week

- Decide the revised design and update the project plan.

---

## Week 2026-W47 (16 Nov - 22 Nov)

### Done

- Notes from the Q&A reviewed, in particular the suggestion to compare reports generated from different levels of input data.

### Next week

- Read the written feedback when it arrives and plan the changes.

---

## Week 2026-W46 (9 Nov - 15 Nov)

### Done

- Q&A slides prepared (10-11 Nov).
- Interim Q&A held with the supervisors.

### Problems / decisions

- Suggestion raised in the Q&A: compare reports generated from different levels of input data, on a small number of matches analysed in depth.

### Next week

- Review the Q&A notes.

---

## Week 2026-W45 (2 Nov - 8 Nov)

### Done

- Q&A preparation: interim report re-read; answers prepared for the likely questions (why verification, why Wikipedia, how improvement is measured, pilot results and their limits).

### Next week

- Q&A slides and Q&A.

---

## Week 2026-W44 (26 Oct - 1 Nov)

### Plan

- Mon 26 - Tue 27: validation against RTE Sport; prompt v1 versioned; EDA notebook and figures.
- Wed 28: pilot run (10 reports). Thu 29 - Fri 30: pilot error table; interim report drafted.
- Sat 31: assembly, appendices, references. Sun 1 Nov: proofread, PDF, zip, submit to the supervisor by email.

### Done

- Validation of 20 matches against RTE Sport (26 Oct): score, date and winner agree in 20/20; top scorer agrees in the 10 pilot matches.
- Prompt v1, condition A, committed in `prompts/` (27 Oct).
- Pilot run (28 Oct): 10 reports with `gpt-6.1-sol`, saved unchanged with model id, timestamp and prompt hash in `outputs/pilot_runs/`.
- Extra-time filter fixed after reading the reports: the parser now reads the `aet` and penalty flags (122 of 154 match boxes included).
- EDA notebook and figures (`notebooks/`).
- Pilot error table (`outputs/pilot_error_table.xlsx`): 146 claims in the 9 in-scope reports; 129 supported, 4 errors (2 invented names, 1 wrong count, 1 wrong stage), 1 misleading, 12 beyond the data (10 true, 2 unverified). Score, winner and margin were right in all 9 reports.
- Interim report drafted: introduction, literature review (16 sources, Harvard list), data and methods, plan for the remaining work, appendices.
- Repository documentation refreshed (README, `docs/ethics.md`, `models/README.md`, `.env.example`, pinned `requirements.txt`).
- Interim report (PDF), journal and repository link emailed to the supervisor on Sun 1 Nov 2026.

### Problems / decisions

- The pilot sample was kept as run; the extra-time match (Armagh v Kerry, 2024) is out of scope in the error table.
- The pilot is small, read by one rater, and the claims were selected by hand: it shows which kinds of error to expect, not how often they occur.
- Open with the supervisor: thesis format (short thesis with artefact approved by email, to be confirmed), evaluation criteria per claim type, use of published match reports.
- Half-time scores exist in only 5 of 154 match boxes, so claims about the flow of a match stay out of scope.

### Next week

- Mon 2 - Sun 8 Nov: Q&A preparation (why verification, why Wikipedia, how improvement is measured, pilot results).
- Split the included matches into a development set and a sealed test set, in a dated commit.
- Confirm the thesis format with the supervisor and record the answer in `meetings.md`.
- From Mon 9 Nov: pre-registration, then the generation pipeline with prompts A and B.

---

## Week 2026-W43 (19 Oct - 25 Oct)

### Plan

- Mon 19: kick-off. Public repository reorganised into the artefact layout (`data/`, `notebooks/`, `scripts/`, `models/`, `prompts/`, `outputs/`, `docs/`); journal and meeting log created; talking points prepared for the supervisor meeting.
- Tue 20: supervisor meeting (thesis format and artefact, Wikipedia as data source, ethics route, use of published reports); literature search strategy and reference manager.
- Wed 21 - Thu 22: Wikipedia collection script (All-Ireland SFC 2021-2025) and parser (`matches.csv`, `scorers.csv`, data dictionary).
- Fri 23 - Sat 24: reading (data-to-text generation, hallucination, fact verification, LLM-as-a-judge); validation of 20 random matches against official sources; ethics form not required (confirmed 21 Oct).
- Sun 25: research questions and hypothesis fixed; introduction and literature review outline drafted.

### Done

- Repository reorganised; journal and meeting log in place.
- Supervisor questions rewritten for the 20 Oct meeting, with a new question on project depth.
- API access for the pilot model (OpenAI gpt-6.1-sol) set up and tested.
- Wikipedia collection, step 1: raw page text and revision ids saved for 2021-2024.
- Supervisor answers received by email (see `meetings.md`).
- Enquiry sent to Foireann about access to its open data API.
- Wikipedia collection, step 2: match parser and sum test (scorers must add up to the final score). 122 of 154 match boxes on the 2021-2024 season pages pass; every exclusion is logged with its reason. (Corrected on 28 Oct: the first count was 131, before the extra-time filter was fixed; see the problems below.)
- Pilot sample drawn: 10 matches at random (fixed seed) from the 131 that passed at the time.

### Problems / decisions

- The meeting with the supervisor replaces the email planned in the roadmap for raising the priority A questions.
- Wikipedia page formats differ by year, and half-time scores exist in some years (2021, 2022) but not in others; the extraction has to handle several formats.
- No ethics form is needed (no human participants).
- Foireann API access requires a club administrator, so the pilot stays with Wikipedia while the enquiry is pending.
- Scope widened: any match with complete, documentable data is eligible, not only the All-Ireland knockout games. Inconsistent matches are excluded and logged.
- Matches that went to extra time or penalties are left out for now (possible use in the final report). The first version of the filter only read the score text and missed the `aet` and penalty flags of the match boxes. Reading the pilot reports showed it: one included match (Armagh v Kerry, 2024) had gone to extra time. The filter now reads the flags, which excludes 10 more matches (131 to 122 included). The pilot sample was kept as it was run, and that match is out of scope in the error table.
- The half-time score is present in only 5 of the 154 match boxes, so claims about the flow of a match are possible for very few matches.

### Next week

- Mon 26: validation of 20 random matches against RTE Sport (carried over from Sat 24); checkpoint of Gates 1 and 2.
- Before Wed 28: prompt v1 versioned in `prompts/`.
- Wed 28: pilot run, 10 reports generated with gpt-6.1-sol from the sampled matches; model id and timestamp saved with the outputs.
- Thu 29 - Fri 30: pilot error table (claims checked against the source data); EDA notebook and figures.
- Sat 31 - Sun 1 Nov: interim report written and submitted by 13:00 on Sun 1 Nov.
