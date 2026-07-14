# MSA-Indel-Statistics

A lightweight Python tool for computing insertion, deletion, mismatch, and sequence identity statistics from a multiple sequence alignment (MSA) in FASTA format.

The last sequence in the alignment is treated as the reference sequence, and all preceding sequences are compared against it.

---

## Features

- Counts matches
- Counts mismatches
- Counts inserted bases
- Counts deleted bases
- Counts insertion events
- Counts deletion events
- Calculates sequence identity
- Supports multiple aligned sequences
- Simple command-line interface

---

## Workflow

```text
              Input
                 │
                 ▼
      Multiple Sequence Alignment
             (FASTA format)
                 │
                 ▼
         Read Alignment File
                 │
                 ▼
      Select Last Sequence as
          Reference Genome
                 │
                 ▼
 Compare Every Sequence Position-by-Position
                 │
      ┌──────────┼──────────┐
      │          │          │
      ▼          ▼          ▼
   Match     Mismatch      Gap
                              │
                 ┌────────────┴────────────┐
                 ▼                         ▼
          Insertion Detection      Deletion Detection
                 │                         │
                 └────────────┬────────────┘
                              ▼
                   Count Indel Events
                              │
                              ▼
                 Calculate Identity (%)
                              │
                              ▼
                     Print Statistics
```

---

## Requirements

- Python ≥ 3.8
- Biopython

Install dependencies:

```bash
pip install biopython
```

---

## Usage

```bash
python indel_statistics.py alignment.fasta
```

---

## Input

```text
>Sample1
ATCGATCGATCG

>Sample2
ATCGA-CGATCG

>Reference
ATCGATCGATCG
```

The **last sequence** is automatically used as the reference.

---

## Output

| Sequence | Match | Mismatch | Ins Bases | Del Bases | Ins Events | Del Events | Identity |
|-----------|------:|---------:|----------:|----------:|-----------:|-----------:|---------:|
| Sample1 | 120 | 2 | 1 | 3 | 1 | 2 | 96.8% |

---

## Author

Chandrajeet

## License

MIT License
