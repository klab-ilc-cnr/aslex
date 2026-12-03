# Using ASLex: a short guide for researchers

**Status:** v1.0 pre-release candidate; not yet publicly available.

## What can I investigate?

ASLex records selected uses of lexical units in antisemitic discourse in Italian, English and Arabic, drawn from twentieth-century witnesses and contemporary datasets. It connects a word or multiword expression to its documentary sources, a recorded frequency, an explicit or contextual usage classification, and one or more thematic categories. It is not a dictionary of words that are always antisemitic and is not a tool for labeling people or messages.

## Read the evidence without programming

1. Read [the methodology](METHODOLOGY.md), especially the distinction between lexical form and documented usage.
2. Consult [the source bibliography](SOURCES.md) for editions, datasets, source identifiers and provenance limitations.
3. Examine the example below. It is a readable summary of validated query results, not a complete searchable catalogue.
4. For full data, download [the Turtle graph](../data/ASLex_v1.0.ttl). For a specific passage, consult the cited source independently: ASLex does not provide quotations or token-level locations.

## Worked example: lexical forms documented in both periods

Which single-word entries are recorded in both periods within the same language? The following nine rows are derived from the validated graph-traversal results in [the validation report](../qa/VALIDATION_REPORT.json). All counts shown refer to contextual antisemitic uses documented in the examined sources; no explicit uses were recorded for these nine entries.

| Lexical entry | Language | Part of speech | Themes | 20th century | Contemporary |
|---|---|---|---|---:|---:|
| sionista | it | noun | political | 5 | 9 |
| sionista | it | adjective | political | 7 | 16 |
| Zionist | en | noun | political | 3 | 61 |
| serpent | en | noun | biological, religious | 13 | 3 |
| viper | en | noun | biological | 5 | 1 |
| antichrist | en | noun | religious | 4 | 3 |
| snake | en | noun | biological | 2 | 2 |
| صهيوني | ar | noun | political | 6 | 4 |
| صهيوني | ar | adjective | political | 25 | 6 |

The counts are not normalized by corpus size. They are not evidence of prevalence, change over time, semantic continuity or direct transmission. Themes can overlap. Part of speech refers to the canonical entry; the contemporary English Zionist count is not disaggregated by grammatical function.

## Reproduce the results locally

RDF is a standard graph data format; Turtle is its readable text serialization. SPARQL is the query language for RDF. No remote SPARQL endpoint is provided. With Python installed, run the following from the repository root in an isolated environment:

```sh
python -m pip install rdflib==7.5.0
```

```python
from pathlib import Path
from rdflib import Graph

graph = Graph()
graph.parse("data/ASLex_v1.0.ttl", format="turtle")
query = Path("queries/recurring_words_two_periods.rq").read_text(encoding="utf-8")
for row in graph.query(query):
    print(*(str(value) for value in row), sep="\t")
```

For themes, run [recurring_word_themes.rq](../queries/recurring_word_themes.rq) separately. Do not join theme rows into frequency sums: multiple themes would multiply counts. Other [query examples](../queries/) give entry distributions and source-level summaries.

## How to cite

Use the author order and dataset title in [CITATION.cff](../CITATION.cff). When the release is available, cite its version-specific URL and publication date (and DOI only if assigned). Until then the metadata are provisional; do not cite a planned URL as an active release. Cite underlying sources independently when discussing their content. See [license scope](../LICENSE-DATA.md).

## Interpretation and feedback

The resource contains historical and contemporary hostile language for research purposes; inclusion is not endorsement. Structural validation does not establish that all lexical interpretations or frequencies are correct. The technical maintainer is Emiliano Giovannetti (GitHub `tarnisil`); use GitHub Issues once enabled. Do not submit identifiable social-media posts or other restricted source materials in public reports.

The published validation material consists of the SHACL profile and reports, rather than the internal validation script or automation. The profile can be used with a standard SHACL validator against the Turtle graph.
