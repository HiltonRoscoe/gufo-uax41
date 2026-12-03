# Clause-to-phase map

UAX #41, Common References for Unicode Standard Annexes, revision 38, dated 2026-10-01, Unicode 18.0.0. Editor: Ken Whistler.

Pinned edition: `references/tr41-38.html`. The undated latest URL is not the pin. The previous revision, tr41-36, is not the pin. No corrigendum of revision 38 is pinned.

The annex is a bibliography of common references. It does not define a formal language and it does not state an implementation conformance rule, so the annex individual is not a `markup:HostSpecification`.

## How this ontology refers to others

Decide one row before the first axiom of a construct. The spine comment repeats these rows.

| Document | Cited edition | Ontology and modeled edition | Row |
|---|---|---|---|
| gUFO | | `http://purl.org/nemo/gufo#` | Import |
| markup | | `https://hiltonroscoe.com/ns/gufo/markup#` | Import. Queue edge. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| This annex | Revision 38, 2026-10-01, Unicode 18.0.0 | This ontology | The pin. `uax41:annex41` is `markup:NormativePublication` |
| The Unicode Standard | Version 18.0.0, the version of which this annex is a part | None | T4. `uax41:unicodeStandard1800` is `markup:ReferencedPublication`. Not an import |
| UAX #15 | Catalog key `UAX15` names a latest locator and the Unicode 18.0.0 revision | gufo-uax15-norm models revision 58, 2026-08-12, Unicode 18.0.0 | T2. `ontology/references.ttl`. The spine does not import `https://hiltonroscoe.com/ns/gufo/uax15#`. A catalog key is not a normalization form |
| Character Model 1.0: Fundamentals | Catalog key `CharMod` names the W3C Recommendation at the undated latest URL | gufo-charmod models the Recommendation of 15 February 2005 | T2. Not an import |
| XML 1.0 | Catalog key `XML` names the Fifth Edition at the undated latest URL | gufo-xml1.0 models the Fifth Edition of 26 November 2008 | T2. Not an import. The key is not an XML document or element |
| HTML 5.2 | Catalog key `HTML5`, W3C Recommendation 14 December 2017 | None | T4 |
| CSS Writing Modes Level 3 | Catalog key `CSS3Writing`, W3C Candidate Recommendation | None | T4 |
| ISO/IEC 10646:2020 | Catalog key `ISO10646`, sixth edition | None | T4. `uax41:isoIec10646` is `markup:InternationalStandard` and `markup:ReferencedPublication`. The key is not that publication |
| ISO 15924:2004 | Catalog key `ISO15924` | None | T4 |
| ISO/IEC 19757-2:2008 | Catalog key `ISO19757`, RELAX NG, second edition | None | T4 |
| JIS X 4051:2004 | Catalog key `JIS` | None | T4 |
| KS X 1026-1:2007 | Catalog key `KSX1026` | None | T4 |
| IDNA2008 | Catalog key `IDNA2008`, the RFC cluster named by that entry | None | T4 |
| Every other catalog key | The key as listed in revision 38, including a latest locator when the entry has one and a Version 18.0 locator when the entry has one | None | T4. Each key is one `uax41:CommonReference`. No class of the cited work is declared here. No import |

T1 matches nothing. Grove, XDM, functions, and serialization are not this annex. No `markup:alignsWith`. The spine imports only gUFO and markup. `ontology/references.ttl` is not loaded by the gate, so the reasoner does not import `https://hiltonroscoe.com/ns/gufo/citation#`.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. No domain class |
| P2 | `ontology/common-references.ttl` | The three numbered sections |

Summary, Status, Contents, and the title headings are front matter. They are not numbered leaves.

## Leaves

| Clause id | Heading | Status |
|---|---|---|
| `1-references-to-publications-by-the-unicode-consortium` | 1 References to Publications by the Unicode Consortium | encoded by `uax41:CommonReference` |
| `2-references-to-other-standards` | 2 References to Other Standards | encoded by `uax41:CommonReference` |
| `3-other-references` | 3 Other References | encoded by `uax41:CommonReference` |

Parent of the three leaves: `common-references-for-unicode-standard-annexes`. That parent is not a leaf.

## Type / token

A common reference is the bibliographic key, an abstract individual. Stereotype `gufo:AbstractIndividualType`. The class is equivalent to the enumeration of the 142 keys of this edition.

A reference heading is an abstract individual. The class is equivalent to the enumeration of the three numbered headings.

`uax41:listedUnder` relates a key to a heading. Minimum one. Not functional: an entry may be listed under more than one heading. This edition lists each key once.

`uax41:namesLatestLocator` and `uax41:namesUnicode18Locator` are functional datatype properties. They record whether the entry gives a latest locator and whether it gives a Version 18.0 locator.

The annex, the Unicode Standard, and ISO/IEC 10646 are publication individuals of markup classes. They are not common-reference keys. A common reference is disjoint with a reference heading and with `markup:NormativePublication`.

Four citation tokens differ from the visible label: `Props` is shown as DerivedBIDI, `Props0` is shown as Props, `ISO10646` is shown as 10646, and `TeX` is shown as TEX. The IRI local name is the citation token.
