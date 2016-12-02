# Read Position Grapher 
This grapher is intended to take a bowtie .albwt file and graph the hits within a certain subregion.

In this case, we are looking at a particular subregion: (48862 to 67767)
![pos read image](graphers/img/pos_read.png)

## How to run

Prepare a folder or file of bowtie format, which looks like this without the header row:

| machine name | direction |   | position | sequence |   |
|---|---|---|---|---|---|
| HWI-EAS385:1:1:61:873#0/1 | + | BAC77G7-a | 16076 | GAGCATATGCTTGAAGATTCAAACATAGACAAGTTTAACCCTTCAAGGTGAACATTTGCTTGGTACACAT | 0 |
| HWI-EAS385:1:1:386:512#0/1 | + | BAC77G7-a | 121175 | GAGGCCTATTGGCAAAGATGGCATCATGAGTTTTCATAATCTCTTTGGCAATATCTGCTGAAGAGACTAT | 0 |
| HWI-EAS385:1:1:438:1562#0/1 | + | BAC77G7-a | 48951 | GTGCCAAGTCCATTTTCTATTGATTTCTTCCTCATTTGATCCAAGATGAATAGCACACATGCACTTGACA | 1 |

Bash script to run the program on all .albwt files inside a folder
```
./graphall.sh
```

This will iterate through all the .albwt files in the folder specified in the program, which you can change if needed. It will output the graphs inside of the folder of the graphing program using the following code

```
for file in /media/vodkinlab/Data/Dropbox/BX/16_data_for_all_libraries/all_bowties/*.albwt; # change this line to change directory of bowties
do 
    python position_graph_without_sorted.py "$file"; 
done
```

If you want to just run it on one bowtie file, you just have to run
```
python position_graph_without_sorted.py bowtiefile.albwt
```


## How it works

First we create a variable 'subseq_range' that is a list of positions from the start of the subseq to the end of the subseq.

This program works by iterating through the lines of the .albwt file and looks at a few columns:
1. position
2. direction

Every time we have a position, we check if it already exists in our x_axis hash, if it does, then we increment the value at that key. If it doesn't exist, we create that key-value pair, initialized at 1.
- We do the same for x_axis_pos and x_axis_neg but with an additional check of direction

Now, we iterate through all the positions in 'subseq_range' and check if each position is a key in x_axis_*. If it is, then we append it to y_axis_*, if not, we append 0 or a garbage value to y_axis_*

Now, we can set x_axis_* to 'subseq_range' to get our two lists (per type) to graph
