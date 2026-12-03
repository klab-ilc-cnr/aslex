# ASLex v1.0 — publication package candidate (NOT RELEASED)

**Status: PRE-RELEASE CANDIDATE**, assembled 23 November 2026, scientifically updated 2 December 2026. The package is staged in a private GitHub repository and has NOT been approved for public distribution. Release remains subject to final project authorization. The distribution is limited to the lexical research output and excludes all underlying datasets and source texts.

ASLex is a multilingual, diachronic computational lexicon documenting lexical uses in antisemitic discourse, modeled in RDF with OntoLex-Lemon Core, LexInfo, Dublin Core Terms, SKOS and the approved ASLex vocabulary. It contains **124 lexical entries** (43 Arabic, 23 Italian, 58 English; 85 Words and 39 MultiwordExpressions), **124 forms, 18 bibliographic sources, 153 aggregated source usages and 2,355 RDF triples**. Of the 153 usage records, 7 are explicit and 146 contextual; thematic classifications include 48 religious, 76 political, 44 biological and 15 economic records (themes may overlap). Recorded source-specific frequencies sum to **3,307**. They are not deduplicated word-token counts and are not all fully re-collated.

**Authors (approved order):** Francesca Cristiano; Emiliano Giovannetti; Davide Saponaro. The three authors are the intended joint publishers of ASLex, technically hosted at **GitHub KLAB**. Scientific contact and technical maintainer: **Emiliano Giovannetti** ([`tarnisil`](https://github.com/tarnisil)). No email address is published. GitHub Issues are the designated channel for reports and requests once enabled; proposed changes should use pull requests. Scientific changes require approval by the ASLex scientific leads.

**RDF license selected:** [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). On 27 November 2026, the project lead reported that the required authorization to license ASLex had been obtained. The underlying formal evidence has not been independently reviewed here. Source references and limitations are documented in `docs/SOURCES.md`. On 3 December 2026 the project lead decided to proceed with the original lexical research output only, without redistributing the underlying datasets. This decision does not establish clearance of unresolved source rights or access conditions. This license does **not** cover source books, underlying datasets, texts or posts. None is included in this archive. The internal conversion and validation software and automation workflows are also **excluded**.

**Validation materials:** the approved ASLex-specific SHACL profile and validation reports are included. The internal validation script and workflow are not distributed. The results can be checked with standard RDF and SHACL tools; historical commit and workflow references in the reports refer to the private development archive, not the public repository's history.

## Start here

- [Read the short researcher's guide](docs/USER_GUIDE.md): a nontechnical introduction, a worked example with nine recurring entries, and instructions to reproduce the query locally.
- [Consult the methodology](docs/METHODOLOGY.md) and [source bibliography](docs/SOURCES.md) before interpreting results.
- [Download the RDF data](data/ASLex_v1.0.ttl) when public access has been authorised. The resource does not currently offer a public search interface or SPARQL endpoint.
- [Citation metadata](CITATION.cff): use the three authors in the stated order and cite the version-specific release when it exists. No DOI or effective publication date has yet been assigned.

## What is inside

- `data/ASLex_v1.0.ttl` — **only RDF graph**, updated from the approved core by the documented, narrowly scoped revisions.
- `CITATION.cff` — author-ordered citation metadata, no fabricated DOI or release date.
- `LICENSE-DATA.md` — CC BY 4.0 scope, authorship and pre-release limits.
- `docs/MODEL.md`, `docs/METHODOLOGY.md`, `docs/SOURCES.md` — documentation, provenance and limits.
- `queries/*.rq` — seven SPARQL examples successfully executed on the updated candidate (RDFLib 7.5.0, 2 December 2026).
- `qa/VALIDATION_REPORT.json` — structural checks, graph-traversal results, standard RDF-parser validation, and successful execution of all seven SPARQL queries on the SHA-256-verified Turtle. Independent SHACL validation passed on 3 December 2026 (zero violations, 10/10 negative tests; `qa/SHACL_REPORT.json`).
- `manifest.json`, `SHA256SUMS.txt` — file inventory and digests.
- `docs/RELEASE_NOTES.md` — draft release notes and proposed citation.

For a complete, runnable local Python example, see the [researcher’s guide](docs/USER_GUIDE.md).

**The two resource-level draft/prototype descriptions in the RDF have been revised in the pre-release candidate (27 November 2026), without changing lexical data.** On 2 December 2026, eleven usage classifications and four additional economic theme assignments were updated in accordance with the reviewed MASTER; frequencies and identifiers are unchanged. The namespace `https://w3id.org/aslex/` is intended but is **not yet registered or resolving**. Before actual publication, complete remaining release checks, including revalidation if the graph or shapes change, and operational identifier tests. No further lexical-scientific changes are authorised without review. No extra documentary graph, `aslex:AttestedExpression`, `aslex:EvidenceRecord`, `ontolex:LexicalSense`, original text corpora or internal MASTER spreadsheet is included.

Italian overview: [`README.it.md`](README.it.md).
