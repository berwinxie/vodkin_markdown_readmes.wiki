# SRNA Position Grapher
This grapher does hits by read and not position. This is an importance difference between
### How to run the grapher
```
python graph.py [directory of bowties] [lo cutoff] [hi cutoff]
```
- lo cutoff: lower bound for sequence lengths we want to look at
- hi cutoff: upper bound for sequence lengths we want to look at

##### Output:
- graphs folder:
  - contains two types of graphs
    1. positive/negative hit graph
    ![plus neg graph image](graphers/img/srna_plusneg.png)
    2. histogram of all the sequence lengths
    ![histogram graph image](graphers/img/srna_histogram.png)
- summaries folder:
  - each graph has it's own info and statistics, e.g.
    - Run with length range of: 0 100
    - Number of positive hits with 0 mismatches: 8207
    - Number of negative hits with 0 mismatches: 2353
    - Number of positive hits with 2 mismatches: 8559
    - Number of positive hits with 2 mismatches: 2497

### Example data (files in the directory)
| Sequence                 | a | b | c            | Pos | e                        | f | mismatches   |
| ---                      | - | - | ------------ | --- | ------------------------ | - | -------------|
| AAAAAAAAGAAAGGAATGCCT    | 8 | - | Prp-17_383bp | 188 | AGGCATTCCTTTCTTTTTTTT    | 0 | |
| AAAATCACAATGTGGGACTGGCGC | 1 | + | Prp-17_383bp |	242 |	AAAATCACAATGTGGGACTGGCGC | 0 | |
| AAGGTGGGACTGGCGA         | 1 | + | Prp-17_383bp | 250 |	AAGGTGGGACTGGCGA         | 0 | 2:T>G,15:C>A |
| AATCACAATGTGGGACTGGCGC   | 1 | + | Prp-17_383bp |	244 |	AATCACAATGTGGGACTGGCGC	 | 0 | |
| ACAATGTGGGACTGGCGCA      | 1 | + | Prp-17_383bp |	248 |	ACAATGTGGGACTGGCGCA	     | 0 | |
| ACAATGTGGGACTGGCGCAC	   | 1 | + | Prp-17_383bp |	248 |	ACAATGTGGGACTGGCGCAC	   | 0 | |
| ACACTGTGGCATCCGCACGA	   | 1 | + | Prp-17_383bp |	317 |	ACACTGTGGCATCCGCACGA	   | 0 | |
| ACATTGTGATTTTACCGTCCG	   | 1 | - | Prp-17_383bp |	234 |	CGGACGGTAAAATCACAATGT	   | 0 | | |
