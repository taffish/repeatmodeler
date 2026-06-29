taf-repeatmodeler 2.0.9-r1

RepeatModeler builds de novo transposable element family libraries from
assembled genome FASTA input. This app packages RepeatModeler 2.0.9 from the
official Dfam TETools runtime, including RepeatMasker, RMBlast, RepeatScout,
RECON, LTR_retriever, GenomeTools, MAFFT, CD-HIT, FamDB, and bundled Dfam 4.0
component data used by the TETools configuration.

Usage:
  taf-repeatmodeler [TAF-APP-OPTION]
  taf-repeatmodeler [REPEATMODELER_OPTIONS...]
  taf-repeatmodeler -- [REPEATMODELER_OPTIONS...]
  taf-repeatmodeler COMMAND [ARGS...]

TAF app options:
  -h, --help       Show this TAFFISH help
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Stop wrapper option parsing

Common workflow:
  taf-repeatmodeler BuildDatabase -name genome genome.fa
  taf-repeatmodeler -database genome -threads 16
  taf-repeatmodeler -database genome -threads 16 -LTRStruct

Upstream help and version:
  taf-repeatmodeler -- -help
  taf-repeatmodeler -- -version
  taf-repeatmodeler RepeatModeler -help
  taf-repeatmodeler BuildDatabase -help
  taf-repeatmodeler RepeatClassifier -help

Packaged commands:
  RepeatModeler       default upstream repeat family modeling command
  BuildDatabase       create the BLAST database used by RepeatModeler
  RepeatClassifier    classify RepeatModeler consensus families
  RepeatMasker        screen sequences using libraries produced by RepeatModeler
  rmblastn/makeblastdb, trf, RepeatScout, RECON, LTR_retriever,
  GenomeTools gt, MAFFT, CD-HIT, FamDB, UCSC twoBit helpers, RAMExtend

Core inputs:
  genome.fa       assembled genome FASTA, not raw reads
  database name   name created by BuildDatabase -name

Key outputs:
  <db>-families.fa    consensus repeat family FASTA for RepeatMasker -lib
  <db>-families.stk   Stockholm seed alignments
  <db>-rmod.log       summarized RepeatModeler log
  RM_<pid>.<date>/    detailed run directory retained for audit/recovery

Platform and resources:
  Native platform is linux/amd64. Docker and Podman request
  --platform linux/amd64; arm64 hosts use amd64 emulation, not native arm64.
  Real genome runs are CPU, memory, and I/O intensive. Upstream recommends
  local disk, many threads, and substantial memory for large assemblies.

Boundaries:
  This app wraps RepeatModeler/TETools as a tool runtime, not a full repeat
  annotation flow. It does not bundle RepBase or project-specific genomes.
  Smoke tests are offline and cover command/configuration health plus a tiny
  BuildDatabase run; they do not replace biological validation on real genomes.

Detailed documentation:
  https://github.com/Dfam-consortium/RepeatModeler
  https://github.com/Dfam-consortium/TETools
