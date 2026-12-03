**Conforms:** `false` — 27 violation(s).

| Focus node | Shape | Path | Constraint | Message |
|---|---|---|---|---|
| BadModel | S2 | ait:contextWindow | sh:MinExclusive | The context window must be a single positive integer (number of tokens). |
| BadModel | S2 | ait:hasLicense | sh:MinCount | An AI model must have exactly one licence. |
| BadModel | S2 | ait:hasLicense/ait:openWeights | sh:MinCount | The licence of an AI model must state whether the weights are open (one xsd:boolean value of ait:openWeights). |
| BadModel | S2 | ait:releaseDate | sh:Datatype | An AI model must have exactly one release date of type xsd:date, not after the snapshot date 2026-12-01. |
| BadModel | S2 | ait:releaseDate | sh:MaxInclusive | An AI model must have exactly one release date of type xsd:date, not after the snapshot date 2026-12-01. |
| BadModel | S2 | dcterms:source | sh:MinCount | An AI model must state at least one source (dcterms:source) as an IRI. |
| BadModel_Future | S2 | (SPARQL) | sh:SPARQL | Model aid:BadModel_Future (released 2027-03-01) is derived from aid:BadModel_Future, which was not released earlier (2027-03-01). |
| BadModel_Future | S2 | ait:hasLicense/ait:openWeights | sh:MinCount | The licence of an AI model must state whether the weights are open (one xsd:boolean value of ait:openWeights). |
| BadModel_Future | S2 | ait:releaseDate | sh:MaxInclusive | An AI model must have exactly one release date of type xsd:date, not after the snapshot date 2026-12-01. |
| BadModel_TimeTravel | S2 | (SPARQL) | sh:SPARQL | Model aid:BadModel_TimeTravel (released 2024-01-01) is derived from aid:ClaudeOpus55, which was not released earlier (2026-09-22). |
| BadPlan | S3 | (SPARQL) | sh:SPARQL | Plan aid:BadPlan includes model aid:ClaudeFable52, which no tool offering the plan is powered by. |
| BadPlan | S3 | ait:currency | sh:In | The currency must be one of the currencies used in the catalogue: USD, EUR. |
| BadPlan | S3 | ait:monthlyPrice | sh:MinInclusive | A pricing plan must have exactly one non-negative monthly price (xsd:decimal). |
| BadPlan | S3 | dcterms:source | sh:NodeKind | A pricing plan must state at least one source (dcterms:source) as an IRI. |
| BadPlan | S3 | rdfs:label | sh:MaxCount | A pricing plan must have exactly one name (rdfs:label of type xsd:string). |
| BadResult | S4 | ait:onBenchmark | sh:MinCount | A benchmark result must refer to exactly one benchmark. |
| BadResult | S4 | ait:onBenchmark/rdfs:label | sh:MinCount | The benchmark of a result must have exactly one name (rdfs:label). |
| BadResult | S4 | ait:score | sh:MaxInclusive | A benchmark score must be a single decimal between 0 and 100. |
| BadResult_Duplicate | S4 | (SPARQL) | sh:SPARQL | Model aid:ClaudeFable52 has more than one result on benchmark aid:AAIntelligenceIndex (also aid:R_AA_ClaudeFable52). |
| BadTool | S1 | ait:hasPricingPlan | sh:MinCount | An AI tool must have at least one pricing plan. |
| BadTool | S1 | ait:integratesWith | sh:MinCount | An AI tool must be available through at least one ait:Integration. |
| BadTool | S1 | ait:poweredBy | sh:Class | An AI tool must be powered by at least one ait:AIModel. |
| BadTool | S1 | ait:providedBy | sh:MinCount | An AI tool must have exactly one provider of type ait:Provider. |
| BadTool | S1 | ait:providedBy/rdfs:label | sh:MinCount | The provider of an AI tool must have exactly one name (rdfs:label). |
| BadTool | S1 | ait:supportsTask | sh:MinCount | An AI tool must support at least one ait:Task. |
| BadTool | S1 | dcterms:source | sh:MinCount | An AI tool must state at least one source (dcterms:source) as an IRI. |
| R_AA_ClaudeFable52 | S4 | (SPARQL) | sh:SPARQL | Model aid:ClaudeFable52 has more than one result on benchmark aid:AAIntelligenceIndex (also aid:BadResult_Duplicate). |
