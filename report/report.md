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
very quickly. A single company typically offers several *tools* (OpenAI offers ChatGPT and Codex,
Anthropic offers Claude and Claude Code), every tool can use several *models*, and the same model
is often embedded in tools of completely different companies – GitHub Copilot, Cursor and
Perplexity all let the user choose between models from OpenAI, Anthropic and Google. Each tool
also has its own pricing tiers and integrations, and each model is described by its licence,
context window and benchmark scores. This information is scattered over vendor pricing pages,
model cards and leaderboards, which makes comparing tools laborious.

Such information is naturally a graph: tools, models, providers, licences and benchmarks are
interlinked entities, and the interesting questions follow paths through them (for example
"which coding assistant works in VS Code and gives access to the best model for the lowest
price?"). Knowledge graphs represent exactly this kind of interlinked data and allow such
questions to be answered with a single query (Hogan et al., 2021).

**Goal.** The goal of this work is to design and build a knowledge graph of AI tools that can
answer practical selection and market-analysis questions, and to practise the whole process of
designing, populating, querying and validating RDF data.

**Method.** We followed the competency-question-driven approach to ontology engineering
(Grüninger & Fox, 1995; Noy & McGuinness, 2001) in these steps:

- definition of the use case and of seven competency questions (Chapter 1),
- identification of concepts, design of the ontology in OWL 2 and research of reusable
  vocabularies in Linked Open Vocabularies (Chapter 2),
- creation of the knowledge graph data in Turtle (Chapter 3),
- translation of the competency questions into SPARQL and interpretation of the results
  (Chapter 4),
- definition of SHACL shapes and validation of the data, including intentionally invalid data
  (Chapter 5).

The scope was chosen as the smallest one that is still practically useful: every class, property,
query and shape is there because a selection question or a data-quality rule needs it.

All steps are automated by a build script that parses all files, checks the documentation of the
ontology, runs an OWL 2 RL reasoner, executes the queries and the validation, and inserts the
results into this report, so that all numbers in the text correspond to the actual data. All
artefacts are published in a public Git repository (Appendix A).

# Domain description

## Motivation and use case

The knowledge graph serves as a **catalogue and decision-support tool for selecting AI tools**.
Its typical users are:

- **IT and procurement departments** comparing tools by price, integrations and the quality of
  the underlying models (for example "we need a coding assistant for VS Code for as little as
  possible, but with a top model"),
- **software developers** choosing a coding assistant or a tool they can use for free with an
  open-weights model,
- **analysts and journalists** observing the market – which providers depend on whose models,
  how open-weights models compare with closed ones and how quickly model generations follow each
  other.

The knowledge graph is a snapshot of the market as of 1 December 2026, compiled from official
sources; every fact in it states its source (Section 3.2).

## Competency questions

The knowledge graph must be able to answer the competency questions (CQ) listed in
{{REF:tab:cq}}. CQ1–CQ3 are typical selection questions, CQ4–CQ7 serve market analysis.
Five of the questions have an analytical character and need non-trivial SPARQL, so they also
fulfil the requirement of the assignment for complex and analytical queries: CQ2 combines two
aggregating sub-queries (`MAX`, `MIN`) with `OPTIONAL`, CQ4 and CQ5 aggregate with `COUNT`, `AVG`,
`MIN`, `MAX` and `GROUP BY`, CQ6 compares the providers of tools and models (`COUNT`,
`GROUP_CONCAT`, `FILTER`) and CQ7 follows a transitive relation and computes date differences
with the string functions `STR` and `REPLACE`.

{{TABLE:tab:cq|Competency questions}}

| ID | Competency question |
|---|---|
| CQ1 | Which AI tools support code generation and can be used inside Visual Studio Code, who provides them and what does the cheapest paid plan cost? |
| CQ2 | For every coding tool, which of its models scores best on the Artificial Analysis Intelligence Index, and what does the cheapest paid plan of the tool cost? |
| CQ3 | Which AI tools can be used for free and run on at least one model with open weights? |
| CQ4 | How do models with open weights compare with closed models on the benchmark? |
| CQ5 | What is the average, minimum and maximum monthly price of paid plans per provider? |
| CQ6 | Which AI tools are powered by models of a different provider than the one offering the tool? |
| CQ7 | What is the complete lineage (all predecessors) of a given model and how far apart were the releases? |

# Ontology design

## Core concepts

From the competency questions we identified nine core concepts, each of which is needed by at
least one question:

- **AITool** and **AIModel** – the central design decision is the separation of a *tool* (a
  product a user interacts with, such as ChatGPT) from a *model* (a trained model, such as GPT-5).
  Without this distinction questions CQ2, CQ3, CQ6 and CQ7 could not be expressed, because one
  model is used in tools of several companies.
- **Provider** – the organisation behind a tool or a model (CQ1, CQ5, CQ6). The same class is used
  for both roles, because many providers (OpenAI, Google) both develop models and offer tools.
- **Task** and **Integration** – what a tool is for (code generation, image generation, …) and
  where it can be used (Visual Studio Code, command line, …). They are the first filters of every
  selection (CQ1, CQ2) and are modelled as classes rather than strings, so that the values form a
  controlled vocabulary shared by all tools.
- **PricingPlan** – a separate entity rather than a price attribute of a tool, because a tool has
  several plans and one plan can cover several tools; for example the *Claude Pro* subscription
  covers both Claude and Claude Code, and *ChatGPT Plus* covers ChatGPT and Codex (CQ1–CQ3, CQ5).
- **License** – a separate entity rather than a flag on a model, because many models share the
  same licence; whether the weights are open is stated once per licence (CQ3, CQ4).
- **Benchmark** and **BenchmarkResult** – a score is a property of the *pair* (model, benchmark),
  not of the model or the benchmark alone. It is therefore modelled as an n-ary relation, i.e. a
  separate node linking the model, the benchmark and the score, following the W3C pattern for
  n-ary relations (Noy & Rector, 2006) and the class `mls:ModelEvaluation` of the W3C ML Schema
  (Publio et al., 2018) (CQ2, CQ4).

The ontology namespace is `https://otavlna.github.io/4iz444-ai-tools-kg/ontology#` (prefix `ait:`);
instance data use `https://otavlna.github.io/4iz444-ai-tools-kg/data/` (prefix `aid:`). The nine
classes are listed in {{REF:tab:classes}}, the ten object properties in {{REF:tab:objprops}} and
the six datatype properties in {{REF:tab:dataprops}}.

{{TABLE:tab:classes|Classes of the ontology}}

| Class | Superclass | Description |
|---|---|---|
| `ait:AITool` | `schema:SoftwareApplication` | End-user AI product (ChatGPT, Claude Code, Midjourney, …). |
| `ait:AIModel` | `mls:Model` | A specific trained model release (GPT-5, Claude Sonnet 4.5, …). |
| `ait:Provider` | `schema:Organization` | Organisation developing models and/or offering tools. |
| `ait:Task` | – | Kind of work: code generation, conversation, image generation, web search. |
| `ait:Integration` | – | Platform or interface of a tool (VS Code, CLI, web app, …). |
| `ait:PricingPlan` | `schema:Offer` | Subscription tier with a monthly price. |
| `ait:License` | `dcterms:LicenseDocument` | Licence under which a model is available. |
| `ait:Benchmark` | `schema:Dataset` | Standardised evaluation (Artificial Analysis Intelligence Index). |
| `ait:BenchmarkResult` | `mls:ModelEvaluation` | Score of one model on one benchmark (n-ary relation). |

{{TABLE:tab:objprops|Object properties of the ontology}}

| Property | Domain → Range | Characteristics | Description |
|---|---|---|---|
| `ait:providedBy` | AITool → Provider | functional; ⊑ `schema:provider` | Organisation that offers the tool. |
| `ait:poweredBy` | AITool → AIModel | | Model used by the tool. |
| `ait:supportsTask` | AITool → Task | | Task the tool can be used for. |
| `ait:integratesWith` | AITool → Integration | | Platform in which the tool is available. |
| `ait:hasPricingPlan` | AITool → PricingPlan | | Plan under which the tool is offered. |
| `ait:developedBy` | AIModel → Provider | functional; ⊑ `schema:creator` | Organisation that trained the model. |
| `ait:hasLicense` | AIModel → License | functional; ⊑ `dcterms:license` | Licence of the model. |
| `ait:derivedFrom` | AIModel → AIModel | transitive | Successor or derivative of an earlier model. |
| `ait:evaluatedModel` | BenchmarkResult → AIModel | functional | Model the result belongs to. |
| `ait:onBenchmark` | BenchmarkResult → Benchmark | functional | Benchmark of the result. |

{{TABLE:tab:dataprops|Datatype properties of the ontology}}

| Property | Domain → Range | Characteristics | Description |
|---|---|---|---|
| `ait:releaseDate` | AIModel → `xsd:date` | functional; ⊑ `dcterms:issued` | First public availability. |
| `ait:contextWindow` | AIModel → `xsd:integer` | functional | Maximum tokens per request (language models). |
| `ait:openWeights` | License → `xsd:boolean` | functional | Whether the licence allows downloading the weights. |
| `ait:monthlyPrice` | PricingPlan → `xsd:decimal` | functional | Price per user per month; 0 means free. |
| `ait:currency` | PricingPlan → `xsd:string` | functional | ISO 4217 currency code. |
| `ait:score` | BenchmarkResult → `xsd:decimal` | functional | Score in percent (0–100). |

Names of all entities are given by `rdfs:label` and the provenance of every fact by
`dcterms:source`. Every class and property of the ontology has an
`rdfs:label` and an `rdfs:comment`; this is checked automatically by the build script.

## Axioms and constraints

Besides domain and range restrictions for all 16 properties, the ontology (W3C OWL Working Group,
2012) contains the following axioms:

- **class hierarchy** – alignment of the classes to external superclasses (schema.org,
  ML Schema, Dublin Core),
- **disjointness** – `owl:AllDisjointClasses` over all nine classes (a tool cannot be a model, a
  provider cannot be a task, …),
- **functional properties** – a tool has one provider, a model has one developer, one licence,
  one release date and one context window, a plan has one price and one currency, a benchmark
  result refers to one model and one benchmark and has one score,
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
central classes are `AITool` and `AIModel`, connected by `poweredBy`; `BenchmarkResult` and
`PricingPlan` are the auxiliary nodes that carry the numeric values for the analytical queries.

{{FIGURE:fig:model|figures/ontology.png|Conceptual model of the AI Tools Catalogue ontology|Note: Own work. Boxes are classes with their datatype properties; arrows are object properties from domain to range. F = functional, T = transitive.}}

## Reuse of existing ontologies

We searched Linked Open Vocabularies (Vandenbussche et al., 2017), schema.org (Guha et al., 2016)
and W3C specifications for terms that cover our concepts. The most relevant candidates are
summarised in {{REF:tab:reuse}}.

{{TABLE:tab:reuse|Candidate vocabularies for reuse}}

| Vocabulary | Relevant terms | Fit for our domain |
|---|---|---|
| schema.org | `SoftwareApplication`, `Organization`, `Offer`, `price`, `priceCurrency`, `provider`, `creator`, `Dataset` | Very good for products, organisations and offers; no notion of AI models or benchmark results. |
| W3C ML Schema (`mls:`) | `Model`, `ModelEvaluation`, `EvaluationMeasure`, `Task` | Designed for machine-learning experiments; models and evaluations map well. Its `Task` means an ML task (classification, regression), which differs from our user-facing task, so we do not align it. |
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
  lineage of models, context windows, the openness of model weights or pricing plans shared by
  several products.
- *Interoperability is preserved* through `rdfs:subClassOf` (for example
  `ait:AITool ⊑ schema:SoftwareApplication`, `ait:BenchmarkResult ⊑ mls:ModelEvaluation`) and
  `rdfs:subPropertyOf` (`ait:hasLicense ⊑ dcterms:license`, `ait:releaseDate ⊑ dcterms:issued`).
  An application that understands schema.org or Dublin Core can therefore still interpret our
  data after RDFS reasoning.

Some terms are **reused directly** because their semantics fits exactly and no additional
constraints are needed: `rdfs:label` for names, `dcterms:source` for the source of every fact,
and Dublin Core and VANN for the ontology metadata.

# Knowledge graph data

## Data creation

The knowledge graph (file `data/ai-tools-data.ttl`) describes the market as of **1 December
2026**. The data were researched with web search by several AI research agents (Appendix B), each
of which had to return the URL of the page that states every value; values without a source were
left out. The sources are official pages of the vendors (pricing pages, help centres, model cards,
release announcements and model documentation), complemented by Wikipedia and specialised news
sites where the vendor's page could not be opened. Every tool, model, pricing plan and benchmark
result in the graph states its sources with `dcterms:source`, the SHACL shapes check that the
source is present (Chapter 5), and all sources are listed in Appendix D.

The graph covers 11 tools from 10 providers and 22 models. The selection covers the main segments
of the market: chat assistants (ChatGPT, Claude, Gemini, Vibe – formerly Le Chat), coding tools
(OpenAI Codex, Claude Code, GitHub Copilot, Cursor – now Grok Build), an AI search engine
(Perplexity), an image generator (Midjourney) and a tool for running open models (Ollama). The
models linked to a tool are its main current models, not every model it offers. Prices are list
prices with monthly billing per user, including team plans.

## Benchmark

The original plan was to compare models on SWE-bench Verified and GPQA Diamond. During the
research it turned out that OpenAI, Anthropic and Google no longer report these benchmarks for
their current models, and that each vendor now reports a different set of benchmarks, so
vendor-reported scores of current models cannot be compared. The graph therefore uses one
**independent benchmark**, the **Artificial Analysis Intelligence Index v5.0.2** (Artificial
Analysis, 2026). It is computed by a third party with one methodology for all models as a weighted
average of nine evaluations (agentic tasks, coding, knowledge and reasoning) on a scale of 0–100.
For every model the score of its best available reasoning setting is used (stated in an
`rdfs:comment` of each result). The index is very demanding: the median of frontier models is
44 and models outside the frontier typically score around 5, so low values do not mean that a model
is unusable.

## Time scope of the snapshot

All facts refer to a single date, because prices, model line-ups and benchmark results change
every few weeks, and a graph mixing facts valid at different dates would produce misleading
comparisons. The market changed considerably in the year before the snapshot: Cursor was acquired
by SpaceX and is being rebranded as Grok Build, Le Chat was renamed Vibe, and Google is retiring
Gemini Code Assist – this tool and DeepSeek Chat, whose underlying model no official page names,
are therefore not included. Updating the graph is straightforward: a new model is described by
about seven triples (see the example in {{REF:lst:example}}), and the SHACL shapes check that the
new data are complete, well-formed and sourced.

## Statistics

The size of the ontology and of the knowledge graph is summarised in {{REF:tab:stats}} and the
number of instances per class in {{REF:tab:instances}}. All classes and all properties are used
in the data.

{{TABLE:tab:stats|Size of the ontology and of the knowledge graph}}

{{STATS_SUMMARY}}

{{TABLE:tab:instances|Number of instances per class}}

{{STATS_CLASSES}}

{{REF:lst:example}} shows an example of the data – a tool, one of its models and a benchmark
result of the model, each with its sources.

{{LISTING:lst:example|Example triples of the knowledge graph (Turtle)}}

```turtle
aid:ClaudeCode a ait:AITool ;
    rdfs:label "Claude Code" ;
    ait:providedBy aid:Anthropic ;
    ait:poweredBy aid:ClaudeFable52 , aid:ClaudeOpus55 , aid:ClaudeSonnet55 ;
    ait:supportsTask aid:CodeGeneration ;
    ait:integratesWith aid:CLI , aid:VSCode , aid:JetBrains , aid:DesktopApp , aid:WebApp ;
    ait:hasPricingPlan aid:ClaudePro , aid:ClaudeMax , aid:ClaudeUltra , aid:ClaudeTeam ;
    dcterms:source <https://code.claude.com/docs/en/overview> , <https://claude.com/pricing> .

aid:ClaudeOpus55 a ait:AIModel ;
    rdfs:label "Claude Opus 5.5" ;
    ait:developedBy aid:Anthropic ;
    ait:releaseDate "2026-09-22"^^xsd:date ;
    ait:contextWindow 1000000 ;
    ait:hasLicense aid:Proprietary ;
    ait:derivedFrom aid:ClaudeOpus5 ;
    dcterms:source <https://platform.claude.com/docs/en/models/opus-5-5/overview> .

aid:R_AA_ClaudeOpus55 a ait:BenchmarkResult ;
    ait:evaluatedModel aid:ClaudeOpus55 ;
    ait:onBenchmark aid:AAIntelligenceIndex ;
    ait:score 59.12 ;
    dcterms:source <https://artificialanalysis.ai/models/claude-opus-5-5> .
```

A second file, `data/ai-tools-data-invalid.ttl`, contains five intentionally broken resources
used to test the SHACL shapes (Section 5.5).

# SPARQL queries

All queries (Harris & Seaborne, 2013) are stored in the directory `queries/` and were executed
with RDFLib over the union of the ontology and the data. The results are inserted into this
chapter automatically by the build script. The prefixes in {{REF:lst:prefixes}} are declared in
every query file and are omitted from the listings for brevity. All prices in the results are in
USD unless a currency is given.

{{LISTING:lst:prefixes|Prefixes used in all queries}}

```sparql
PREFIX ait:  <https://otavlna.github.io/4iz444-ai-tools-kg/ontology#>
PREFIX aid:  <https://otavlna.github.io/4iz444-ai-tools-kg/data/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd:  <http://www.w3.org/2001/XMLSchema#>
```

## CQ1: Coding tools available in Visual Studio Code

The query ({{REF:lst:cq01}}) combines a task, an integration and property paths to the name of
the provider and to the prices of the plans; paid plans are kept by `FILTER` and the cheapest one
is found with `MIN`.

{{QUERY:cq01}}

{{RESULT:cq01}}

Four tools satisfy both conditions ({{REF:tab:cq01}}). GitHub Copilot is the cheapest entry
point at 10 USD per month, followed by Vibe at 14.99 USD; OpenAI Codex and Claude Code start at
20 USD. Cursor is not listed because it is a stand-alone editor (a desktop application) rather
than a VS Code extension; chat assistants such as ChatGPT generate code but do not integrate into
the IDE.

## CQ2: Price and performance of coding tools

The query ({{REF:lst:cq02}}) has two aggregating sub-queries. The first finds, for every tool that
supports code generation, the best Intelligence Index score among its models (`MAX`); the outer
query joins it back to the results to find which model reaches the score. The second, inside
`OPTIONAL`, finds the cheapest paid plan (`MIN`); it is empty for tools that are available only
for free.

{{QUERY:cq02}}

{{RESULT:cq02}}

GitHub Copilot, Claude, Claude Code and Cursor all offer Claude Fable 5.2, the best-scoring model
in the graph ({{REF:tab:cq02}}), and GitHub Copilot has the lowest entry price (10 USD). The
comparison has an important limitation: the graph does not model which models are available in
which plan, and the cheapest plans often do not include the best model or limit its use – for
example, GitHub Copilot gives access to all models only from the Pro+ plan (39 USD), and Gemini 4
Neon requires Google AI Pro (19.99 USD) rather than the cheapest paid plan Google AI Plus. The
query therefore answers "what is the lowest price at which the tool can be paid for", and the
user has to check the plan of the chosen model. ChatGPT uses GPT-6 Sol by default, which scores
clearly lower than the newest GPT-6.2 models in Codex; Ollama and Vibe run open-weights models,
which are far behind on this index (see CQ4).

## CQ3: Free tools running on open-weights models

The query ({{REF:lst:cq03}}) joins tools, pricing plans with a price of 0 and models whose licence
has `ait:openWeights true`; the property path `ait:hasLicense/ait:openWeights` reaches the flag in
one step. The inner sub-query removes duplicates and sorts the models, so that `GROUP_CONCAT`
lists them alphabetically.

{{QUERY:cq03}}

{{RESULT:cq03}}

Two tools can be used free of charge with open-weights models ({{REF:tab:cq03}}). Ollama runs
open models of three different providers – gpt-oss-120b, which shows that even OpenAI publishes
open weights, Mistral Medium 3.5 and DeepSeek-V4.1-Flash (the last one only through Ollama's
cloud). Vibe, the assistant of Mistral AI, now runs only on models whose weights Mistral
publishes, Mistral Medium 3.5 and Mistral Large 4.

## CQ4: Open-weights versus closed models

The score of each result is linked to the openness of the model's licence through the property
path `ait:evaluatedModel/ait:hasLicense/ait:openWeights` ({{REF:lst:cq04}}); the results are
grouped by benchmark and openness and aggregated with `COUNT`, `AVG` and `MAX`. Grouping by
benchmark keeps the query correct when further benchmarks are added to the graph.

{{QUERY:cq04}}

{{RESULT:cq04}}

Closed models are far ahead on the Intelligence Index ({{REF:tab:cq04}}): their average is
55.9 points, more than three times the average of open-weights models (16.7). The best open model,
DeepSeek-V4.1-Flash (32.40), scores below all closed frontier models in the graph. The gap is
much larger than a year earlier, when open models were close to closed ones on older benchmarks
such as MMLU; the current index rewards long agentic tasks, in which the frontier closed models
excel. With four open models the comparison is indicative.

## CQ5: Average price of paid plans per provider

Because one plan can be linked to several tools of the same provider (for example ChatGPT Plus to
ChatGPT and Codex), the inner sub-query ({{REF:lst:cq05}}) first selects `DISTINCT` (provider,
plan) pairs; the outer query aggregates them with `COUNT`, `AVG`, `MIN` and `MAX` and rounds the
average to two decimal places.

{{QUERY:cq05}}

{{RESULT:cq05}}

The averages in {{REF:tab:cq05}} are dominated by premium tiers: OpenAI has the highest average
(169 USD) because of its three Pro tiers of up to 500 USD, and Perplexity, Anthropic and Anysphere
(Cursor) each have a tier for 200 USD. The entry-level paid tier costs almost universally 20 USD;
cheaper entry points are offered only by Google (Google AI Plus, 4.99 USD), GitHub and Midjourney
(10 USD) and Mistral (14.99 USD). Prices in different currencies would never be averaged together,
because the currency is part of the grouping.

## CQ6: Tools built on models of other providers

The key condition of the query ({{REF:lst:cq06}}) is `FILTER (?tp != ?mp)`: the provider of the
tool differs from the developer of the model. The external models are counted with
`COUNT(DISTINCT)` and their developers listed with `GROUP_CONCAT`.

{{QUERY:cq06}}

{{RESULT:cq06}}

Four tools have no in-house models at all ({{REF:tab:cq06}}). GitHub Copilot and Perplexity
depend on the same three labs (OpenAI, Anthropic, Google), which illustrates how concentrated the
model layer of the market is – these tools compete on the product, not on the model. Cursor no
longer offers OpenAI models among its main models since it became part of SpaceX, and Ollama
depends on three providers that publish open weights.

## CQ7: Model lineage

The transitive relation `ait:derivedFrom` is followed with the property path `ait:derivedFrom+`
({{REF:lst:cq07}}). The difference of two `xsd:date` values is an `xsd:duration` (for example
`P130D`), from which the number of days is extracted with the string functions `STR` and `REPLACE`
and cast to an integer.

{{QUERY:cq07}}

{{RESULT:cq07}}

The data assert only the direct predecessors (for example Opus 5.5 → Opus 5 → Opus 4.8 →
Opus 4.7 → Opus 4.6), but the property path returns the whole chain ({{REF:tab:cq07}}). Both
lineages show how fast the market moves: four consecutive releases followed each other within
about seven months, with intervals of 42–70 days in the Claude Opus line and 7–77 days in the
GPT Sol line.

# SHACL validation

The shapes (Knublauch & Kontokostas, 2017) are stored in `shacl/shapes.ttl` and were validated
with pySHACL. There are four node shapes S1–S4, one for each class that carries the data the
queries depend on: tools, models, pricing plans and benchmark results. All four require the
source of the data (`dcterms:source`), and shape S2 combines core constraints with a SPARQL-based
constraint.

## S1 AIToolShape

Every tool has a name of type `xsd:string`, exactly one provider (`sh:minCount 1` and
`sh:maxCount 1`, value of class `ait:Provider`), at least one model, task, integration and
pricing plan of the right class, and at least one source given as an IRI (`sh:nodeKind sh:IRI`)
({{REF:lst:AIToolShape}}). Without these values a tool would
silently disappear from the results of the selection questions CQ1–CQ3.

{{SHAPE:AIToolShape}}

## S2 AIModelShape

Every model has exactly one developer, exactly one release date of type `xsd:date` and exactly one
licence, and at least one source. The context window is optional, because image generation models do not have one, but
when present it must be a single positive integer (`sh:minExclusive 0`). In addition, a model
cannot have been released before a model it is derived from. This temporal rule compares values
of two different nodes and cannot be expressed with core SHACL constraints, so a
`sh:SPARQLConstraint` is used; every row returned by its `SELECT` query is reported as a violation
({{REF:lst:AIModelShape}}).

{{SHAPE:AIModelShape}}

## S3 PricingPlanShape

Every plan has exactly one non-negative decimal price, and the currency must be one of the
supported codes, expressed with `sh:in ("USD" "EUR")`; the source of the price is required
({{REF:lst:PricingPlanShape}}).

{{SHAPE:PricingPlanShape}}

## S4 BenchmarkResultShape

Every result refers to exactly one model and one benchmark and has exactly one decimal score in
the interval [0, 100], expressed with `sh:minInclusive` and `sh:maxInclusive`, and states its
source ({{REF:lst:BenchmarkResultShape}}).

{{SHAPE:BenchmarkResultShape}}

## Validation results

The valid knowledge graph (`data/ai-tools-data.ttl`) conforms to all shapes:
{{SHACL_VALID}}

To test the shapes, the knowledge graph was validated together with the file
`data/ai-tools-data-invalid.ttl`. It contains five broken resources: a tool without a provider,
task, integration, pricing plan and source that is "powered by" a provider instead of a model, a
model with a string release date, a negative context window, no licence and no source, a model
released before the model it is derived from, a plan with a negative price in an unsupported
currency (CZK) whose source is a string instead of an IRI, and a benchmark result with a score of
112.5 and no benchmark. The violations found are listed in
{{REF:tab:shacl}}.

{{TABLE:tab:shacl|SHACL violations found in the intentionally invalid data}}

{{SHACL_INVALID}}

Every intentionally introduced error was detected by the expected shape and constraint component,
and the valid data conform to all shapes. This shows that the shapes are neither too weak nor too
strict for the real data.

# Conclusion {-}

The goal of the work – to design and build a knowledge graph of AI tools that answers practical
selection and market-analysis questions – was achieved. We designed an ontology with 9 classes,
16 properties and OWL axioms, populated it with a knowledge graph of about 730 triples describing
the market as of 1 December 2026, in which every fact states its source, answered seven
competency questions in SPARQL and validated the data with four SHACL shapes.

The most valuable modelling decisions were the separation of tools from models and the modelling
of benchmark results and pricing plans as separate nodes. Together they answer the question a user
actually asks when choosing a tool – what it costs and how good the model behind it is (CQ2). The
queries showed, for example, that the best-scoring model is available in four different tools,
that third-party tools such as GitHub Copilot and Perplexity rely on the models of the same three
providers, and that open-weights models are far behind the closed frontier models on the current
independent benchmark.

**Limitations.** The graph is a snapshot and will age quickly; it links each tool only to its main
models and does not model which models are available in which plan or the usage limits of the
plans; the benchmark scores use the best available reasoning setting of each model; and a few
prices (Perplexity Pro, Midjourney) come from secondary sources, because the official pages could
not be opened automatically.

**Future work.** A natural next step would be to populate the graph automatically from
structured sources (vendor pricing pages, Artificial Analysis, Hugging Face model cards and
Wikidata) using YARRRML or RML mappings, to track prices and scores over time, and to model the
models available in each plan.

# References {-}

Beckett, D., Berners-Lee, T., Prud'hommeaux, E., & Carothers, G. (2014). *RDF 1.1 Turtle: Terse RDF triple language* (W3C Recommendation). World Wide Web Consortium. https://www.w3.org/TR/turtle/

DCMI Usage Board. (2020). *DCMI metadata terms*. Dublin Core Metadata Initiative. https://www.dublincore.org/specifications/dublin-core/dcmi-terms/

Grüninger, M., & Fox, M. S. (1995). Methodology for the design and evaluation of ontologies. In *Proceedings of the Workshop on Basic Ontological Issues in Knowledge Sharing, IJCAI-95*. Montreal, Canada.

Guha, R. V., Brickley, D., & Macbeth, S. (2016). Schema.org: Evolution of structured data on the web. *Communications of the ACM, 59*(2), 44–51. https://doi.org/10.1145/2844544

Artificial Analysis. (2026). *Intelligence benchmarking methodology* (Intelligence Index v5.0.2). Retrieved December 1, 2026, from https://artificialanalysis.ai/methodology/intelligence-benchmarking

Harris, S., & Seaborne, A. (Eds.). (2013). *SPARQL 1.1 query language* (W3C Recommendation). World Wide Web Consortium. https://www.w3.org/TR/sparql11-query/

Hogan, A., Blomqvist, E., Cochez, M., d'Amato, C., de Melo, G., Gutierrez, C., Kirrane, S., Labra Gayo, J. E., Navigli, R., Neumaier, S., Ngonga Ngomo, A.-C., Polleres, A., Rashid, S. M., Rula, A., Schmelzeisen, L., Sequeda, J., Staab, S., & Zimmermann, A. (2021). Knowledge graphs. *ACM Computing Surveys, 54*(4), Article 71. https://doi.org/10.1145/3447772

Knublauch, H., & Kontokostas, D. (Eds.). (2017). *Shapes Constraint Language (SHACL)* (W3C Recommendation). World Wide Web Consortium. https://www.w3.org/TR/shacl/

Noy, N., & Rector, A. (Eds.). (2006). *Defining n-ary relations on the Semantic Web* (W3C Working Group Note). World Wide Web Consortium. https://www.w3.org/TR/swbp-n-aryRelations/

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
| `queries/*.rq` | SPARQL queries CQ1–CQ7 |
| `shacl/shapes.ttl` | SHACL shapes S1–S4 |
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
| Ontology | Claude Code (Anthropic) | Proposing several alternative versions of the ontology over multiple iterations; drafting classes, properties, axioms and documentation. | Joint design by both authors: iterative prompting, evaluation of the alternative versions and choice of the final ontology. |
| Data | Claude Code (Anthropic) | Research of the current data with web search (several research agents), each value with the URL of its source; conversion into Turtle. | Decision on the scope and the snapshot date, choice of the independent benchmark, review of the data and the sources. |
| SPARQL queries and SHACL shapes | Claude Code (Anthropic) | Drafting the queries for the competency questions and the shapes. | Review of the competency questions and of the query results. |
| Build scripts | Claude Code (Anthropic) | Generating the source code of the build pipeline. | Running and checking the pipeline. |
| Text of the report | Claude Code (Anthropic) | Drafting and language editing of the text. | Review and corrections of the text. |
| Review of the work | Codex (OpenAI) | Automated review of the report and the data, which identified inaccuracies. | Evaluation of the findings and their correction. |

## Contribution of team members

The contribution of the individual team members is summarised in {{REF:tab:team}}.

{{TABLE:tab:team|Contribution of team members}}

| Team member | Contribution |
|---|---|
| Ota Vlna | Coordination of the work; joint design of the ontology with Matěj Fadrhons (with Claude Code); generation and review of the data, queries and shapes; repository and build pipeline; text of the report. |
| Matěj Fadrhons | Choice of the domain and of the core classes; joint design of the ontology with Ota Vlna (with Claude Code); preparation of the presentation; review of the report and the data. |

## Sources of the data

{{REF:tab:sources}} lists all pages cited by `dcterms:source` in the knowledge graph, with the
resources that cite them. All pages were accessed on 1 December 2026. The table is generated from
the data by the build script.

{{TABLE:tab:sources|Sources of the data}}

{{SOURCES}}
