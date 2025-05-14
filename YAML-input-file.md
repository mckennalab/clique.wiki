### YAML Configuration File Documentation

The YAML input file sets up the reference sequences...

#### General Structure

The YAML file is expected to contain configuration data for the `SequenceLayoutDesign` struct, primarily focusing on sequence layout in sequencing reads. The key components in the file include settings for merge strategies, read positions, and UMI (Unique Molecular Identifier) configurations.

# Sequence Layout YAML Configuration

This document describes the YAML configuration format used to define sequence layouts for read processing.

## Overview

The sequence layout configuration is used to specify how to extract information from sequencing reads, including UMIs (Unique Molecular Identifiers) and target sequences. This configuration is specific to each sequencing platform and type (e.g., 10X, sci, etc.).

## Configuration Structure

### Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `aligner` | String | Optional | Specifies which alignment tool to use |
| `merge` | Enum | Optional | Strategy to merge reads: `Align`, `Concatenate`, or `ConcatenateBothForward` |
| `reads` | Array | Required | Defines the read positions required for this configuration |
| `known_strand` | Boolean | Required | Indicates whether the strand orientation is known |
| `references` | Map | Required | Contains reference records (key is reference name) |

### Read Positions

The `reads` field contains an array of read positions, which can be one of:

- `Read1`: First read
- `Read2`: Second read
- `Index1`: First index read
- `Index2`: Second index read
- `Spacer`: A spacer sequence

Read position entries can include:
- `chain_align`: Optional boolean indicating whether to chain alignment
- `orientation`: Orientation of the read (`Forward`, `Reverse`, `ReverseComplement`, or `Unknown`)
- `spacer_sequence`: For Spacer types, the actual sequence to use

### Reference Records

Each reference record contains:

| Field | Type | Description |
|-------|------|-------------|
| `sequence` | String | The reference sequence |
| `umi_configurations` | Map | UMI configurations (key is UMI name) |
| `targets` | Array | List of target sequence strings |
| `target_types` | Array | List of target types (must match length of targets) |

### UMI Configurations

Each UMI configuration contains:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `symbol` | Char | Required | Symbol used in the reference to mark this UMI |
| `file` | String | Optional | Path to file containing known sequences (one per line, no header) |
| `reverse_complement_sequences` | Boolean | Optional | Whether to reverse complement sequences from the file |
| `sort_type` | Enum | Required | Either `KnownTag` or `DegenerateTag` |
| `length` | Integer | Required | Length of the UMI sequence |
| `order` | Integer | Required | Order of UMIs (must be sequential starting at 0) |
| `pad` | Enum | Optional | Padding direction: `Left` or `Right` |
| `max_distance` | Integer | Required | Maximum edit distance for matching |
| `maximum_subsequences` | Integer | Optional | Maximum number of subsequences to consider |
| `max_gaps` | Integer | Optional | Maximum number of gaps allowed |
