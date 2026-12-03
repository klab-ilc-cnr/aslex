# ASLex v1.0 — draft release notes

**Pre-release draft. Not a published release.** Use the text below after all release gates are satisfied. Replace planned metadata only with verified, effective values; do not publish this draft heading as the final release title.

## ASLex v1.0

First public version of ASLex — A Diachronic and Multilingual Computational Lexicon of Antisemitism.

Authors: Francesca Cristiano, Emiliano Giovannetti, Davide Saponaro. Technical hosting: GitHub KLAB.

### Contents

- 124 lexical entries (43 Arabic, 58 English, 23 Italian), including 85 words and 39 multiword expressions.
- 124 canonical forms, 18 documentary sources and 153 source-specific usage records.
- 2,355 RDF triples in Turtle, using OntoLex-Lemon Core, LexInfo, Dublin Core Terms, SKOS and ASLex vocabulary.
- Seven SPARQL examples, a researcher guide, methodological and source documentation, and structural validation material.

### Validation and limitations

RDFLib parsing and all seven SPARQL queries passed validation on 2 December 2026. Independent ASLex-specific SHACL validation passed on 3 December 2026 with zero violations and ten detected negative test cases. Structural validation is not semantic reannotation. Frequencies are aggregated recorded occurrences, not normalized prevalence or deduplicated token counts; some historic counts have not been fully recollated. Inclusion of a lexical entry does not imply that every use is antisemitic.

### License and citation

The selected dataset license is CC BY 4.0 International, limited to original ASLex material and rights the licensors can grant. No source corpora, source documents, original posts, internal MASTER or conversion software are distributed. See LICENSE-DATA.md and docs/SOURCES.md for scope and provenance. The internal validation script and workflow are not distributed; the SHACL profile and reports are included under the original ASLex material scope.

Proposed citation format (finalize on release):

Cristiano, Francesca, Emiliano Giovannetti, and Davide Saponaro. [actual publication year]. *ASLex — A Diachronic and Multilingual Computational Lexicon of Antisemitism*. Version 1.0. Dataset. [verified version-specific release URL or assigned DOI].

Planned release tag: v1.0. Planned release URL: https://github.com/klab-ilc-cnr/aslex/releases/tag/v1.0. Planned landing page: https://klab-ilc-cnr.github.io/aslex/. Publication date and DOI are not yet assigned; persistent namespace registration is not yet verified.

### Data integrity

Turtle SHA-256: `d133d45a7c41a3ceb969c20dd45a56daf39e7833471ddacea4a6be3d2073f38a`.

Consult the final checksum inventories and the validation reports in the tagged release.
