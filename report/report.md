<!--
Main text of the report. It is assembled by scripts/build.py (placeholders are replaced by
generated content, captions are numbered per chapter) and converted into the FIS Word template
by scripts/build_docx.py. Front matter (title page, declaration, abstracts) is in frontmatter.md.

Placeholders:
  {{TABLE:id|title}}            caption of the table that follows
  {{FIGURE:id|path|title|note}} figure with caption and note
  {{LISTING:id|title}}          caption of the code block that follows
  {{QUERY:key}} / {{RESULT:key}} SPARQL query (Listing) and its result (Table)
  {{SHAPE:name}}                SHACL shape from shacl/shapes.ttl (Listing)
  {{REF:id}}                    "Table 1.1" / "Figure 2.1" / "Listing 4.1"
-->

# Introduction {-}

Over the last three years the number of products based on artificial intelligence (AI) has grown
very quickly. A single company typically offers several *tools*, every tool can use several
*models*, and the same model is often embedded in tools of completely different companies –
GitHub Copilot and Cursor both let the user choose between models from OpenAI, Anthropic and
Google. Each tool also has its own pricing tiers, and each model has its own licence and context
window. This information is scattered over vendor pricing pages and model cards, which makes
comparing tools laborious.

Such information is naturally a graph: tools, models, providers, licences and pricing plans are
interlinked entities, and the interesting questions follow paths through them (for example
"which free tools run on a model whose weights are openly available?"). Knowledge graphs
represent exactly this kind of interlinked data and allow such questions to be answered with
a single query (Hogan et al., 2021).

**Goal.** The goal of this work is to design and build a small but well-founded knowledge graph
of AI tools that can answer practical selection and market-analysis questions, and to practise the
whole process of designing, populating, querying and validating RDF data.

**Method.** We followed the competency-question-driven approach to ontology engineering
(Grüninger & Fox, 1995; Noy & McGuinness, 2001) in these steps:

- definition of the use case and of five competency questions (Chapter 1),
- identification of concepts, design of the ontology in OWL 2 and research of reusable
  vocabularies in Linked Open Vocabularies (Chapter 2),
- creation of the knowledge graph data in Turtle (Chapter 3),
- translation of the competency questions into SPARQL and interpretation of the results
  (Chapter 4),
- definition of SHACL shapes and validation of the data, including intentionally invalid data
  (Chapter 5).

The scope was deliberately kept at the lower bound of the assignment – every class, property,
query and shape is there because a competency question or a data-quality rule needs it.

All steps are automated by a build script that parses all files, checks the documentation of the
ontology, runs an OWL 2 RL reasoner, executes the queries and the validation, and inserts the
results into this report, so that all numbers in the text correspond to the actual data. All
artefacts are published in a public Git repository (Appendix A).

# Domain description

## Motivation and use case

The knowledge graph serves as a **catalogue and decision-support tool for selecting AI tools**.
Its typical users are:

- **IT and procurement departments** comparing tools by price and by the models they use,
- **software developers** looking for a tool they can use for free with an open-weights model,
- **analysts and journalists** observing the market – which providers depend on whose models and
  how quickly model generations follow each other.

The knowledge graph is a manually curated snapshot of the market as of 30 September 2025; the
reasons for this cut-off date are discussed in Section 3.2.

## Competency questions

The knowledge graph must be able to answer the competency questions (CQ) listed in
{{REF:tab:cq}}. Three of them have an analytical character and need non-trivial SPARQL: CQ2
aggregates prices (`COUNT`, `AVG`, `MIN`, `MAX`, `GROUP BY`), CQ3 compares models within each
provider (`MAX` in a sub-query, `GROUP_CONCAT`) and CQ5 follows a transitive relation and computes
date differences with string operations (`STR`, `REPLACE`). CQ4 additionally combines `COUNT`,
`GROUP_CONCAT` and a `FILTER` comparing two resources.

{{TABLE:tab:cq|Competency questions}}

| ID | Competency question |
|---|---|
| CQ1 | Which AI tools can be used for free and run on at least one model with open weights? |
| CQ2 | What is the average, minimum and maximum monthly price of paid plans per provider? |
| CQ3 | Which model has the largest context window for each provider? |
| CQ4 | Which AI tools are powered by models of a different provider than the one offering the tool? |
| CQ5 | What is the complete lineage (all predecessors) of a given model and how far apart were the releases? |

# Ontology design

## Core concepts

From the competency questions we identified five core concepts, each of which is needed by at
least one question:

- **AITool** and **AIModel** – the central design decision is the separation of a *tool* (a
  product a user interacts with, such as ChatGPT) from a *model* (a trained model, such as GPT-5).
  Without this distinction questions CQ1, CQ4 and CQ5 could not be expressed, because one model
  is used in tools of several companies.
- **Provider** – the organisation behind a tool or a model (CQ2, CQ3, CQ4). The same class is used
  for both roles, because many providers (OpenAI, Google) both develop models and offer tools.
- **PricingPlan** – a separate entity rather than a price attribute of a tool, because a tool has
  several plans, each with its own price and currency (CQ1, CQ2).
- **License** – a separate entity rather than a flag on a model, because many models share the
  same licence; whether the weights are open is stated once per licence (CQ1).

The ontology namespace is `https://otavlna.github.io/4iz444-ai-tools-kg/ontology#` (prefix `ait:`);
instance data use `https://otavlna.github.io/4iz444-ai-tools-kg/data/` (prefix `aid:`). The five
classes are listed in {{REF:tab:classes}}, the six object properties in {{REF:tab:objprops}} and
the five datatype properties in {{REF:tab:dataprops}}.

{{TABLE:tab:classes|Classes of the ontology}}

| Class | Superclass | Description |
|---|---|---|
| `ait:AITool` | `schema:SoftwareApplication` | End-user AI product (ChatGPT, GitHub Copilot, Ollama, …). |
| `ait:AIModel` | `mls:Model` | A specific trained model release (GPT-5, Claude Sonnet 4.5, …). |
| `ait:Provider` | `schema:Organization` | Organisation developing models and/or offering tools. |
| `ait:License` | `dcterms:LicenseDocument` | Licence under which a model is available. |
| `ait:PricingPlan` | `schema:Offer` | Subscription tier with a monthly price. |

{{TABLE:tab:objprops|Object properties of the ontology}}

| Property | Domain → Range | Characteristics | Description |
|---|---|---|---|
| `ait:providedBy` | AITool → Provider | functional; ⊑ `schema:provider` | Organisation that offers the tool. |
| `ait:poweredBy` | AITool → AIModel | | Model used by the tool. |
| `ait:developedBy` | AIModel → Provider | functional; ⊑ `schema:creator` | Organisation that trained the model. |
| `ait:hasLicense` | AIModel → License | functional; ⊑ `dcterms:license` | Licence of the model. |
| `ait:hasPricingPlan` | AITool → PricingPlan | | Plan under which the tool is offered. |
| `ait:derivedFrom` | AIModel → AIModel | transitive | Successor or derivative of an earlier model. |

{{TABLE:tab:dataprops|Datatype properties of the ontology}}

| Property | Domain → Range | Characteristics | Description |
|---|---|---|---|
| `ait:releaseDate` | AIModel → `xsd:date` | functional; ⊑ `dcterms:issued` | First public availability. |
| `ait:contextWindow` | AIModel → `xsd:integer` | functional | Maximum tokens per request. |
| `ait:openWeights` | License → `xsd:boolean` | functional | Whether the licence allows downloading the weights. |
| `ait:monthlyPrice` | PricingPlan → `xsd:decimal` | functional | Price per user per month; 0 means free. |
| `ait:currency` | PricingPlan → `xsd:string` | functional | ISO 4217 currency code. |

Names of all entities are given by `rdfs:label`. Every class and property of the ontology has an
`rdfs:label` and an `rdfs:comment`; this is checked automatically by the build script.

## Axioms and constraints

Besides domain and range restrictions for all 11 properties, the ontology (W3C OWL Working Group,
2012) contains the following axioms:

- **class hierarchy** – alignment of all five classes to external superclasses (schema.org,
  ML Schema, Dublin Core),
- **disjointness** – `owl:AllDisjointClasses` over the five classes (a tool cannot be a model, a
  provider cannot be a licence, …),
- **functional properties** – a tool has one provider, a model has one developer, one licence,
  one release date and one context window, a plan has one price and one currency, and a licence
  either is or is not open,
- **transitive property** – `derivedFrom`, so that the whole lineage of a model follows from the
  direct predecessors stated in the data,
- **sub-properties** of reused vocabularies (`providedBy ⊑ schema:provider`,
  `developedBy ⊑ schema:creator`, `hasLicense ⊑ dcterms:license`, `releaseDate ⊑ dcterms:issued`).

The property `derivedFrom` is not declared irreflexive, because OWL 2 DL does not allow
irreflexivity on transitive properties. The rule "a model cannot be derived from a newer model"
is therefore enforced by SHACL (shape S2 in Chapter 5).

The ontology is valid Turtle (Beckett et al., 2014); all reused external terms are explicitly
declared so that it can be loaded into Protégé as OWL 2. It is free of logical inconsistencies:
{{CONSISTENCY}}

## Conceptual model

The conceptual model of the ontology is shown in {{REF:fig:model}}. The diagram is generated
automatically from the Turtle file, so it always corresponds to the actual ontology. The two
central classes are `AITool` and `AIModel`, connected by `poweredBy`; both are linked to
`Provider`, which makes it possible to compare who offers a tool with who developed its models.

{{FIGURE:fig:model|figures/ontology.png|Conceptual model of the AI Tools Catalogue ontology|Note: Own work. Boxes are classes with their datatype properties; arrows are object properties from domain to range. F = functional, T = transitive.}}

## Reuse of existing ontologies

We searched Linked Open Vocabularies (Vandenbussche et al., 2017), schema.org (Guha et al., 2016)
and W3C specifications for terms that cover our concepts. The most relevant candidates are
summarised in {{REF:tab:reuse}}.

{{TABLE:tab:reuse|Candidate vocabularies for reuse}}

| Vocabulary | Relevant terms | Fit for our domain |
|---|---|---|
| schema.org | `SoftwareApplication`, `Organization`, `Offer`, `price`, `priceCurrency`, `provider`, `creator` | Very good for products, organisations and offers; no notion of AI models. |
| W3C ML Schema (`mls:`) | `Model`, `ModelEvaluation`, `Task`, `Implementation` | Designed for machine-learning experiments (Publio et al., 2018); its `Model` corresponds to our model. |
| Dublin Core Terms | `license`, `LicenseDocument`, `issued`, `creator`, `title` | Standard metadata (DCMI Usage Board, 2020); ideal for licences and dates. |

**Decision.** We define our **own core classes and properties** in the `ait:` namespace and
**align** them with the external vocabularies instead of using the external terms directly,
for three reasons:

- *Precise semantics and constraints.* We need domain and range restrictions, disjointness and
  functional properties (for example "a tool has exactly one provider"). Asserting such axioms on
  `schema:provider` or `mls:Model` would change the meaning of terms we do not own and would
  conflict with their intentionally loose definitions (schema.org uses `domainIncludes` and
  `rangeIncludes` instead of strict domains and ranges).
- *Missing concepts.* No vocabulary covers the distinction between a tool and a model, the
  lineage of models, context windows or the openness of model weights.
- *Interoperability is preserved* through `rdfs:subClassOf` (for example
  `ait:AITool ⊑ schema:SoftwareApplication`, `ait:AIModel ⊑ mls:Model`) and
  `rdfs:subPropertyOf` (`ait:hasLicense ⊑ dcterms:license`, `ait:releaseDate ⊑ dcterms:issued`).
  An application that understands schema.org or Dublin Core can therefore still interpret our
  data after RDFS reasoning.

Some terms are **reused directly** because their semantics fits exactly and no additional
constraints are needed: `rdfs:label` for names, and Dublin Core and VANN for the ontology
metadata.

# Knowledge graph data

## Data creation

The knowledge graph (file `data/ai-tools-data.ttl`) was created manually with the help of a large
language model, based on publicly available information (vendor pricing pages, model cards and
release announcements), and then reviewed by the authors. It covers 8 tools, 11 models and
8 providers. The selection is small but chosen so that every competency question has a meaningful
answer: it contains the three largest chat assistants (ChatGPT, Claude, Gemini), two coding tools
built on third-party models (GitHub Copilot, Cursor), chat applications of two providers that
publish open weights (Le Chat, DeepSeek Chat) and a tool for running models locally (Ollama).
Prices are list prices with monthly billing.

## Time scope of the snapshot

The data describe the state of the market as of **30 September 2025**; the newest model in the
graph is Claude Sonnet 4.5, released on 29 September 2025. Models and price changes released
after this date (late 2025 and 2026) are deliberately not included, for the following reasons:

- *Internal consistency.* Prices and model line-ups change every few weeks. A graph that mixes
  facts valid at different dates would produce misleading comparisons (for example a 2026 model
  compared with 2025 prices of its competitors). All facts in the graph therefore refer to a single
  cut-off date.
- *Verifiability.* The data were generated with the help of a language model whose reliable
  knowledge ends around this period, and were reviewed against public sources. Extending the
  graph to later releases without the same verification would risk invented values, which is
  worse than an explicitly dated snapshot.
- *Purpose of the work.* The goal is to practise modelling, querying and validation; the
  structure of the graph does not depend on the snapshot.

Updating the graph is straightforward: a new model is described by about six triples (see the
example in {{REF:lst:example}}), and the SHACL shapes check that the new data are complete and
well-formed.

## Statistics

The size of the ontology and of the knowledge graph is summarised in {{REF:tab:stats}} and the
number of instances per class in {{REF:tab:instances}}. All classes and all properties are used
in the data.

{{TABLE:tab:stats|Size of the ontology and of the knowledge graph}}

{{STATS_SUMMARY}}

{{TABLE:tab:instances|Number of instances per class}}

{{STATS_CLASSES}}

{{REF:lst:example}} shows an example of the data – a tool, one of its models and a pricing plan.

{{LISTING:lst:example|Example triples of the knowledge graph (Turtle)}}

```turtle
aid:GitHubCopilot a ait:AITool ;
    rdfs:label "GitHub Copilot" ;
    ait:providedBy aid:GitHub ;
    ait:poweredBy aid:GPT5 , aid:ClaudeSonnet45 , aid:Gemini25Pro ;
    ait:hasPricingPlan aid:CopilotFree , aid:CopilotPro , aid:CopilotProPlus .

aid:ClaudeSonnet45 a ait:AIModel ;
    rdfs:label "Claude Sonnet 4.5" ;
    ait:developedBy aid:Anthropic ;
    ait:releaseDate "2025-09-29"^^xsd:date ;
    ait:contextWindow 200000 ;
    ait:hasLicense aid:Proprietary ;
    ait:derivedFrom aid:ClaudeSonnet4 .

aid:CopilotPro a ait:PricingPlan ;
    rdfs:label "GitHub Copilot Pro" ;
    ait:monthlyPrice 10.00 ;
    ait:currency "USD" .
```

A second file, `data/ai-tools-data-invalid.ttl`, contains four intentionally broken resources
used to test the SHACL shapes (Section 5.4).

# SPARQL queries

All queries (Harris & Seaborne, 2013) are stored in the directory `queries/` and were executed
with RDFLib over the union of the ontology and the data. The results are inserted into this
chapter automatically by the build script. The prefixes in {{REF:lst:prefixes}} are declared in
every query file and are omitted from the listings for brevity.

{{LISTING:lst:prefixes|Prefixes used in all queries}}

```sparql
PREFIX ait:  <https://otavlna.github.io/4iz444-ai-tools-kg/ontology#>
PREFIX aid:  <https://otavlna.github.io/4iz444-ai-tools-kg/data/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd:  <http://www.w3.org/2001/XMLSchema#>
```

## CQ1: Free tools running on open-weights models

The query ({{REF:lst:cq01}}) joins tools, pricing plans with a price of 0 and models whose licence
has `ait:openWeights true`; the property path `ait:hasLicense/ait:openWeights` reaches the flag
in one step. The inner sub-query removes duplicates and sorts the models, so that `GROUP_CONCAT`
lists them alphabetically.

{{QUERY:cq01}}

{{RESULT:cq01}}

Three tools can be used free of charge with an open-weights model ({{REF:tab:cq01}}). Ollama
stands out because it runs open models from three different providers locally on the user's
hardware – including gpt-oss-120b, which shows that even OpenAI publishes open weights. DeepSeek
Chat runs only on MIT-licensed models, while Le Chat combines the open Mistral Small 3.1 with the
proprietary Mistral Medium 3.

## CQ2: Average price of paid plans per provider

The query ({{REF:lst:cq02}}) selects paid plans (price above 0) with their provider in a
sub-query; the outer query aggregates them with `COUNT`, `AVG`, `MIN` and `MAX` and rounds the
average to two decimal places.

{{QUERY:cq02}}

{{RESULT:cq02}}

The averages in {{REF:tab:cq02}} are dominated by premium tiers: Google, OpenAI and Anysphere
(Cursor) each have a tier for 200–250 USD, whereas the entry-level paid tier costs almost
universally 20 USD. GitHub has the lowest prices (10 and 39 USD). Le Chat is priced in EUR, which
is why the currency is part of the grouping – averaging prices in different currencies would be
meaningless.

## CQ3: Largest context window per provider

A sub-query computes the maximum context window per provider ({{REF:lst:cq03}}); it is joined
back to the models to find which model or models reach it, and ties are aggregated with
`GROUP_CONCAT`.

{{QUERY:cq03}}

{{RESULT:cq03}}

Gemini 2.5 Pro offers by far the largest context window, about one million tokens
({{REF:tab:cq03}}), followed by GPT-5 with 400,000 tokens. All Anthropic models in the graph share
the same 200,000-token window, so four models tie for the maximum; Anthropic did not increase the
standard window across four model generations.

## CQ4: Tools built on models of other providers

The key condition of the query ({{REF:lst:cq04}}) is `FILTER (?tp != ?mp)`: the provider of the
tool differs from the developer of the model. The external models are counted with
`COUNT(DISTINCT)` and their developers listed with `GROUP_CONCAT`.

{{QUERY:cq04}}

{{RESULT:cq04}}

Three tools have no in-house models at all ({{REF:tab:cq04}}). GitHub Copilot and Cursor depend on
exactly the same three labs (OpenAI, Anthropic, Google), which illustrates how concentrated the
model layer of the market is – the two tools compete on the product, not on the model. Ollama
also depends on three providers, but all of them publish open weights.

## CQ5: Model lineage

The transitive relation `ait:derivedFrom` is followed with the property path `ait:derivedFrom+`
({{REF:lst:cq05}}). The difference of two `xsd:date` values is an `xsd:duration` (for example
`P130D`), from which the number of days is extracted with the string functions `STR` and `REPLACE`
and cast to an integer.

{{QUERY:cq05}}

{{RESULT:cq05}}

The data assert only the direct predecessors (Sonnet 4.5 → Sonnet 4 → 3.7 Sonnet → 3.5 Sonnet),
but the property path returns the whole chain ({{REF:tab:cq05}}). The intervals between
consecutive Claude Sonnet releases were 249, 87 and 130 days, and DeepSeek-R1 followed DeepSeek-V3
after only 25 days. Two short lineages are not enough to generalise about release cycles – the
query shows how such an analysis can be done once the graph contains more model generations.

# SHACL validation

The shapes (Knublauch & Kontokostas, 2017) are stored in `shacl/shapes.ttl` and were validated
with pySHACL. There are three node shapes S1–S3, one for each class that carries the data the
queries depend on: tools, models and pricing plans. Shape S2 combines core constraints with a
SPARQL-based constraint.

## S1 AIToolShape

Every tool has a name of type `xsd:string`, exactly one provider (`sh:minCount 1` and
`sh:maxCount 1`, value of class `ait:Provider`), at least one model of class `ait:AIModel` and at
least one pricing plan ({{REF:lst:AIToolShape}}). Without these values a tool would silently
disappear from the results of CQ1, CQ2 and CQ4.

{{SHAPE:AIToolShape}}

## S2 AIModelShape

Every model has exactly one developer, exactly one release date of type `xsd:date`, exactly one
licence and exactly one positive integer context window (`sh:minExclusive 0`). In addition, a
model cannot have been released before a model it is derived from. This temporal rule compares
values of two different nodes and cannot be expressed with core SHACL constraints, so a
`sh:SPARQLConstraint` is used; every row returned by its `SELECT` query is reported as a violation
({{REF:lst:AIModelShape}}).

{{SHAPE:AIModelShape}}

## S3 PricingPlanShape

Every plan has exactly one non-negative decimal price, and the currency must be one of the
supported codes, expressed with `sh:in ("USD" "EUR")` ({{REF:lst:PricingPlanShape}}).

{{SHAPE:PricingPlanShape}}

## Validation results

The valid knowledge graph (`data/ai-tools-data.ttl`) conforms to all shapes:
{{SHACL_VALID}}

To test the shapes, the knowledge graph was validated together with the file
`data/ai-tools-data-invalid.ttl`. It contains four broken resources: a tool without a provider
and a pricing plan that is "powered by" a provider instead of a model, a model with a string
release date, a negative context window and no licence, a model released before the model it is
derived from, and a plan with a negative price in an unsupported currency (CZK). The violations
found are listed in {{REF:tab:shacl}}.

{{TABLE:tab:shacl|SHACL violations found in the intentionally invalid data}}

{{SHACL_INVALID}}

Every intentionally introduced error was detected by the expected shape and constraint component,
and the valid data conform to all shapes. This shows that the shapes are neither too weak nor too
strict for the real data.

# Conclusion {-}

The goal of the work – to design and build a knowledge graph of AI tools that answers practical
selection and market-analysis questions – was achieved with a deliberately compact design: an
ontology with 5 classes, 11 properties and OWL axioms, a knowledge graph of about 230 triples,
five competency questions answered in SPARQL and three SHACL shapes.

The most valuable modelling decision was the separation of tools from models, both linked to
their providers. It enables the most interesting analyses: dependencies between providers (CQ4),
availability of open-weights models in free tools (CQ1) and model lineage (CQ5). The queries
showed, for example, that third-party coding tools such as GitHub Copilot and Cursor rely on the
models of the same three providers.

**Limitations.** The data are a manually created snapshot as of 30 September 2025 and will age
quickly; the graph covers only a small selection of tools and models, and some conclusions (for
example about release intervals in CQ5) are based on only a few data points.

**Future work.** A natural next step would be to populate the graph automatically from
structured sources (for example Hugging Face model cards and Wikidata) using YARRRML or RML
mappings, to track prices over time, and to extend the ontology with benchmark results, supported
tasks and integrations of the tools.

# References {-}

Beckett, D., Berners-Lee, T., Prud'hommeaux, E., & Carothers, G. (2014). *RDF 1.1 Turtle: Terse RDF triple language* (W3C Recommendation). World Wide Web Consortium. https://www.w3.org/TR/turtle/

DCMI Usage Board. (2020). *DCMI metadata terms*. Dublin Core Metadata Initiative. https://www.dublincore.org/specifications/dublin-core/dcmi-terms/

Grüninger, M., & Fox, M. S. (1995). Methodology for the design and evaluation of ontologies. In *Proceedings of the Workshop on Basic Ontological Issues in Knowledge Sharing, IJCAI-95*. Montreal, Canada.

Guha, R. V., Brickley, D., & Macbeth, S. (2016). Schema.org: Evolution of structured data on the web. *Communications of the ACM, 59*(2), 44–51. https://doi.org/10.1145/2844544

Harris, S., & Seaborne, A. (Eds.). (2013). *SPARQL 1.1 query language* (W3C Recommendation). World Wide Web Consortium. https://www.w3.org/TR/sparql11-query/

Hogan, A., Blomqvist, E., Cochez, M., d'Amato, C., de Melo, G., Gutierrez, C., Kirrane, S., Labra Gayo, J. E., Navigli, R., Neumaier, S., Ngonga Ngomo, A.-C., Polleres, A., Rashid, S. M., Rula, A., Schmelzeisen, L., Sequeda, J., Staab, S., & Zimmermann, A. (2021). Knowledge graphs. *ACM Computing Surveys, 54*(4), Article 71. https://doi.org/10.1145/3447772

Knublauch, H., & Kontokostas, D. (Eds.). (2017). *Shapes Constraint Language (SHACL)* (W3C Recommendation). World Wide Web Consortium. https://www.w3.org/TR/shacl/

Noy, N. F., & McGuinness, D. L. (2001). *Ontology development 101: A guide to creating your first ontology* (Technical Report KSL-01-05). Stanford Knowledge Systems Laboratory.

Publio, G. C., Esteves, D., Ławrynowicz, A., Panov, P., Soldatova, L., Soru, T., Vanschoren, J., & Zafar, H. (2018). *ML-Schema: Exposing the semantics of machine learning with schemas and ontologies*. arXiv. https://doi.org/10.48550/arXiv.1807.05351

Vandenbussche, P.-Y., Atemezing, G. A., Poveda-Villalón, M., & Vatant, B. (2017). Linked Open Vocabularies (LOV): A gateway to reusable semantic vocabularies on the Web. *Semantic Web, 8*(3), 437–452. https://doi.org/10.3233/SW-160213

W3C OWL Working Group. (2012). *OWL 2 Web Ontology Language document overview (second edition)* (W3C Recommendation). World Wide Web Consortium. https://www.w3.org/TR/owl2-overview/

# Appendices {-}

## Repository and reproducibility

All artefacts of the work are available in the public repository
<https://github.com/otavlna/4iz444-ai-tools-kg>. Its structure is described in
{{REF:tab:repo}}.

{{TABLE:tab:repo|Structure of the repository}}

| Path | Content |
|---|---|
| `ontology/ai-tools.ttl` | ontology (OWL 2, Turtle) |
| `data/ai-tools-data.ttl` | knowledge graph |
| `data/ai-tools-data-invalid.ttl` | intentionally invalid data for testing the SHACL shapes |
| `queries/*.rq` | SPARQL queries CQ1–CQ5 |
| `shacl/shapes.ttl` | SHACL shapes S1–S3 |
| `results/` | query results (CSV, Markdown, Turtle) and SHACL reports |
| `scripts/build.py` | build pipeline: parsing, documentation check, reasoning, queries, SHACL, diagram |
| `scripts/build_docx.py` | conversion of the report into the FIS Word template |
| `report/` | source of the report, the template and the resulting DOCX and PDF |

Running `make all` re-creates all results, the diagram and this report from the source files.

## Use of artificial intelligence tools

{{REF:tab:ai}} documents the use of AI tools in individual parts of the work, as required by the
declaration at the beginning of the document.

{{TABLE:tab:ai|Use of AI tools in individual parts of the work}}

| Part of the work | Tool | How the tool was used | Our own contribution |
|---|---|---|---|
| Choice of domain and core classes | – | – | Domain and initial list of classes proposed by Matěj Fadrhons. |
| Ontology | Claude Code (Anthropic) | Drafting classes, properties, axioms and documentation from our list of classes. | Review of the design decisions. |
| Data | Claude Code (Anthropic) | Generating the instance data from public information about tools, models, licences and prices. | Review of the data, decision on the snapshot date. |
| SPARQL queries and SHACL shapes | Claude Code (Anthropic) | Drafting the queries for the competency questions and the shapes. | Review of the competency questions and of the query results. |
| Build scripts | Claude Code (Anthropic) | Generating the source code of the build pipeline. | Running and checking the pipeline. |
| Text of the report | Claude Code (Anthropic) | Drafting and language editing of the text. | Review and corrections of the text. |
| Review of the work | Codex (OpenAI) | Automated review of the report and the data, which identified inaccuracies. | Evaluation of the findings and their correction. |

## Contribution of team members

The contribution of the individual team members is summarised in {{REF:tab:team}}.

{{TABLE:tab:team|Contribution of team members}}

| Team member | Contribution |
|---|---|
| Ota Vlna | Coordination of the work; generation and review of the ontology, data, queries and shapes; repository and build pipeline; text of the report. |
| Matěj Fadrhons | Choice of the domain and of the core classes; review of the report and the data. |
