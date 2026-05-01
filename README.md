# mtm-indel-marker-pipeline
This repo is temporarily used as a dump of codes to design indel BSA markers to map mtm00-06 mutation in a mapping F2 of A619 and B73. 

cat > README.md <<'EOF'
# mtm-indel-marker-pipeline

A lightweight pipeline for mining and designing PCR-based indel markers for mtm mapping.

## Purpose

This pipeline starts from candidate indel markers and performs:

1. Extract B73 flanking sequences
2. BLAST flanks against B73 to assess repetitiveness
3. Select unique or low-copy marker candidates
4. BLAST selected markers against mtm contigs
5. Design PCR primers using Primer3

## Main logic

PCR products should span the indel.
Primer binding sites should stay outside the indel region.

For flank extraction:

start = POS - FLANK  
end = POS + abs(SVLEN) + FLANK

Default FLANK = 800 bp.

## Required tools

- bcftools
- bedtools
- samtools
- blast+
- seqkit
- primer3
- minimap2

#tool version
bcftools                  1.21                 h3a4d415_1    bioconda
bedtools                  2.31.1               h13024bc_3    bioconda
blast                     2.5.0                hc0b0e79_3    bioconda
minimap2                  2.29                 h577a1d6_0    bioconda
primer3                   2.6.1           pl5321h503566f_7    bioconda
samtools                  1.21                 h96c455f_1    bioconda
seqkit                    2.13.0               he881be0_0    bioconda

## Input marker TSV

Format:

CHR POS SVTYPE SVLEN

Example:

chr1 271601797 DEL -166
chr1 271653883 INS 54

## Author

TC
EOF

mtm-indel-marker-pipeline/
├── README.md
├── .gitignore
├── config/
│   └── config.sh
├── scripts/
│   ├── 01_filter_markers.sh
│   ├── 02_extract_flanks.sh
│   ├── 03_blast_flanks_B73.sbatch
│   ├── 04_classify_unique_markers.sh
│   ├── 05_extract_unique_fasta.sh
│   ├── 06_blast_flanks_mtm.sbatch
│   └── 07_batch_primer3.sh
├── results/
├── logs/
└── docs/
