### YAML Configuration File Documentation

The YAML input file sets up the reference sequences...

#### General Structure

The YAML file is expected to contain configuration data for the `SequenceLayoutDesign` struct, primarily focusing on sequence layout in sequencing reads. The key components in the file include settings for merge strategies, read positions, and UMI (Unique Molecular Identifier) configurations.

#### Key Sections and Fields

1. **Aligner Strategy (`aligner`)**:
    - **Type**: String
    - **Description**: The aligner to use if the run includes alignment
    - **Options**: TODO
    - **Optional**: Yes

1. **Merge Strategy (`merge`)**:
    - **Type**: Enum (`MergeStrategy`)
    - **Description**: Specifies the strategy to merge molecular identifiers and sequences.
    - **Options**: `Align`, `Concatenate`, `ConcatenateBothForward`
    - **Optional**: Yes

2. **Read Positions (`reads`)**:
    - **Type**: Array of Enum (`ReadPosition`)
    - **Description**: Lists the read positions required for the configuration.
    - **Values**: `READ1`, `READ2`, `INDEX1`, `INDEX2`, `SPACER`
    - **Optional**: No

3. **UMI Configurations (`umi_configurations`)**:
    - **Type**: Mapping of `String` to `UMIConfiguration`
    - **Description**: Contains configurations for each UMI.
    - **Each UMI configuration includes**:
        - `name`: Base name of the UMI.
        - `read`: Read from which the UMI is extracted.
        - `start`: Starting position; relates to the reference if align is true, otherwise an offset.
        - `length`: Length of the sequence.
        - `file`: (Optional) File with known sequences for matching.
        - **Other settings like** `sort_type`, `max_distance`, `maximum_subsequences`, etc.
    - **Optional**: No

#### Example YAML Format

```yaml
merge: Align
reads:
  - READ1:
      chain_align: true
      orientation: Forward
  - READ2:
      chain_align: false
      orientation: Reverse
umi_configurations:
  cell_id:
    symbol: '*'
    file: 'path/to/file'
    reverse_complement_sequences: true
    sort_type: KnownTag
    length: 20
    order: 0
    pad: Left
    max_distance: 5
    maximum_subsequences: 3
