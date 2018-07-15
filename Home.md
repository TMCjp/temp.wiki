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



#!/bin/bash

cd /home/ubuntu/jiangp/hfid_seq/new_workflow/results/4_aligned_sequences/

for i in $(ls /home/ubuntu/jiangp/hfid_seq/new_workflow/results/2_trimmed_output/*_1_val_1.fq);
  do sample_name=`basename $i|awk -F"_1_val_1.fq" '{print $1}'`
     echo $sample_name;
     STAR --genomeDir /home/ubuntu/jiangp/hfid_seq/new_workflow/star_index_hsa --readFilesIn /home/ubuntu/jiangp/hfid_seq/new_workflow/results/2_trimmed_output/${sample_name}_1_val_1.fq /home/ubuntu/jiangp/hfid_seq/new_workflow/results/2_trimmed_output/${sample_name}_2_val_2.fq --runThreadN 8 --outSAMtype BAM SortedByCoordinate --quantMode GeneCounts;

     mv -v Aligned.sortedByCoord.out.bam aligned_bam/${sample_name}.bam
     mv -v Log.final.out aligned_logs/${sample_name}_Log.final.out
     mv -v Log.out aligned_logs/${sample_name}_Log.out
  done


#!/bin/bash
cd /home/ubuntu/jiangp/hfid_seq/new_workflow/results/4_aligned_sequences/aligned_bam

dirlist=$(ls -t ./*.bam | tr '\n' ' ')
echo $dirlist

featureCounts -a /home/ubuntu/jiangp/hfid_seq/new_workflow/annotation/gencode.vM12.annotation.gtf -o /home/ubuntu/jiangp/hfid_seq/new_workflow/results/5_final_counts/final_counts.txt -g 'gene_name' -T 4 $dirlist



#!/bin/bash
cd /home/ubuntu/jiangp/hfid_seq/new_workflow/

multiqc results --outdir results/6_multiQC
