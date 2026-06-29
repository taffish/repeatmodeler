FROM dfam/tetools:2.0@sha256:6081b4d3883eff478873cb94cd24addf540275365d4acc4446bb647a341e95e2

LABEL org.opencontainers.image.title="repeatmodeler"
LABEL org.opencontainers.image.description="TAFFISH app image for RepeatModeler 2.0.9"
LABEL org.opencontainers.image.source="https://github.com/taffish/repeatmodeler"
LABEL org.opencontainers.image.licenses="Apache-2.0"

ENV TAFFISH_ENV=TAFFISH \
    TAFFISH_NAME=repeatmodeler \
    TAFFISH_VERSION=2.0.9 \
    TAFFISH_RELEASE=1 \
    BLAST_USAGE_REPORT=false \
    PAGER=cat

RUN set -eux; \
    mkdir -p /work; \
    ln -sf /opt/FamDB-Dfam-4.0/famdb.py /usr/local/bin/famdb.py; \
    ln -sf /opt/genometools/bin/gt /usr/local/bin/gt; \
    ln -sf /opt/mafft/bin/mafft /usr/local/bin/mafft; \
    ln -sf /opt/LTR_retriever/LTR_retriever /usr/local/bin/LTR_retriever; \
    ln -sf /opt/cd-hit/cd-hit-est /usr/local/bin/cd-hit-est; \
    ln -sf /opt/RepeatScout/RepeatScout /usr/local/bin/RepeatScout; \
    ln -sf /opt/RECON/scripts/run_recon.sh /usr/local/bin/run_recon.sh; \
    ln -sf /opt/RepeatAfterMe/RAMExtend /usr/local/bin/RAMExtend; \
    RepeatModeler -version 2>&1 | grep -Fx "RepeatModeler version 2.0.9" >/dev/null; \
    RepeatModeler -help 2>&1 | grep -F -- "-database" >/dev/null; \
    BuildDatabase -help 2>&1 | grep -F "Format FASTA files for use with RepeatModeler" >/dev/null; \
    RepeatClassifier -help 2>&1 | grep -F "Classify Repeat Models" >/dev/null; \
    RepeatMasker -v 2>&1 | grep -Fx "RepeatMasker version 4.2.4" >/dev/null; \
    rmblastn -version 2>&1 | grep -F "rmblastn: 2.17.1+" >/dev/null; \
    trf -v 2>&1 | grep -F "Tandem Repeats Finder, Version 4.09" >/dev/null; \
    perl -c /opt/RepeatModeler/RepModelConfig.pm; \
    grep -F "'value' => '/opt/FamDB-Dfam-4.0'" /opt/RepeatModeler/RepModelConfig.pm >/dev/null; \
    grep -F "'value' => '/opt/RepeatMasker'" /opt/RepeatModeler/RepModelConfig.pm >/dev/null; \
    grep -F "'value' => '/opt/rmblast/bin'" /opt/RepeatModeler/RepModelConfig.pm >/dev/null; \
    grep -F "'value' => '/opt/LTR_retriever'" /opt/RepeatModeler/RepModelConfig.pm >/dev/null; \
    grep -F "'value' => '/opt/genometools/bin'" /opt/RepeatModeler/RepModelConfig.pm >/dev/null; \
    grep -F "'value' => '/opt/mafft/bin'" /opt/RepeatModeler/RepModelConfig.pm >/dev/null; \
    test -x /usr/local/bin/famdb.py; \
    test -x /usr/local/bin/gt; \
    test -x /usr/local/bin/mafft; \
    test -x /usr/local/bin/LTR_retriever; \
    test -x /usr/local/bin/cd-hit-est; \
    test -x /usr/local/bin/RepeatScout; \
    test -x /usr/local/bin/run_recon.sh; \
    test -x /usr/local/bin/RAMExtend; \
    tmp=/tmp/taf-repeatmodeler-build-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cd "$tmp"; \
    printf ">seq1\nACGTACGTACGTACGTACGTACGTACGTACGT\n>seq2\nTGCATGCATGCATGCATGCATGCATGCATGCA\n" > tiny.fa; \
    BuildDatabase -name tiny tiny.fa; \
    test -s tiny.nin; \
    test -s tiny.nsq; \
    test -s tiny.translation; \
    rm -rf "$tmp"

WORKDIR /work
