#IGV Browser Testing with bowtie (with BAC77G7)
These are the steps taken to attempt creating something to use in the IGV browser using bowtie1 instead of bowtie2 (as in the genomic pipeline)

####First, attempted to run bowtie1 on R213 and R214 with BAC77G7
```
bowtie -q -p 6 -a -m 25 -v 0 --suppress 6 /media/vodkinlab/Data/BX/autobowtie/build/BAC77G7 -1 /media/vodkinlab/Seagate\ Backup\ Plus\ Drive/RNASeq_Raw_Sequences/R213_43SC10_R1.fastq -2 /media/vodkinlab/Seagate\ Backup\ Plus\ Drive/RNASeq_Raw_Sequences/R214_43SC10_R2.fastq >> R213_R214_paired_ends.sam
```
which led to being unable to use the tools from the genomic pipeline to expand flags, since I forgot to add the **--sam** tag to generate in SAM bowtie format.


####In order to get only the aligned sequences:
First generate the aligned fasta files from the raw data
```
bowtie -q -p 8 -a -v 0 --sam /media/vodkinlab/Data/BX/autobowtie/build/BAC77G7 --al aligned_1.fq -1 /media/vodkinlab/Seagate\ Backup\ Plus\ Drive/RNASeq_Raw_Sequences/R213_43SC10_R1.fastq -2 /media/vodkinlab/Seagate\ Backup\ Plus\ Drive/RNASeq_Raw_Sequences/R214_43SC10_R2.fastq >> R213_R214_paired_ends.sam
```

then use the two outputs from the alignment as our two fasta files inputs and generate a SAM file from that
bowtie -q -p 8 -a -m 25 -v 0 --sam /media/vodkinlab/Data/BX/autobowtie/build/BAC77G7 -1 aligned_1_1.fq -2 aligned_1_2.fq >> aligned_R213_R214_paired_ends.sam

once we get the SAM file, we use Achira's pipeline guides to generate a .vcf file for the browser
```
samtools view -b -S -o "$outputPath/$processName.bam" "$outputPath/$processName.sam"
samtools sort "$outputPath/$processName.bam" "$outputPath/$processName.sorted"
samtools index "$outputPath/$processName.sorted.bam"
samtools mpileup -B -u -f $referenceFile "$outputPath/$processName.sorted.bam" > "$outputPath/$processName.bcf"
bcftools view -v -c -g "$outputPath/$processName.bcf" > "$outputPath/$processName.vcf"
```

###This doesn't work.
Attempting to show the .vcf file in the IGV browser leads to nothing being shown
