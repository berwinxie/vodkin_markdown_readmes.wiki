# Bowtie Graph Maker
- 3/30/15 @bx
- 1/22/16 @bx Added methodology

## Running Autobowtie and Graphing Position Hit Graphs
Goal: Input in a transcript sequence to run against different libraries, then graph the hits and mismatches

##Steps:
1. Make sure your transcript is in ‘.fa’ format, if it isn’t save it as ‘.fa’
    - E.x. if a word document is given, copy the whole document into a text editor such as Gedit, then save it as the glymaname.fa. Make sure to include the line that begins with ‘>’
2. Bowtie-build the transcripts that you’re planning on using as indices
    - Run this command while in the location where you want to store the .albwt files. 
    - Make sure the hard drive containing RNASeq data is plugged in
    - E.x. bowtie-build glyma19g45030_transcript_3194.fa build/glyma19g45030
3. After all the bowties have finished run the auto bowtie graph maker
    - E.x. auto_bowtie_graph_hit_and_mismatch.py [folder dir of .albwt files] [output folder]
    - It will output two folders in the given output folder. 
        - line graphs
            - good for seeing individual lines
        - Bar graphs
            - Good for seeing valleys and peaks

## How graphing positions works
The general idea behind the graphing is that we take the position that is given in the bowtie file(stored in position), retrieve the length of the sequence (stored in len(querySequence)), and get the offsets for the mismatches
- note, if a strand is in the negative direction, we have to count from the right for the sequences

Given the variables we get, we iterate through each position of the sequence (from 0 to len(querySequence) and store that number in i. We then check which strand it is and that allows us to increment hits for positions. If it is '+', then we increment the hits for position (position + i ). If it is 'I', then we incremement the hits for (position+len(querySequence)-i ).

A similar methodology is used for mismatches. 