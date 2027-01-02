# Jellyfish

Jellyfish counts k-mers in DNA sequences and reports their frequencies as tables or histograms.

Jellyfish is developed by the [Jellyfish project](https://github.com/gmarcais/Jellyfish). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `jellyfish` · `2.3.1-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/jellyfish/2.3.1-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/jellyfish) and [GHCR](https://github.com/taffish/jellyfish/pkgs/container/jellyfish).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

Jellyfish 2.3.1 provides one multithreaded `jellyfish` executable. Its subcommands include `count` for k-mer counting, `query` and `dump` for retrieval, and `histo` and `stats` for summaries.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install jellyfish 2.3.1-r1
```

## Quick Start

Provide the uncompressed FASTA file `reads.fa` in a writable directory. Use a new output name for `reads.jf`.

```sh
taf-jellyfish-v2.3.1-r1 jellyfish count -m 21 -s 100M -t 8 -C -o reads.jf reads.fa
```

The canonical 21-mer counts are stored in `reads.jf`. Use `jellyfish stats` to inspect the database.

## Usage

Show TAFFISH wrapper help:

```sh
taf-jellyfish --help
```

Show upstream Jellyfish help and version:

```sh
taf-jellyfish jellyfish --help
taf-jellyfish jellyfish --version
taf-jellyfish jellyfish count --help
```

Count canonical 21-mers from FASTA or FASTQ:

```sh
taf-jellyfish jellyfish count -m 21 -s 100M -t 8 -C -o reads.jf reads.fa
```

Inspect the count database:

```sh
taf-jellyfish jellyfish stats reads.jf
taf-jellyfish jellyfish histo reads.jf > reads.histo.tsv
taf-jellyfish jellyfish dump -c reads.jf > reads.kmers.tsv
taf-jellyfish jellyfish query reads.jf ACGTACGTACGTACGTACGTA
```

Estimate memory for a count job:

```sh
taf-jellyfish jellyfish mem -m 31 --mem 8g
```

Read compressed FASTA/FASTQ through a pipe:

```sh
gunzip -c reads.fa.gz | taf-jellyfish jellyfish count -m 21 -s 100M -t 4 -C -o reads.jf /dev/fd/0
```

### Command-Mode Notes

This is a thin TAFFISH tool wrapper:

```taf
<taf-app:container:ghcr.io/taffish/jellyfish:2.3.1-r1>
jellyfish ::*ARGV*::
```

Because TAFFISH tool apps support automatic command mode, Jellyfish subcommands
should be run through the upstream executable name:

```sh
taf-jellyfish jellyfish count ...
taf-jellyfish jellyfish dump ...
```

Do not use:

```sh
taf-jellyfish count ...
```

`count`, `dump`, `histo`, and `query` are Jellyfish subcommands, not standalone
executables in the container.

Use `--` mainly when passing option-leading arguments to the default upstream
command:

```sh
taf-jellyfish -- --help
taf-jellyfish -- --version
```

### TAFFISH help

```sh
taf-jellyfish-v2.3.1-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/jellyfish/2.3.1-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Jellyfish reads FASTA or FASTQ and stores counts in a `.jf` database. Text exports include FASTA-like records, a table of k-mers and counts, and a count histogram.

## Technical Details

Release: [v2.3.1-r1](https://github.com/taffish/jellyfish/tree/v2.3.1-r1) · [Package manifest](https://github.com/taffish/jellyfish/blob/2eadadb45a691094ca239448387b063512dc7c57/taffish.toml) · Image: `ghcr.io/taffish/jellyfish:2.3.1-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [Jellyfish](https://github.com/gmarcais/Jellyfish), a fast
multi-threaded k-mer counter for DNA sequence data.

This app packages upstream Jellyfish 2.3.1 as a TAFFISH executable package:

```sh
taf-jellyfish jellyfish count -m 21 -s 100M -t 8 -C -o reads.jf reads.fa
taf-jellyfish jellyfish dump -c reads.jf > reads.kmers.tsv
taf-jellyfish jellyfish histo reads.jf > reads.histo.tsv
taf-jellyfish jellyfish query reads.jf ACGTACGTACGTACGTACGTA
```

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install this release from TAFFISH Hub:

```sh
taf update
taf install jellyfish
```

</details>

<details>
<summary>Container Contents</summary>

The image builds Jellyfish 2.3.1 from the official release tarball and includes:

- `jellyfish`
- Jellyfish shared library, headers, pkg-config metadata, man page, and upstream docs
- htslib runtime support for upstream SAM/BAM/CRAM input paths
- `bash`, `gzip`, and `gunzip` for common generator and compressed-input workflows

It does not include samtools, SRA Toolkit, assemblers, genome size estimators,
downstream plotting/reporting tools, or the optional upstream SWIG
Python/Ruby/Perl language bindings.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: BSD-3-Clause OR GPL-3.0-only.

### Upstream

- Project: <https://github.com/gmarcais/Jellyfish>
- Release: <https://github.com/gmarcais/Jellyfish/releases/tag/v2.3.1>
- License: `BSD-3-Clause OR GPL-3.0-only` for the primary Jellyfish source,
  with bundled third-party components noted in upstream source/license files.
- Citation: Marcais and Kingsford 2011, doi:10.1093/bioinformatics/btr011,
  PMID:21217122.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
