#!/bin/bash
STAR --runMode genomeGenerate --genomeDir /home/ubuntu/jiangp/hfid_seq/new_workflow/star_index_hsa --genomeFastaFiles /home/ubuntu/jiangp/hfid_seq/new_workflow/genome/GRCh38.p7.genome.fa --sjdbGTFfile /home/ubuntu/jiangp/hfid_seq/new_workflow/annotation/gencode.v25.annotation.gtf --runThreadN 16

#!/bin/bash

fastqc -o /home/ubuntu/jiangp/hfid_seq/new_workflow/results/1_initial_qc/ --noextract /home/ubuntu/jiangp/hfid_seq/new_workflow/input/paired/*.fastq


#!/bin/bash

for i in $(ls /home/ubuntu/jiangp/hfid_seq/new_workflow/input/paired/*_1.fastq);
  do sample_name=`basename $i|awk -F"_1.fastq" '{print $1}'`
     echo $sample_name;
     trim_galore --quality 20 --fastqc --length 25 --output_dir /home/ubuntu/jiangp/hfid_seq/new_workflow/results/2_trimmed_output/ --paired /home/ubuntu/jiangp/hfid_seq/new_workflow/input/paired/${sample_name}_1.fastq /home/ubuntu/jiangp/hfid_seq/new_workflow/input/paired/${sample_name}_2.fastq;

  done