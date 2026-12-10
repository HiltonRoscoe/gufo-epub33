# gUFO-EPUB 3.3

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/epub33#`. Turtle prefix `epub`.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The HTML editions in `references/` remain under the W3C document license.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Edition

Two recommendations are in force, both tracked, one namespace:

- EPUB 3.3, W3C Recommendation, 13 January 2026. Pinned copy: `references/REC-epub-33-20260113.html`. Dated edition: `https://www.w3.org/TR/2026/REC-epub-33-20260113/`.
- EPUB Reading Systems 3.3, W3C Recommendation, 17 October 2024. Pinned copy: `references/REC-epub-rs-33-20241017.html`. Dated edition: `https://www.w3.org/TR/2024/REC-epub-rs-33-20241017/`.

`formalize-everything` records these as the TIER3 shortnames `epub-33` and `epub-rs-33`. The newest Recommendation of each shortname is the edition above. No SHA pin for this repository is recorded there. The Reading Systems bibliography still names EPUB 3.3 as 25 May 2023. This ontology models the 13 January 2026 Recommendation beside the 17 October 2024 Reading Systems Recommendation.

EPUB Accessibility 1.1 is cited and is not a third tracked edition.

`ci/upstream.lock` names each upstream by its default branch. Those lines are not commit SHAs. `gufo-ci` workflows are called at `@main`.

## Gate

```powershell
./ci/gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkouts `../gufo-markup` and `../gufo-xml1.0` supply the markup and XML imports. `ontology/references.ttl` holds citation records and is not loaded by the reasoner.

Definitions in the Turtle are original wording. `epub:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Event-B

Read with `skills/eventb-spec-reading/SKILL.md`. A before/after sentence is not a new event class. Camille text under `eventb/` is the source. A Rodin save is not committed. The registry imports `https://hiltonroscoe.com/ns/gufo/eventb-coverage#` and does not import the spine. Ontology text stays [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The closure document for a Reading Systems requirement class is `https://hiltonroscoe.com/ns/gufo/epub33#sections`. That document imports the spine, which imports gUFO, markup, the requirement levels, and `https://hiltonroscoe.com/ns/gufo/xml#`. `markup:alignsWith` and the citation records are not imports.

`eventb/audio-playback/` is the play transition on `epub:Playback`. A reading system presented with an overlay audio element plays that clip, and the phase goes from idle to played. Sequence and parallel completion are that same played phase. The order of co-existing overlay children stays in OWL. `eventb/playback-start/` is the same event class with a different after-state, so it is its own machine: playback starts at the overlay element for the content-document start. `eventb/next-document/` moves the presented content document to the next spine document when an overlay finishes. Those phases are machine state. They do not split `epub:ContentDocument` and they do not identify the reading system with the playback.

Font obfuscation, the obfuscation key, the order of compression and encryption, reading-system deobfuscation, and playback class names have no closure document. Each coverage leaf has no `cov:addressedBy`, and no class carries that clause number, so those sentences stay recorded. The rows are in `eventb/playback-coverage.ttl`.

## Layout

```
references/                         pinned Recommendations
ontology/foundational.ttl           spine: publication, resources, constraints
ontology/sections.ttl               one constraint class per requirement heading that is not already a spine class
ontology/alignment.ttl              markup:alignsWith only
ontology/references.ttl             citation records, outside the reasoner
ontology/foundational-abox.ttl      one consistent publication
ontology/clauses.ttl                heading manifest
ontology/coverage.ttl               one entry per leaf
ontology/extracted-manifest.txt     re-extraction of references/
ontology/provisions.tsv             requirement rows from that extraction
cq/foundational-cq.ttl              competency questions
docs/clause-map.md                  reference rows, then the leaf table
eventb/audio-playback/              Camille text: play one overlay clip
eventb/playback-start/              Camille text: where that playback starts
eventb/next-document/               Camille text: the next content document
eventb/playback-coverage.ttl        Event-B coverage rows, outside the reasoner
```

Reference rows are in `docs/clause-map.md` and in the comment at the top of `ontology/foundational.ttl`.
