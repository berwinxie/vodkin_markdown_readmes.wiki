# Read Position Grapher 
This grapher is intended to take a bowtie .albwt file and graph the hits within a certain subregion
![pos read image](graphers/img/pos_read.png)


Bash script to run the program on all .albwt files inside a folder
```
for file in /media/vodkinlab/Data/Dropbox/BX/16_data_for_all_libraries/all_bowties/*.albwt; 
do 
    python position_graph_without_sorted.py "$file"; 
done
```