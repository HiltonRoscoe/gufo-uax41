# gUFO-UAX 41

A gUFO specification ontology of UAX #41, Common References for Unicode Standard Annexes. Namespace `https://hiltonroscoe.com/ns/gufo/uax41#`. Turtle prefix `uax41`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Edition

UAX #41 revision 38, dated 2026-10-01, Unicode 18.0.0. The pinned copy is `references/tr41-38.html`. The undated latest URL is not the pin. The previous revision, tr41-36, is not the pin. No corrigendum of revision 38 is pinned.

The annex is a bibliography. The domain module is the closed catalog of 142 citation keys under the three numbered headings. Definitions in the Turtle are original wording. `uax41:specQuote` is declared and unused.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the gUFO use rules, the competency catalog, the reference procedure, and a coverage entry for every leaf. `cq/foundational-cq.ttl` and `cq/common-references-cq.ttl` are the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/tr41-38.html              pinned revision 38
ontology/foundational.ttl            spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl       the annex, Unicode 18.0.0, and ISO/IEC 10646
ontology/common-references.ttl       the two catalog classes
ontology/common-references-abox.ttl  the 142 keys and the three headings
ontology/references.ttl              T2 citation records, not loaded by the gate
ontology/clauses.ttl                 the three numbered leaves
ontology/coverage.ttl                one Coverage- entry per leaf
ontology/extracted-manifest.txt      re-extraction of the pinned edition
ontology/provisions.tsv              requirement rows from that extraction
cq/                                  competency-question catalogs the gate executes
docs/clause-map.md                   clause to phase map, written before any class
```

The clause map is written before the catalog classes. For each construct that also exists in another ontology, the module comment records import, subclass, alignment, citation, or a shared third ontology before the axiom. This ontology does not add classes to another specification's namespace.
