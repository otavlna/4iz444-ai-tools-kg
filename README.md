# AI Tools Catalogue — Knowledge Graph

Semestral project for the course **4IZ444** (Prague University of Economics and Business, Faculty of Informatics and Statistics, winter semester 2026/2027).

Authors: **Ota Vlna**, **Matěj Fadrhons**

A knowledge graph describing AI tools (ChatGPT, Claude Code, GitHub Copilot, Cursor, Midjourney, …), the AI models that power them, their providers, supported tasks, integrations, licences, pricing plans and benchmark results.

📄 **Full report:** [`report/report.pdf`](report/report.pdf) (Word version in the FIS template: [`report/report.docx`](report/report.docx))

![Conceptual model](report/figures/ontology.png)

## Contents

| Path | Description |
|---|---|
| [`ontology/ai-tools.ttl`](ontology/ai-tools.ttl) | OWL 2 ontology — 9 classes, 10 object + 6 datatype properties, axioms (disjointness, functional / transitive properties), aligned to schema.org, W3C ML Schema and Dublin Core |
| [`data/ai-tools-data.ttl`](data/ai-tools-data.ttl) | Knowledge graph — ~500 triples: 13 tools, 15 models, 10 providers, 32 pricing plans, 16 benchmark results |
| [`data/ai-tools-data-invalid.ttl`](data/ai-tools-data-invalid.ttl) | Intentionally invalid data to demonstrate SHACL validation |
| [`queries/`](queries/) | SPARQL queries for the competency questions CQ1–CQ7 |
| [`shacl/shapes.ttl`](shacl/shapes.ttl) | SHACL shapes S1–S4 (incl. a SPARQL-based constraint) |
| [`results/`](results/) | Query results (CSV / Markdown) and SHACL validation reports |
| [`scripts/build.py`](scripts/build.py) | Build pipeline: parsing, documentation check, OWL RL reasoning + consistency check, queries, SHACL, diagram, report assembly |
| [`report/report.md`](report/report.md), [`report/frontmatter.md`](report/frontmatter.md) | Report source (placeholders are filled in by the build) |
| [`scripts/build_docx.py`](scripts/build_docx.py), [`scripts/make_pdf.py`](scripts/make_pdf.py) | Conversion of the report into the FIS Word template ([`report/template/fis-template.docx`](report/template/fis-template.docx)) and rendering to PDF |

## Competency questions

1. Which AI tools support code generation and can be used inside VS Code, and what does the cheapest paid plan cost?
2. For every coding tool, which of its models scores best on SWE-bench Verified, and what does the cheapest paid plan cost?
3. Which AI tools can be used for free and run on at least one model with open weights?
4. How do models with open weights compare with closed models on each benchmark?
5. What is the average / min / max monthly price of paid plans per provider?
6. Which AI tools are powered by models of a different provider?
7. What is the complete lineage of a given model and how far apart were the releases?

## Build

Requirements: Python 3.10+, [Graphviz](https://graphviz.org/), [pandoc](https://pandoc.org/) and [LibreOffice](https://www.libreoffice.org/) (DOCX → PDF).

```bash
make venv     # create .venv and install rdflib, pyshacl, owlrl
make build    # run checks, queries, SHACL, generate diagram + build/report.md
make docx     # fill the FIS Word template -> report/report.docx
make pdf      # render report/report.pdf (table of contents filled in)
make zip      # build/4iz444-ai-tools-kg.zip for submission in InSIS
```

The ontology can also be opened in [Protégé](https://protege.stanford.edu/).

## Data disclaimer

The data are a manually curated snapshot of the market as of 30 September 2025 (the reasons for the cut-off date are given in Section 3.2 of the report). Prices are list prices with monthly billing; benchmark scores are mostly vendor-reported and measured under different settings, so they are indicative only.
