# gUFO-UAX 41

A gUFO specification ontology of UAX #41, Common References for Unicode Standard Annexes. Namespace `https://hiltonroscoe.com/ns/gufo/uax41#`. Turtle prefix `uax41`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Edition

UAX #41 revision 38, dated 2026-10-01, Unicode 18.0.0. The pinned copy is `references/tr41-38.html`. The undated latest URL is not the pin. The previous revision, tr41-36, is not the pin. No corrigendum of revision 38 is pinned.

The annex is a bibliography. The clause map and the reference rows are in `docs/clause-map.md` and in the spine comment. No domain class is declared yet. Definitions in the Turtle are original wording. `uax41:specQuote` is declared and unused.

## Gate

```powershell
.\ci\gate.ps1
```

The sibling checkout `../gufo-markup` supplies the markup import. When the gate fails, use `skills/ontology-inconsistency-triage/`.
