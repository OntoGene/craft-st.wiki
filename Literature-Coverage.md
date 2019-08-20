Batch annotation of Medline (~27 M abstracts) + PMC OA (~0.7 M full-text articles), using OGER with the CRAFT ontologies.

The resulting statistics are manually examined for high-frequency false-positives.

The experiments show that a considerable portion of the concepts found in the ontologies are not mentioned in the literature (at least not using one of the synonyms listed in the ontologies).

|            | CHEBI | CL   | GO_BP | GO_CC | GO_MF | MOP  | NCBITaxon | PR     | SO   | UBERON |
| ---------- | ----: | ---: | ----: | ----: | ----: | ---: | --------: | -----: | ---: | -----: |
| literature | 30463 | 1282 | 12247 | 2467  | 5     | 1287 | 162748    | 59535  | 1474 | 8902   |
| ontology   | 58156 | 2067 | 28373 | 3879  | 5     | 3573 | 1167337   | 212975 | 2052 | 13063  |

Download term statistics: [by-onto.zip](uploads/by-onto.zip)