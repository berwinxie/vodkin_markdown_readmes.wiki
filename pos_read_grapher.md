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
for file in /media/vodkinlab/Data/Dropbox/BX/16_data_for_all_libraries/all_bowties/*.albwt; 
do 
    python position_graph_without_sorted.py "$file"; 
done
```

If you want to just run it on one bowtie file, you just have to run
```
python position_graph_without_sorted.py bowtiefile.albwt
```


## How it works
