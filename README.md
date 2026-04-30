# mtm-indel-marker-pipeline
This repo is temporarily used as a dump of codes to design indel BSA markers to map mtm00-06 mutation in a mapping F2 of A619 and B73. 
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
