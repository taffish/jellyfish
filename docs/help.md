taf-jellyfish 2.3.1-r1

TAFFISH wrapper for Jellyfish, a fast multi-threaded k-mer counter for DNA
sequence data.

Usage:
  taf-jellyfish [TAF-APP-OPTION]
  taf-jellyfish
  taf-jellyfish jellyfish [JELLYFISH-SUBCOMMAND] [COMMAND-ARGS...]
  taf-jellyfish -- [JELLYFISH-OPTION...]
  taf-jellyfish <COMMAND> [COMMAND-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream help:
  taf-jellyfish jellyfish --help
  taf-jellyfish jellyfish --version
  taf-jellyfish jellyfish count --help
  taf-jellyfish jellyfish dump --help
  taf-jellyfish jellyfish histo --help
  taf-jellyfish jellyfish query --help
  taf-jellyfish jellyfish stats --help

Recommended examples:
  taf-jellyfish jellyfish count -m 21 -s 100M -t 8 -C -o reads.jf reads.fa
  taf-jellyfish jellyfish dump -c reads.jf > reads.kmers.tsv
  taf-jellyfish jellyfish histo reads.jf > reads.histo.tsv
  taf-jellyfish jellyfish stats reads.jf
  taf-jellyfish jellyfish query reads.jf ACGTACGTACGTACGTACGTA
  taf-jellyfish jellyfish mem -m 31 --mem 8g
  gunzip -c reads.fa.gz | taf-jellyfish jellyfish count -m 21 -s 100M -t 4 -C -o reads.jf /dev/fd/0

Common Jellyfish subcommands:
  count      Count k-mers or qmers in FASTA/FASTQ and supported alignment input
  dump       Convert a Jellyfish database to FASTA-like or column text output
  histo      Compute a k-mer count histogram from a Jellyfish database
  query      Query counts for selected k-mers
  stats      Summarize unique, distinct, total, and maximum k-mer counts
  info       Show metadata stored in a Jellyfish database
  merge      Merge Jellyfish databases
  mem        Estimate memory use for count parameters
  bc         Build a Bloom counter for two-pass high-frequency k-mer counting
  cite       Print the Jellyfish citation

Notes:
  - This command runs Jellyfish inside the TAFFISH container image.
  - Use "taf-jellyfish jellyfish <SUBCOMMAND> ..." for ordinary Jellyfish
    workflows.
  - Jellyfish subcommands such as "count", "dump", "histo", and "query" are
    not standalone executables in the container image. Do not use
    "taf-jellyfish count ..."; use "taf-jellyfish jellyfish count ...".
  - Use "--" before upstream options when an option may be handled by the
    TAFFISH wrapper itself, such as "--help" or "--version".
  - Jellyfish needs a k-mer length with -m and an initial hash size with -s for
    count jobs. The -C option counts canonical k-mers across both strands,
    which is common for sequencing reads.
  - Jellyfish reads FASTA and FASTQ directly. This image also builds Jellyfish
    with htslib so SAM/BAM/CRAM input paths are available through upstream
    support.
  - gzip, gunzip, and bash are included for common compressed-input and
    generator-command workflows. Jellyfish itself still reads compressed FASTA
    or FASTQ through pipes such as "gunzip -c reads.fa.gz | ... /dev/fd/0".
  - The image does not include samtools, SRA Toolkit, assemblers, genome size
    estimators, downstream plotting/reporting tools, or the optional upstream
    SWIG Python/Ruby/Perl language bindings.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.
  - This image packages upstream Jellyfish 2.3.1 from the official release
    tarball in a Debian 12 runtime image.

Container:
  image: ghcr.io/taffish/jellyfish:2.3.1-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: Jellyfish
  source:  https://github.com/gmarcais/Jellyfish
  release: https://github.com/gmarcais/Jellyfish/releases/tag/v2.3.1
  license: BSD-3-Clause OR GPL-3.0-only
  citation: Marcais and Kingsford 2011, doi:10.1093/bioinformatics/btr011, PMID:21217122
