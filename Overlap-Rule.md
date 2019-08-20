Similar to the [discontinuous spans](Discontinuous-Spans), overlapping annotations need to be resolved in the BioNLP-to-CoNLL conversion.
The standoff2conll script knows two strategies, *keep-longer* (default) and *keep-shorter*, which compare the length (in characters) of colliding spans in order to decide which to keep.

The effect of the two overlap rules was compared on the ground-truth annotations after a round-trip conversion (BioNLP–CoNLL–BioNLP).
For discontinuous spans, the *first-span* strategy was used.

| F1        | keep-longer | keep-shorter |
| --------- | ----------- | ------------ |
| CHEBI     | 0.998       | 0.9979       |
| CL        | 0.972       | 0.9706       |
| GO_BP     | 0.9626      | 0.9607       |
| GO_CC     | 0.9813      | 0.9811       |
| GO_MF     | 0.9974      | 0.9974       |
| MOP       | 0.9967      | 0.9967       |
| NCBITaxon | 0.9996      | 0.9996       |
| PR        | 0.9627      | 0.9624       |
| SO        | 0.9831      | 0.9829       |
| UBERON    | 0.9798      | 0.9792       |

| SER       | keep-longer | keep-shorter |
| --------- | ----------- | ------------ |
| CHEBI     | 0.0024      | 0.0024       |
| CL        | 0.03        | 0.0314       |
| GO_BP     | 0.0404      | 0.0424       |
| GO_CC     | 0.0193      | 0.0195       |
| GO_MF     | 0.0026      | 0.0026       |
| MOP       | 0.0033      | 0.0033       |
| NCBITaxon | 0.0005      | 0.0005       |
| PR        | 0.0423      | 0.0426       |
| SO        | 0.0175      | 0.0178       |
| UBERON    | 0.0217      | 0.0222       |

The effect is small, but it's consistently in favor of *keep-longer*.
