# SAM section extractor

- @author: berwin
- @date: 04/05/16

---
Note:
These files will be stored on the middle computer's hard drive (in Genomic_Data folder) , so if you ever need to get the raw .sam file for a particular library/chromosome/region, check if it has already been extracted before.
---


This program is for taking a large sam file of a library run against the whole genome and extracting certain components of it that we want, using certain parameters.

Currently, the directory of the large (100+ GB) is hard coded into the program 'sam_finder.py', but can later be abstracted to an interface. 

Added:
```
python extract_chr.py [Which Chr#] [input file] [output dir]
```
This takes in the input file defined in the code and extracted just that one chromosome. This allows us to pull out multiple segments without having to go through the whole SAM file each time.

The inputs:
```
python sam_finder.py [Which Chr#] [Lower bound] [Upper bound] [input file] [output file]
```
Example:
```
python sam_finder.py Chr11 26341722 26387787 G011_G012_UC18a_Chr11_extracted.sam Chr11_G011_G012_extracted_26341722_to_26387787.sam 
```

The way the program works is that it iterates through each line of the sam file doing either two things:

1. If the first char is a '@', that means it is a header line, which we will automatically add. Header files are needed for programs to recognize a SAM file
2. If it is an alignment line, then we find out which Chromosome it is on, compare it to the input [Which Chr#] and skips if it isn't the same
3. If it is the same, then it then looks at a few components of the lines
    1. Sequence : This is checked for the sequence length by using Python's len() function and then used in determining what the position of the alignment is
    2. TLEN : Used to determine what direction 
    3. Start position : Used with seq len and direction to determine what range the aligment is in, then checks if it is in the lower and upper bounds
        - if it is, then we copy it into the new SAM file and continue
            
            