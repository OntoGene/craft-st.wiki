The sequence classifiers are trained on input represented in the verticalised CoNLL format.
This format cannot represent discontinuous or overlapping spans.

Pyysalo's standoff2conll conversion suite offers different strategies for transferring the annotations to contiguous, non-overlapping spans.
This experiment measures the effect of three strategies for resolving discontinuous annotations.

* *full-span:* include intervening tokens
* *last-span:* reduce to the last sub-span
* *first-span:* reduce to the first sub-span (added functionality)

The [strategy for resolving overlaps](Overlap-Rule) was fixed to the default (*keep-longer*).
Typically, discontinuous spans coincide with overlapping annotations (ellipsis construction), which can lead to omitting an annotation completely (see the example at the bottom).

In all cases, the ground-truth data were converted to CoNNL format with the respective option, then converted back to standoff and evaluated with the official suite.

| F1        | full-span | last-span | first-span |
| ---       | --------- | --------- | ---------- |
| CHEBI     | 0.9972    | 0.9974    | 0.998      |
| CL        | 0.9574    | 0.9692    | 0.972      |
| GO_BP     | 0.9587    | 0.957     | 0.9626     |
| GO_CC     | 0.9801    | 0.9785    | 0.9813     |
| GO_MF     | 0.9974    | 0.9974    | 0.9974     |
| MOP       | 0.9967    | 0.9967    | 0.9967     |
| NCBITaxon | 0.9995    | 0.9996    | 0.9996     |
| PR        | 0.9619    | 0.9618    | 0.9627     |
| SO        | 0.9816    | 0.9825    | 0.9831     |
| UBERON    | 0.9776    | 0.978     | 0.9798     |

| SER       | full-span | last-span | first-span |
| ---       | --------- | --------- | ---------- |
| CHEBI     | 0.0039    | 0.0032    | 0.0024     |
| CL        | 0.063     | 0.0493    | 0.03       |
| GO_BP     | 0.05      | 0.0479    | 0.0404     |
| GO_CC     | 0.0229    | 0.0242    | 0.0193     |
| GO_MF     | 0.0026    | 0.0026    | 0.0026     |
| MOP       | 0.0033    | 0.0033    | 0.0033     |
| NCBITaxon | 0.0008    | 0.0006    | 0.0005     |
| PR        | 0.0438    | 0.0425    | 0.0423     |
| SO        | 0.0212    | 0.0192    | 0.0175     |
| UBERON    | 0.0274    | 0.025     | 0.0217     |

## Example

**standoff/16870721.bionlp** (ground-truth)
```txt
T1	CL:0002322 39 41;54 59	ES ... cells
T2	CL:0002371 46 59	somatic cells
```

**full-span/16870721.conll**
```txt
ES	39	41	B-CL:0002322
and	42	45	I-CL:0002322
somatic	46	53	I-CL:0002322
cells	54	59	E-CL:0002322
```

**last-span/16870721.conll**
```txt
ES	39	41	O
and	42	45	O
somatic	46	53	B-CL:0002371
cells	54	59	E-CL:0002371
```

**first-span/16870721.conll**
```txt
ES	39	41	S-CL:0002322
and	42	45	O
somatic	46	53	B-CL:0002371
cells	54	59	E-CL:0002371
```
