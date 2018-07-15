#!/bin/bash
STAR --runMode genomeGenerate --genomeDir /home/ubuntu/jiangp/hfid_seq/new_workflow/star_index_hsa --genomeFastaFiles /home/ubuntu/jiangp/hfid_seq/new_workflow/genome/GRCh38.p7.genome.fa --sjdbGTFfile /home/ubuntu/jiangp/hfid_seq/new_workflow/annotation/gencode.v25.annotation.gtf --runThreadN 16

#!/bin/bash

fastqc -o /home/ubuntu/jiangp/hfid_seq/new_workflow/results/1_initial_qc/ --noextract /home/ubuntu/jiangp/hfid_seq/new_workflow/input/paired/*.fastq