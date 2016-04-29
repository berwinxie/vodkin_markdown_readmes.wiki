# Position grapher based on read counts - for BAC
```'''
@ author: Berwin Xie 
@ last_edited: 12/01/2015

@ changelog:
12/01/2015: option for raw data added with --raw tag (default: normalized)
```
## Dependencies
1. [bowtie](http://bowtie-bio.sourceforge.net/index.shtml)
2. [python2.7](https://www.python.org/)
3. [numpy](http://www.numpy.org/)
4. [matplotlib](http://matplotlib.org/)
5. Some sort of spreadsheet editor (Microsoft Excel, LibreOffice Calc, ...)

## Requirements
For this grapher to work, we first must create 'count files' which have the following format:

|start loc|end loc|name|lib1.albwt|lib2.albwt|...|
|---------|-------|----|----------|----------|---|
|  8463   | 25021 |putative beta-galactosidase|211|128|...|...|
|  25022  | 26635 |intergene1|0|0|...|...|
|...|...|...|...|...|...|

This file, denoted as COUNT_FILE in the code, is what's used to graph. We can create the file using the following instructions:

### Running the hits file generator

Before running the bowtie program, we have to run bowtie-build to build an index. In order to do that, run the following command on a .fa file:

```
# this example is for glyma19g45030_transcript_3194
bowtie-build glyma19g45030_transcript_3194.fa build/glyma19g45030
```

Run bowties (using my autobowtie [found in /media/vodkinlab/Data/BX/autobowtie] or manually, just make sure to run with the --suppress 6 tag which rids of the quality score) and store the .albwt files in a folder for access. The autobowtie program will output the .albwt files into the folder of the program. 

###### Autobowtie
There are a few different options for the autobowtie program. For our purposes, just use the am25 version with zero mismatches. All the bowtie tags (--suppress 6 -a -m 25 , etc...) are handled. To run the autobowtie, use the following command
```bash
python run.py [index] [max amount of mismatches allowed] [starting library num] [ending library num]

# output is the [index].albwt
```

*You may have to change the file paths in run.py to accurately locate where the library files are on an external HDD*

The autobowtie runs the following bowtie command. In the future, we may end up removing the --suppress 6 tag, which removed the quality score
```
bowtie -a -m 25 -v [number of mismatches] -p 6 --suppress 6 [location of bowtie index] [location of bowtie sequence] >> [output file]
```

#### Back to running the hits file generator 

To make normalized graphs in excel, run

1. gethits.py
    - This will create data to be used in compile hits
    - Formatted the same as the final output, except only for just one library
        * compilehits.py will take all of these outputs and put it into one giant file for easy access
2. compilehits.py
    - This will take output from from gethits.py and put it into an unsorted csv file with the gene locs, libraries, and number of hits
3. If you want to see the pos and neg hit breakdown, run the *_plusminus.py with the same instructions above
    
This will output a file called 'out_compiled.csv' which you can then use the data to make a line graph and make a new sheet to normalize the data in whatever way you desire

#### Normalizing by hand

We will have to take read counts to help us normalize the raw data that is spit out by the problem. Here's an outline of how the normalization is done
- Normalization:
    - RPKML:
        - Normalization to total reads in the library and size of the region: Reads per kilobase per million total reads in library: RPKML
        - size of the region in kilobases can be found in the file: raw libraries counts(Look in the protocol folder for this)
        - Number of hits to the fragment region/{size of the region in kilobases x total reads in the RNASeq library)
        - Hypothetical gene is 1322 nucleotides or 1.322 kb
        - R126 is 41.0 million total reads with 275 hits to the hypothetical gene region
        - RPKM for the hypothetical gene is 275/(1.322x41) or 275/54.202 = 5.07
        - For R127 = 425/(1.322x46) = 425/60.81 = 6.99

What you will have to do is take the read counts from the file, transpose it, then put it in the output file as a bottom row. We can write Excel/Libre Calc formulas to use it in the normalization. Once that's done, make sure to save everything as numbers (instead of the formulas) and then delete the row with the read counts so the position grapher doesn't get confused.

### Data cleaning

One thing you may have to do is sort the data that is outputted from the hits file generator. The libraries may come out of order when you run the gethits.py > compilehits.py

What you'll have to do is open up the output file, probably named 'out_compile.csv', and sort the columns from left-to-right
- You can sort in excel from left-to-right as an option to let you see the libraries in order 
    * The column headers should have been adjusted to be three digits long, because Excel sorts in lexicalgraphical order, which would mess up for R1 and R10. If you notice an error, see if this is fixed. 

***
## Running the position grapher

This position grapher is based off of read region counts, as opposed to hit counts. This means that for every row we read from the bowtie, we see which region it exists in. For the region that it is in, we increase that region's reads by one. 

Our read regions look something like this:
```python
positions =     [
        [8463, 25021,  'putative beta-galactosidase'],
        [25022, 26635, 'intergene1'],
        [26636, 27502, 'CBL-interacting protein (a)'],
        [27503, 28036, 'intergene2'],
        [28037, 29325, 'CHS1 (a)'],
        ... 
    ]
```

If we have a read from the bowtie file that is in position 25555, then intergene1 would increment by one. This is how the gethits.py and compilehits.py outputted its data.

### Execution
There are three different types of graphs we can create. One including all the regions, one with only the coding regions, and one with only the intergenic regions.

*12/01/15: added --raw option to use the non-normalized data*

The default is to graph all the regions
```bash
# default
python grapher.py [lib numbers]
# coding regions only
python grapher.py [lib numbers] --coding
# intergenic regions only
python grapher.py [lib numbers] --intergene
# use raw data
python grapher.py [liv numbers] --raw

#example: graph coding regions of R72, R73, R161, R54, R57, R159
python grapher.py 72 73 161 54 57 159 --coding
```
This outputs a graph in a folder specified as a constant in cli.py (OUTPUT_FOLDER):
![graph image](http://i.imgur.com/rTfBhf1.png)

*One thing to mention is that currently, the graphing program assumes that we are doing 3 vs 3 comparisons, the first three vs the last three, so the coloring is done to represent that. The coloring can be changed easily in the build_graph function:*
```python
'''
takes columns of the matrix and graphs them with their names
'''
def build_graph(data_matrix, parsed_input):

    # if we change the length of the colors with more/less colors, we can represent different 'groups'
    # here we have three yellows vs three greys
    colors = ['#ffff00', '#e5e500', '#cccc00', '#808080', '#737373', '#666666']

    # for two yellows vs two greys
    # colors = ['#ffff00', '#e5e500', '#808080', '#737373']
```

## Final notes
Now that we have graphs that are named based on what they show, we can begin to look at them!