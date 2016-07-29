* Software needed: [SortMeRNA](http://bioinfo.lifl.fr/RNA/sortmerna/)

Typically, wet-lab protocols to extract mRNA include an rRNA removal step. However, this step is not fully sensitive and some rRNA carryover is to be expected. So it is likely that rRNA must be filtered.

To filter out the rRNA of my FASTQ files I used [SortMeRNA](http://bioinfo.lifl.fr/RNA/sortmerna/). As this program is not installed on UPPMAX, I need download and install it. I will create a new folder to store all programs that are not on UPPMAX:

    mkdir ~/src

Please follow the [SortMeRNA manual](http://bioinfo.lifl.fr/RNA/sortmerna/code/SortMeRNA-user-manual-v2.1.pdf) to install this program on your own machine.

Once you got it, create a new folder to store your results: 

    mkdir ~/results/1_SortMeRNA
    cd /results/1_SortMeRNA

First, you 
