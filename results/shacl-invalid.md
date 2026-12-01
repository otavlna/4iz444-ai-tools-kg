**Conforms:** `false` — 16 violation(s).

| Focus node | Shape | Path | Constraint | Message |
|---|---|---|---|---|
| BadModel | S2 | ait:contextWindow | sh:MinExclusive | The context window must be a single positive integer (number of tokens). |
| BadModel | S2 | ait:hasLicense | sh:MinCount | An AI model must have exactly one licence. |
| BadModel | S2 | ait:releaseDate | sh:Datatype | An AI model must have exactly one release date of type xsd:date. |
| BadModel | S2 | dcterms:source | sh:MinCount | An AI model must state at least one source (dcterms:source) as an IRI. |
| BadModel_TimeTravel | S2 | (SPARQL) | sh:SPARQL | Model aid:BadModel_TimeTravel (released 2024-01-01) is derived from aid:ClaudeOpus55, which was released later (2026-09-22). |
| BadPlan | S3 | ait:currency | sh:In | The currency must be one of the supported ISO 4217 codes: USD, EUR. |
| BadPlan | S3 | ait:monthlyPrice | sh:MinInclusive | A pricing plan must have exactly one non-negative monthly price (xsd:decimal). |
| BadPlan | S3 | dcterms:source | sh:NodeKind | A pricing plan must state at least one source (dcterms:source) as an IRI. |
| BadResult | S4 | ait:onBenchmark | sh:MinCount | A benchmark result must refer to exactly one benchmark. |
| BadResult | S4 | ait:score | sh:MaxInclusive | A benchmark score must be a single decimal between 0 and 100. |
| BadTool | S1 | ait:hasPricingPlan | sh:MinCount | An AI tool must have at least one pricing plan. |
| BadTool | S1 | ait:integratesWith | sh:MinCount | An AI tool must be available through at least one ait:Integration. |
| BadTool | S1 | ait:poweredBy | sh:Class | An AI tool must be powered by at least one ait:AIModel. |
| BadTool | S1 | ait:providedBy | sh:MinCount | An AI tool must have exactly one provider of type ait:Provider. |
| BadTool | S1 | ait:supportsTask | sh:MinCount | An AI tool must support at least one ait:Task. |
| BadTool | S1 | dcterms:source | sh:MinCount | An AI tool must state at least one source (dcterms:source) as an IRI. |
