# PGA-NG

PGA-NG is a Python wrapper for PGA (Plastid Genome Annotator) v2.0. It provides a convenient command-line interface for annotating plastid genomes using reference-based annotation transfer.

## Description

PGA-NG extracts annotations from reference GenBank files and transfers them to target plastid genome sequences. The tool performs sequence similarity searches using BLAST to identify homologous genes and annotate the target genome accordingly.

## Requirements

- Windows
- Perl (included in distribution)
- BLAST+ (included in distribution)
- UPX (optional, for compression)

## Installation

### From Executable

Download `PGA-NG.zip` from the releases page. No installation required.

## Usage

```bash
PGA-NG.exe -r <reference_dir> -t <target_dir> [options]
```

### Required Arguments

| Short  | Long            | Description                                  |
| ------ | --------------- | -------------------------------------------- |
| `-r` | `--reference` | Directory containing reference GenBank files |
| `-t` | `--target`    | Directory containing target FASTA sequences  |

### Optional Arguments

| Short  | Long             | Default  | Description                   |
| ------ | ---------------- | -------- | ----------------------------- |
| `-i` | `--ir`         | 1000     | Inverted repeat length        |
| `-p` | `--pidentity`  | 40       | Minimum percent identity      |
| `-l` | `--link`       | Y        | Linkage of scaffolds (Y/N)    |
| `-d` | `--redundancy` | N        | Remove redundancy (Y/N)       |
| `-q` | `--qcoverage`  | 0.5,2.0  | Query coverage range          |
| `-o` | `--out`        | gb       | Output directory name         |
| `-f` | `--form`       | circular | Genome form (circular/linear) |
| `-w` | `--warning`    | warning  | Warning file prefix           |
| `-h` | `--help`       |          | Show help message             |

### Example

```bash
# Basic usage
PGA-NG.exe -r reference -t target

# With custom parameters
PGA-NG.exe -r reference -t target -i 1500 -p 50 -o my_output
```

## Output

The program creates an output directory (default: `gb/`) containing:

- Annotated genome files
- Log files
- Warning reports

## License

PGA v2.0 Copyright (C) 2023 Xiao-Jian Qu
Email: quxiaojian@sdnu.edu.cn

## Author

PGA-NG wrapper created for convenient execution of PGA v2.0 on Windows systems.
