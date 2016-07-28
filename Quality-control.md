After receiving the RNA-seq FASTQ files from the sequencing facility, it is essential to performed initial quality control (QC) assessments. It is important to check: (1) the overall sequence quality, (2) the GC percentage distribution, and (3) the presence/absence of overrepresented sequences. 

- Software needed: [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)

First, check if FastQC is already installed in your server. In my case I'm working on UPPMAX. Luckily FastQC is available as a module, so I just to load it:

    module load bioinfo-tools
    module load FastQC

Then, make a results folder in your home directory:

    mkdir ~/results
    cd results

Inside, make a folder to store input files:

    mkdir 0_rawdata_QC
    cd 0_rawdata_QC

Now run FastQC for each FASTQ file independently as follows:

    fastqc -o /results/0_rawdata_QC -t 16 --noextract /rawdata/intestine_1.fq.gz

The output of FastQC is a zip archive containing an HTML document, which is subdivided into sections describing the specific metrics that were analyzed. There is a bunch of information on how to interpret its results at [FastQC documentation](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/). 

You can retrieve this html file using:

    scp -r username@milou.uppmax.uu.se:~/results/0_rawdata_QC/*html .
