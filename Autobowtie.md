# Introduction

This program was made to automate the process of executing Bowtie1 on a folder of RNASeq data.

Input: bowtie index, max number of mismatches, low-end of range of R#, high-end of range of R#
Output: .albwt bowtie file that will appear in the folder that the program was executed in.

# Set up

## Create the bowtie index

1. Find the .fa fasta file
2. Run bowtie-build on this, where the first parameter is the fasta file and the second is where you want the store the index files with the name

        bowtie-build glyma19g45030_transcript_3194.fa build/glyma19g45030

## Setting up the directories

- Inside the code, we may have to change a few of the constants which hold where the raw sequences are held and where the bowtie index is

Edit these to change where the raw sequences are

        seq_dir = r"/media/vodkinlab/Seagate Backup Plus Drive2/RNASeq_Raw_Sequences/"
        seq_dir1 = r"/media/vodkinlab/Seagate\ Backup\ Plus\ Drive2/RNASeq_Raw_Sequences/"

Edit this to change where the bowtie index is located

        cwd = r"/media/vodkinlab/Data/BX/3_10_16_brians_modified_genome/data/bowtie_index"
 
# Running

In order to run:

    python run.py [index] [max amount of mismatches allowed] [starting library num] [ending library num]

output is the [index].albwt



****
if you get an error saying that 

Error: reads file does not look like a FASTA file
terminate called after throwing an instance of 'int'
Aborted (core dumped)

remove the -f tag from the var 'stringcall' in the script. Usually this occurs when the raw_sequences are .fastq instead of .fa
****