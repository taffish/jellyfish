# taf-jellyfish

TAFFISH wrapper for [Jellyfish](https://github.com/gmarcais/Jellyfish), a fast
multi-threaded k-mer counter for DNA sequence data.

This app packages upstream Jellyfish 2.3.1 as a TAFFISH executable package:

```sh
taf-jellyfish jellyfish count -m 21 -s 100M -t 8 -C -o reads.jf reads.fa
taf-jellyfish jellyfish dump -c reads.jf > reads.kmers.tsv
taf-jellyfish jellyfish histo reads.jf > reads.histo.tsv
taf-jellyfish jellyfish query reads.jf ACGTACGTACGTACGTACGTA
```

## Installation

After the TAFFISH Hub index has been updated:

```sh
taf update
taf install jellyfish
```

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

## Command-Mode Notes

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

## Container Contents

The image builds Jellyfish 2.3.1 from the official release tarball and includes:

- `jellyfish`
- Jellyfish shared library, headers, pkg-config metadata, man page, and upstream docs
- htslib runtime support for upstream SAM/BAM/CRAM input paths
- `bash`, `gzip`, and `gunzip` for common generator and compressed-input workflows

It does not include samtools, SRA Toolkit, assemblers, genome size estimators,
downstream plotting/reporting tools, or the optional upstream SWIG
Python/Ruby/Perl language bindings.

## Upstream

- Project: <https://github.com/gmarcais/Jellyfish>
- Release: <https://github.com/gmarcais/Jellyfish/releases/tag/v2.3.1>
- License: `BSD-3-Clause OR GPL-3.0-only` for the primary Jellyfish source,
  with bundled third-party components noted in upstream source/license files.
- Citation: Marcais and Kingsford 2011, doi:10.1093/bioinformatics/btr011,
  PMID:21217122.
