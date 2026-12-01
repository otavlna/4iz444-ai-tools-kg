<!--
Front matter of the report. Each "## key" section is inserted into the corresponding place
of the FIS template (report/template/fis-template.docx) by scripts/build_docx.py.
Lines starting with "- " are rendered as bullet points.
-->

## university
Prague University of Economics and Business

## faculty
Faculty of Informatics and Statistics

## title
AI Tools Catalogue: A Knowledge Graph of AI Tools, Models and Providers

## type
SEMESTRAL PROJECT

## course
Course: 4IZ444

## authors
Authors: Ota Vlna, Matěj Fadrhons

## place-date
Prague, December 2026

## ai-heading
Declaration on the Use of Artificial Intelligence

## ai-intro
We confirm that artificial intelligence tools **were used** in the preparation of this work, specifically in the following ways:

## ai-uses
- improving grammar and language style,
- editing and extending parts of the text,
- generating parts of the source code (ontology, SPARQL queries, SHACL shapes and build scripts),
- generating data,
- other: drafting the text of the report.

## ai-note
Each use is documented separately in Appendix B, which explains in more detail which tool was used in which part of the work and highlights our own contribution.

## ai-confirm
We confirm that:

## ai-confirm-items
- our work is original and was prepared in accordance with ethical standards, in particular with the Code of Ethics of the Prague University of Economics and Business, all information sources used are cited and the generated content was verified by us;
- we accept full responsibility for the entire content of the work.

## abstract-cs-heading
Abstrakt

## abstract-cs
Práce se zabývá návrhem a vytvořením znalostního grafu, který popisuje katalog nástrojů umělé inteligence – produkty jako ChatGPT, Claude Code, GitHub Copilot nebo Midjourney – spolu s modely, na kterých tyto nástroje běží, jejich poskytovateli, podporovanými úlohami, integracemi, licencemi, cenovými plány a výsledky v nezávislém benchmarku. Znalostní graf má sloužit jako podpora při výběru AI nástroje pro vývojáře, IT oddělení a analytiky trhu.

Na základě sedmi kompetenčních otázek byla navržena ontologie v jazyce OWL 2 s 9 třídami, 16 vlastnostmi a axiomy (disjunktnost tříd, funkční a tranzitivní vlastnosti, sladění s existujícími slovníky schema.org, W3C ML Schema a Dublin Core). Ontologie odděluje nástroj od modelu a modeluje výsledky benchmarků jako n-ární vztah. Byla naplněna aktuálními daty k 1. prosinci 2026 o 11 nástrojích, 22 modelech a 10 poskytovatelích (přibližně 730 trojic), přičemž každý údaj uvádí svůj zdroj. Kompetenční otázky byly převedeny do jazyka SPARQL a kvalita dat je kontrolována čtyřmi tvary SHACL. Výsledky ukazují například, že nejlépe hodnocený model je dostupný ve čtyřech různých nástrojích a že modely s otevřenými vahami výrazně zaostávají za uzavřenými.

## keywords-cs-heading
Klíčová slova

## keywords-cs
znalostní graf, ontologie, OWL, SPARQL, SHACL, umělá inteligence, jazykové modely

## abstract-en-heading
Abstract

## abstract-en
This work designs and builds a knowledge graph describing a catalogue of artificial intelligence tools – products such as ChatGPT, Claude Code, GitHub Copilot or Midjourney – together with the models that power them, their providers, supported tasks, integrations, licences, pricing plans and results on an independent benchmark. The knowledge graph is intended to support the selection of AI tools by developers, IT departments and market analysts.

Based on seven competency questions, an OWL 2 ontology with 9 classes, 16 properties and a range of axioms (class disjointness, functional and transitive properties, alignment with the existing vocabularies schema.org, W3C ML Schema and Dublin Core) was designed. The ontology separates tools from models and represents benchmark results as an n-ary relation. It was populated with current data as of 1 December 2026 on 11 tools, 22 models and 10 providers (about 730 triples), in which every fact states its source. The competency questions were translated into SPARQL, and data quality is checked by four SHACL shapes. The results show, for example, that the best-scoring model is available in four different tools and that open-weights models are far behind closed ones.

## keywords-en-heading
Keywords

## keywords-en
knowledge graph, ontology, OWL, SPARQL, SHACL, artificial intelligence, language models

## toc-heading
Contents
