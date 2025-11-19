# YAML Configuration Documentation

This document describes the YAML configuration file used for sequence alignment and processing with UMI (Unique Molecular Identifier) handling.

## Overview

This configuration file defines parameters for aligning sequencing reads to reference sequences, with support for UMI extraction and cell barcode identification.

## Top-Level Configuration

### `merge`
- **Value**: `"Align"`
- **Description**: Specifies the merge strategy for processing reads

### `known_strand`
- **Value**: `true`
- **Description**: Indicates that the strand orientation is known and should be considered during alignment

## Reads Configuration

The `reads` section defines the orientation of paired-end reads:

### Read 1
```yaml
- !Read1
  orientation: Forward
```
- **Type**: Read1
- **Orientation**: Forward strand

### Read 2
```yaml
- !Read2
  orientation: ReverseComplement
```
- **Type**: Read2
- **Orientation**: Reverse complement strand

## References Configuration

The `references` section defines reference sequences and their associated targets and UMI configurations.

### `shorter_reference`

#### Sequence
A DNA sequence string containing the reference template with UMI placeholder symbols (0, 1, 2):
```
AAGCAGTGGTATCAACGCAGAGTACATGGGCCAGGAAGTACTCGAGTACTTCCTGGACATGTCCTGTCATCTTAGCTAAGATGACAGGTACATC222222222222TCGAACTTGGCTCATCCAGTATCCGCTTTAAGGCCGGTCCTAGCAA1111111111110000000000000000
```

#### Targets
- **Target 1**: `"CCAGGAAGTACTCGAGTACTTCCTGG"`
- **Target 2**: `"CCTGTCATCTTAGCTAAGATGACAGG"`

Both targets are of type `Cas9ABEPalindrome`, suggesting these are palindromic sequences for CRISPR Cas9 base editing applications.

## UMI Configurations

Three UMI types are defined for molecular barcoding and cell identification:

### 1. Cell ID (`cell_id`)

| Parameter | Value | Description |
|-----------|-------|-------------|
| `symbol` | `'0'` | Position marker in reference sequence |
| `sort_type` | `"KnownTag"` | Uses predefined barcode list |
| `file` | `/dartfs/rc/lab/M/McKennaLab/projects/...` | Path to barcode whitelist file |
| `length` | `16` | Barcode length in nucleotides |
| `order` | `0` | Processing order (first) |
| `max_distance` | `2` | Maximum edit distance for matching |
| `levenshtein_distance` | `False` | Uses Hamming distance instead |

**Purpose**: Identifies individual cells using a known set of barcodes with error correction.

### 2. Cell UMI (`cell_umi`)

| Parameter | Value | Description |
|-----------|-------|-------------|
| `symbol` | `'1'` | Position marker in reference sequence |
| `sort_type` | `"DegenerateTag"` | Random/degenerate sequence |
| `length` | `12` | UMI length in nucleotides |
| `order` | `1` | Processing order (second) |
| `max_distance` | `1` | Maximum edit distance for clustering |
| `maximum_subsequences` | `250000` | Maximum unique UMIs to track |

**Purpose**: Unique molecular identifier for deduplication and molecule counting.

### 3. Static ID (`static_id`)

| Parameter | Value | Description |
|-----------|-------|-------------|
| `symbol` | `'2'` | Position marker in reference sequence |
| `sort_type` | `"DegenerateTag"` | Random/degenerate sequence |
| `length` | `12` | UMI length in nucleotides |
| `order` | `2` | Processing order (third) |
| `max_distance` | `2` | Maximum edit distance for clustering |
| `maximum_subsequences` | `500000` | Maximum unique UMIs to track |

**Purpose**: Additional molecular identifier, possibly for lineage tracing or batch identification.

## File Paths

The configuration references an external barcode file:
```
/dartfs/rc/lab/M/McKennaLab/projects/Maryam/2024_04_07_cancer_single_cell/lineage/2025_10_29_reanalysis/translated_barcodes_RC.txt
```

This file contains the whitelist of valid cell barcodes (reverse complemented).

## Usage Notes

- UMI symbols (0, 1, 2) in the reference sequence indicate where each UMI type should be extracted
- The processing order determines the sequence of UMI extraction and matching
- Error correction parameters (`max_distance`) allow for sequencing errors while maintaining specificity
- The `maximum_subsequences` parameters prevent memory overflow when tracking UMIs