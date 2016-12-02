# Program List
This is a list of scripts and programs that have been created by Berwin Xie for the Vodkin lab. Its existence is in order to keep track of what scripts and programs we have made already and keep track of what each one is for.

The numbers are associated with the number prepending each program in `Dropbox/BX/`

#### [Some tutorials can be found here](https://github.com/berwinxie/vodkin_markdown_readmes/wiki) 

## GUIs

####8. Glyma Search from SoyKB

    - Uses SoyKB to do query for peptides, cDNA, and CDS information on glyma models
    - May be outdated as we depend on SoyKB and we don't know how often that gets updated

####28. Glyma Search Phytozome

    - Takes in which phytozome file to look at for Gmax275 (CDS, protein, or transcript) and a list of models to search for. Returns a .fa style file that contains all the matching lines for the queried models. All the matches will be put in the same file based on what you named it.

####29. Glyma Search RNASeq Bowtie

    - Takes in a bowtie file on the whole genome (usually 20+GB) and a list of models to extract from that bowtie, this program will return files that correspond to each model listed and the lines that match that model in the bowtie for the genome

    - The project name you choose will create a folder in the output folder that is of the same name. In there, if there are any models that weren't found, they will be listed in a filed with `notfound` in the name. 

    - Any models that were found in the Bowtie source file will have their own file that is [projectname_modelname_date_extracted] as its name

## Scripts

####3. Soybean Crawl

    - Same as #8 in GUIs, but this is command line version

####21. SAM Splitter

    - Takes a genome SAM file and splits it into multiple files based on the chromosome number. Takes around 12 minutes to go through 110GB file
    - Once the SAM file is split up, it makes it more manageable to do specific queries on particular chromosomes.
    - The results were put on a hard drive

####22. Pipeline Fasta Maker

    - ???Not sure of the purpose of this program???
    - extract fasta files from the final .xlsx of the Genomic pipeline

####27. RNASeq Bowtie Search

    - Same as #1 in GUIs, but this is the command line version

####30. Autobowtie

    - Takes in a bowtie index, how many mismatches are allowed, starting library number, and ending library number (inclusive), to run Bowtie1 on. The output files are places in the folder from which the script is run from.

## Graphing Programs

These are all found in #12 - GRAPHING PROGRAMS

### [Documentation](https://github.com/berwinxie/vodkin_markdown_readmes/wiki#graphing-programs)

####BAC grapher (gene region grapher)

    - You can find the documentation in the folder as `gene_region_grapher.md`
    - Builds graph for read region counts, as opposed to hit counts. This means that for every row we read from the bowtie, we see which region it exists in. For the region that it is in, we increase that region's reads by one. 
    - This is used to compare different models' hits against each other for each region

####Bowtie grapher

    - Input in a transcript sequence to run against different libraries, then graph the hits and mismatches
    - The general idea behind the graphing is that we take the position that is given in the bowtie file(stored in position), retrieve the length of the sequence (stored in len(querySequence)), and get the offsets for the mismatches
    - note, if a strand is in the negative direction, we have to count from the right for the sequences. Given the variables we get, we iterate through each position of the sequence (from 0 to len(querySequence) and store that number in i. We then check which strand it is and that allows us to increment hits for positions. If it is '+', then we increment the hits for position (position + i ). If it is 'I', then we increment the hits for (position+len(querySequence)-i ). A similar methodology is used for mismatches. 

####Position read grapher

    - This grapher is intended to take a bowtie .albwt file and graph the hits within a certain subregion.

####SRNA position grapher

    - This grapher does hits by read and not position. This is an importance difference.
    - Builds two graphs:
        1. Pos/neg hit graph
        2. Histogra of al sequence lengths
    - Reports a summary:
        - each graph has it's own info and statistics, e.g.
            1. Run with length range of: 0 100
            2. Number of positive hits with 0 mismatches: 8207
            3. Number of negative hits with 0 mismatches: 2353
            4. Number of positive hits with 2 mismatches: 8559
            5. Number of positive hits with 2 mismatches: 2497
