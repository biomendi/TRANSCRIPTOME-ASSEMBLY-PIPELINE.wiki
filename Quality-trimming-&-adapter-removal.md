* Software needed: [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)

As you may know, Illumina sequencers have certain issues we must solve. 

On the one hand, you may have noticed that the later cycles of the sequencing process have a lower average quality than the earliest cycles. Therefore, low quality bases from the 3' must be filtered until the quality reaches a certain quality-threshold. On the other hand, partial adapter sequences can be found within sequenced reads. Removing adapters can also significantly increase the aligned read proportion. Both issues can be seen in the FastQC report generated on the [quality control](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Quality-control) phase.

**To solve both problems (quality trimming and adapter removal) we use [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic).**

First, we make Trimmomatic available by using the ‘module load’ command. If Trimmomatic is not installed in your machine, you must [download it](http://www.usadellab.org/cms/?page=trimmomatic) and install it on your own.  

    module load bioinfo-tools
    module load trimmomatic/0.32

Then, create a new folder to store your trimmed reads:

    mkdir /home/smontero/results/Trimmomatic
    cd /home/smontero/results/Trimmomatic

### How to run Trimmomatic?

We use the command below to carry out the quality trimming and remove adapter sequences from the reads.

    java -Xmx1G -jar /sw/apps/bioinfo/trimmomatic/0.32/milou/trimmomatic-0.32.jar PE -phred33 -threads 16 -trimlog logfile\ 
    /home/smontero/results/1_SortMeRNA/intestine_non_rRNA_1.fastq /home/smontero/results\ 
    /1_SortMeRNA/intestine_non_rRNA_2.fastq intestine_left_P_qtrim.fastq  intestine_left_U_qtrim.fastq\ 
    intestine_right_P_qtrim.fastq  intestine_right_U_qtrim.fastq  ILLUMINACLIP:/home/smontero/src/trimmomatic/TruSeq_adapters.fa:2:30:10 SLIDINGWINDOW:5:20 LEADING:5 TRAILING:5 MINLEN:50 

The parameters used for Trimmomatic are defined as follows:

* `PE`: data is paired end.
* `-phred33`: Quality scores are 33 offset.
* `-threads 16`: number of threads to use.
* `-trimlog logfile`: name of logfile for summary information.
* `intestine_non_rRNA_1.fastq`: name of input fastq file for left reads.
* `intestine_non_rRNA_2.fastq`: name of input fastq file for right reads.
* `intestine_left_P_qtrim.fastq`: paired trimmed output fastq file for left reads.
* `intestine_left_U_qtrim.fastq`: unpaired trimmed output fastq file for left reads.
* `intestine_right_P_qtrim.fastq`: paired trimmed output fastq file for right reads.
* `intestine_right_U_qtrim.fastq`: unpaired trimmed output fastq file for right reads.
* `ILLUMINACLIP`: parameters for the adapter clipping.
* `TruSeq_adapters.fa`: text file of adapter sequences to search for.
* `2:30:10`: adapter-read alignment settings – see manual.
* `LEADING:5`: cut bases off the start of a read, if quality score < 5.
* `TRAILING:5`: cut bases off the end of a read, if quality score < 5.
* `MINLEN:50`: drop the read if it's length < 50.

As a result, we have four trimmed files:

    intestine_left_P_qtrim.fastq
    intestine_left_U_qtrim.fastq
    intestine_right_P_qtrim.fastq
    intestine_right_U_qtrim.fastq

Although we are going to use only the paired ones:

    intestine_left_P_qtrim.fastq
    intestine_right_P_qtrim.fastq

Now you can perform again the [Quality control](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Quality-control) and check if it worked!

....................................

END OF THIS SECTION

....................................

Easy right? Next step: [Normalize data](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Normalize-data)

