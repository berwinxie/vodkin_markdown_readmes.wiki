# Intro
This tutorial will guide you through how to convert a single SAM file into components that will allow us to view it on the browser. I'll also guide you through how to automate it for a whole folder of SAM files.

- Input: *.sam file [or folder of .sam files]
- Output: .bam, .sorted.bam, .sorted.bam.bai, .bcf, .vcf

## Setup

Check that SAMtoVCF.sh is in the **/media/vodkinlab/Data/lab_scripts/latest** folder. This allows us to call it from any location.

If you can't find it there, there is a work around in the next section. (you can also find this program in Dropbox/AK/Genomic_Data/Pipeline/GenomicDataPipeline_v3.0.1/SAMtoVCF.sh

## Running

If it isn't, you can just type

    /media/vodkinlab/Data/lab_scripts/latest/SAMtoVCF.sh [fasta file] [SAM files]

in the terminal to run the conversion pipeline

---

If you want to run a whole folder of files, we'll use a simple bash script to do it

    for file in /path/to/folder/of/sam/files/*.sam; # this selects all files that end in .sam
    do
        SAMtoVCF.sh /path/to/fasta/reference/file.fa "$file"; # runs the conversion pipeline
    done

