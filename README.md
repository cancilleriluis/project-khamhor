# Project Khamhor

**Computational archaeology · reproducible fragment reconstruction · single-agent vs multi-agent AI research**

Research lead: Luis Cancilleri. Status: exploratory research, 18 December 2026. No new archaeological joins or measured agent performance have been established.

## 1. Motivation and research questions

Inspired by a reported December 2026 experiment in which Thijs used AI to reconstruct cross-cut shredded documents from an overhead photograph, and by Toby Ord's [Swarm Scaling](https://tobyord.com/) research, this project asks:

1. Can an inspectable computer-vision pipeline recover physical joins between ancient Egyptian papyrus fragments from public museum photographs?
2. Can the method generalize to genuinely unresolved fragments, including pieces dispersed across collections?
3. Does a team of specialized AI agents outperform one agent on the same reconstruction task, considering accuracy, false positives, elapsed time and total compute?

The goal is not simply to digitize or translate already catalogued material. A physical join is a hypothesis about relative position, orientation and complementary edges. Manuscript attribution and textual placement are distinct from physical adjacency. Translation is optional corroboration by a qualified specialist.

## 2. Why Khamhor?

Khamhor (also spelled Chamhor) is an ancient Egyptian Book of the Dead, not the Heqanakht economic correspondence. The Met catalogues 39 additional fragments. Parts of the manuscript have been studied across collections in New York, Providence, Toronto, Ann Arbor, Florence and Cairo. Prior scholarship includes a Providence–New York placement and a subsequently identified Cairo fragment. The exact published physical placements of the 39 small fragments have not yet been verified. Do not assume they are unplaced or that a new join is a discovery.

If all placements are known, use Khamhor as a benchmark and move the discovery objective to a demonstrably unresolved corpus. If no reliable edge-level answer key exists, do not calculate archaeological accuracy from guesses.

### Starting sources (verify bibliographic details and access)

- [Met: 39 fragments, object 553674](https://www.metmuseum.org/art/collection/search/553674)
- [Met: larger surviving sections, object 590941](https://www.metmuseum.org/art/collection/search/590941)
- [Met image endpoint](https://collectionapi.metmuseum.org/api/collection/v1/iiif/553674/1485366/main-image)
- [Verhoeven, 1998, Internationales Totenbuch-Puzzle](https://archiv.ub.uni-heidelberg.de/propylaeumdok/2146/1/Verhoeven_Internationales_Totenbuch_Puzzle_1998.pdf)
- [Verhoeven and Sandri, 2017, comprehensive edition](https://www.rlp-forschung.de/public/facilities/2131/publications/117507) — obtain full text and plates; access not yet established.
- Ebeid, 2019, Cairo fragment — locate full bibliographic record and primary publication before citing specific placements.
- [JoinPap](https://github.com/cnr-isti-vclab/JoinPap): interactive fragment assembly; inspect license (reported GPL-3.0).
- [Papyrus Matching](https://github.com/mesnico/papyrus-matching): learned edge matching; inspect license (reported MIT), weights, data provenance, front/back assumptions and CPU support. Do not use pretrained weights in the primary baseline.
- [Alternative corpus: Heqanakht fragments](https://www.metmuseum.org/art/collection/search/545452)
- [Alternative known-join benchmark: Ramesses III papyrus](https://www.metmuseum.org/art/collection/search/549250)

## 3. Status and handoff

Earlier chat work reported downloading the Met photograph, a preliminary segmentation of 38 connected regions for 39 catalogued pieces, and a subsequent 39-cutout check after reviewing the connected region. It also reported a visual HTML board and ZIP packages (Khamhor.html, Khamhor-Research.zip, Khamhor-Repository.zip) in ChatGPT Library. These are **not committed or independently verified in this repository**. Recover them if accessible, otherwise regenerate from the primary sources. Preserve the exact image bytes and SHA-256: earlier downloads reportedly differed.

| Milestone | Status |
|---|---|
| Initial source identification | Preliminary |
| Full 2017 edition and placement audit | Pending |
| Reproducible 39-fragment dataset | Pending repository verification |
| Blind experimental dataset and sealed answer key | Pending |
| Synthetic benchmark and classical matcher | Pending |
| Solo vs team experiment | Pending |
| Real unresolved candidate joins | Pending |
| Expert validation and working paper | Pending |

## 4. Phased execution

### Phase 0 — Literature and provenance audit

- Retrieve full publications and plates lawfully; use library/interlibrary loan or author contact if inaccessible. Never invent a placement or bypass access controls.
- Build a collection inventory: institution, accession, image URL, side, scale, dimensions, rights, retrieval date, checksum, source citation and uncertainty.
- Cross-reference fragment identifiers in publications and museum catalogues. Record exact page/plate and distinguish manuscript attribution, textual placement, relative position and physical join.
- Build a ground-truth table of documented joins, including orientation/transform where available, evidence type and confidence. Unknown is not negative.
- Identify truly unresolved pieces and possible alternative datasets.
- Gate: publish a source audit and explicit answer-key coverage report; do not claim all 39 are labelled unless verified.

### Phase 1 — Dataset preparation

- Download highest available resolution front/back images and scale references. Preserve immutable originals and rights metadata.
- Segment the Met photograph with classical image processing (Python, OpenCV, NumPy, Pillow, scikit-image); review touching pieces, fibers, shadows, holes and tiny fragments manually. Keep masks and crop transforms; never redraw or hallucinate missing pixels.
- Reconcile 39 catalogued pieces against visible objects; flag ambiguous separations and count discrepancies.
- Generate transparent lossless PNG cutouts, preserving relative scale; avoid stretching or independently resizing without recording transforms.
- Assign random opaque IDs; remove filenames, labels, EXIF, accession numbers, source coordinates and background cues from experimental copies. Randomize order and rotation with recorded seed; retain original-resolution pixels where possible.
- Store identity mapping, source coordinates, original images, publications and answer key outside the matcher-accessible workspace. A separate curator handles acquisition; matching agents receive only sanitized inputs. Public repo must never expose the sealed key before predictions are frozen.
- Gate: visually review every mask, verify hashes and counts, and reproduce extraction from a clean environment.

### Phase 2 — Low-cost blind pilot

Start with **one agent versus one small specialist team**, not three configurations. Use the same ten-piece synthetic puzzle, made from an intact papyrus image with irregular digital cuts, shuffled and anonymized. Hide the original and transforms from both arms. A separate evaluator creates and seals the answer key.

Build a transparent non-pretrained baseline using contour extraction, complementary edge curvature, rigid rotations/translations, overlap rejection, texture/fiber orientation, ink and ruling-line continuity. Rank candidate edge pairs, allow abstention, and assemble compatible joins with global consistency checks. Preserve gaps; no generated text or pixels. Record component scores, weights, thresholds, seeds and runtime. Use development puzzles distinct from the test manuscript for tuning. A deterministic geometry-only baseline is useful as a diagnostic, not an additional expensive agent arm.

Once the ten-piece pilot works, optionally scale to 25 and 50 pieces, missing pieces, eroded edges and mixed manuscripts. Artificial cuts are easier than real archaeological damage; include authentic documented joins before making generalization claims.

Gate: lock predictions before scoring; report exact results, including failures. A single puzzle is a feasibility demonstration, not statistically robust evidence.

### Phase 3 — Real papyrus reconstruction

- Run the frozen method on Khamhor's anonymized fragments. For 39 pieces there are 741 unordered pairs before rotations and translations.
- Evaluate edge segments and plausible rigid transforms; use scale and fiber direction where supported. Avoid forced full assembly or unsupported interpolation.
- Rank candidates against larger surviving sections and other collections only when scale, provenance and permissions permit.
- Record candidate pair IDs, relative angle/translation, individual evidence scores, overlap, competing candidates and rejection reasons.
- Evaluate documented positives and explicitly verified negatives only; unknown pairs remain unjudged. Report coverage and abstentions.
- Separate published placements from new hypotheses; check novelty against literature only after freezing predictions.
- Gate: release a candidate board with uncertainty, not a claimed discovery.

### Phase 4 — Independent validation

Have an Egyptologist/papyrologist assess proposed joins and alternatives, ideally blinded to experimental arm. Examine physical edge complementarity, fibers, ink continuity, text layout, scale, side and scholarly precedent. Obtain higher-resolution or reverse-side photographs where needed. Distinguish plausible, rejected, inconclusive and independently confirmed. A new discovery requires evidence and expert confirmation, not an AI confidence score.

### Phase 5 — Visual workspace and research paper

Build a private local HTML or web workspace with source inventory, numbered fragment gallery, zoomable draggable/rotatable original cutouts, ranked matches, evidence overlays, alternative arrangements, progress log and downloadable results. Keep answer-key views separate from experimental workers. Publish only after rights and leakage review.

Maintain a working paper: abstract, background and prior art, research questions, datasets and provenance, leakage controls, algorithm, experimental protocol, results, error analysis, limitations, discussion, reproducibility and references. Use real measured results; leave unrun sections explicitly pending. Record code commit, data hashes, environment, model/version, prompts and run IDs for every reported experiment.

## 5. Agent comparison protocol

Both arms receive identical sanitized images, task brief, underlying model/version, available tools, scoring rules and output schema. Neither gets web access, literature, original scan or evaluator files. If the platform cannot enforce isolation, run in separate controlled workspaces and disclose limitations. Agents write and execute inspectable code; do not rely on visual intuition alone.

- **Solo:** one agent handles geometry, materials, ink/layout, assembly and verification sequentially.
- **Team:** coordinator plus small specialist team covering geometry, fiber/texture, ink/layout and independent verification; combine roles to save usage. Curator and evaluator are shared infrastructure, not privileged team members.
- Start with equal total token/compute budget and a fixed cap; record wall-clock time. If feasible later, compare equal-time budgets separately. Include coordination overhead, retries, tool calls, model tokens and CPU/GPU time; do not invent cost when telemetry is unavailable.
- Keep both runs independent: no sharing code improvements or predictions between arms mid-test. Shared starting tools and baseline are fixed before runs. Record any deviations.
- Metrics: true/false proposed joins, precision, recall on known positives, top-k retrieval, transform error (degrees and pixels or normalized units), assembly consistency, abstention/coverage, elapsed time and total cost/compute. Report denominators and unknowns. Repeat across seeds/manuscripts before drawing scaling conclusions.
- Optional later comparison: pretrained or fine-tuned models (Hugging Face or Papyrus Matching) with documented training provenance and manuscript-level splits. Keep all derivatives of a manuscript in one split; freeze before testing. Fine-tuning does not erase prior exposure.

## 6. Data leakage and scientific integrity

Public images and publications may have been present in foundation-model training. Anonymization prevents direct lookup but cannot guarantee absence of memorization. The primary matching scores should come from non-pretrained, inspectable image algorithms. Agents must not retrieve sources during matching. Keep test answer keys inaccessible, log all inputs and outputs, and use separate curator/evaluator sessions. Prefer prospective evaluation on genuinely unresolved or previously unseen material. Never use a known test answer to tune thresholds. Do not claim the project is the first of its kind without a literature review.

## 7. Proposed repository layout

```
README.md
AGENTS.md
docs/                 # source audit, protocol, decision log, working paper
data/manifests/       # provenance and rights, no sealed key
data/raw/             # immutable images, local or rights-cleared storage
data/processed/       # masks and sanitized cutouts
src/                  # acquisition, segmentation, matching, assembly
tests/                # reproducibility and synthetic fixtures
experiments/          # configs, locked predictions, metrics and run logs
site/                 # visual workspace
requirements.txt      # pinned dependencies after implementation
```

This is a proposed structure, not a claim that files or software already exist. Store sealed ground truth outside the repository and agent workspace; do not commit secrets, restricted scans or copyrighted full publications. Use Git LFS or external storage if necessary and permitted. Record licenses separately for code and data; choose project license with owner before public release.

Suggested starting environment: Python 3.11, virtual environment, OpenCV, NumPy, SciPy, Pillow, scikit-image, pandas, pytest. Pin actual tested versions and provide runnable commands as code is implemented. Start on CPU; no paid GPU or training until image quality and pilot justify it. Do not spend money without authorization.

## 8. Success criteria

1. Reproducible inventory and extraction.
2. Blind synthetic reconstruction with measurable accuracy.
3. Recovery of documented real joins.
4. Evidence-backed candidate for an undocumented join.
5. Independent expert confirmation.

A negative result is valuable if the protocol is reproducible. A visual aggregation of known pieces is useful curation but not archaeological novelty.

## 9. Instructions for the next agent

Read this README and AGENTS.md. Start immediately with Phases 0 and 1; do not repeat planning or GitHub setup. Verify existing files before rebuilding. Retrieve the full 2017 edition if accessible, document missing access if not, and create the source/placement audit. Download and hash the exact Met image, implement and test reproducible extraction, and build the visual inventory. Commit concrete artifacts and update the decision log. Then prepare the sealed ten-piece pilot and compare solo versus team only when isolation is feasible. Report what actually ran, blockers and next executable step. No background-work promises, no invented findings, and no claim to know remaining daily credits.

