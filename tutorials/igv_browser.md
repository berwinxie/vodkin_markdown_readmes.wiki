# How to get the IGV Browser set up for Genomic Data
###### a few easy steps to get the browser up and running
There are a few things to make sure you have before you can run the browser

1. [IGV browser](https://www.broadinstitute.org/software/igv/home)
    * I am using version 2.3.68
2. Genomic Data
    * This can be found on hard drives 18, 19, 20, and 21 in the lab


#### Loading the genome into IGV
Depending on what version of the genome we want to look at, we will have to do different things.

##### If you want to use Gmax275 (Wm82.a2.v1):
![Dropdown location](img/select_genome.png "Location of the dropdown")

1. Check if it is currently available in the dropdown box (if so, select it and skip to the next part)
    * the highlighted box with "Human hg19" is the dropdown box
2. If it is not available, click on "More..." inside the dropdown box
3. A dialog box should show up with a list of genomes that can be downloaded
    ![List of genomes](img/genomes.png "List of available genomes")
4. Select the one you want (most likely "Glycine max (Wm82.a2.v1)")
5. Press "OK" and it should begin downloading the genome

##### If you want to import your own genome (from Phytozome?)

1. @todo this section

---

#### Loading in your own tracks
In order to load in tracks, we must have files with the extension '.vcf' or '.bam', both of which for genomic data can be found on the hard drives (18-21)

1. Click on "File" in the top tool bar
2. Select "Load from file..."
3. Navigate to where your '.vcf' or '.bam' file is
    ![File dialog](img/vcf.png "File selector to get .vcf")
4. Press open
5. If a dialog appears that says an index needs to be made, press "OK"
    * this only pops up the first time you open a '.vcf' or '.bam' file
    ![Create an index](https://github.com/berwinxie/vodkin_markdown_readmes.wiki/tutorials/img/index.png "Dialog informing that an index must be made")

Your browser should now display the track you loaded in on the top half of the browser!
