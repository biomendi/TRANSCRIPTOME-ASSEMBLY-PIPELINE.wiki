- Software needed: [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)

Once you got the RNA-seq FASTQ files from the sequencing facility, initial quality control (QC) assessments must be performed. It is important to check: (1) the overall quality of the reads, (2) the GC content, and (3) the presence of overrepresented sequences. 

**Reads are cleaned with [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) as described below.**

First, check if FastQC is already installed in your server. If not, you must [download it](http://www.bioinformatics.babraham.ac.uk/projects/download.html#fastqc) and [install it](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/INSTALL.txt). Luckily FastQC is available as a module on UPPMAX, so I just need to load it:

    module load bioinfo-tools
    module load FastQC

Then, make a results folder in your home directory:

    mkdir /home/smontero/results
    cd /home/smontero/results

Make a folder to store output files:

    mkdir /home/smontero/results/quality_control
    cd /home/smontero/results/quality_control

### How to run FastQC?

Run FastQC for each FASTQ file independently as follows:

    fastqc -o /home/smontero/results/quality_control -t 16 --noextract /home/smontero/raw_data/brain_1.fq

As result, you get a zip archive that contains an HTML document. If you take a look to this HTML file you will see it's subdivided into sections describing the specific metrics that were tested. There is a bunch of information on how to interpret this metrics at the [FastQC documentation](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/). 

You can unzip and retrieve locally the .html file like so:

    gunzip *.zip
    scp -r smontero@milou.uppmax.uu.se:/home/smontero/results/quality_control/*.html /some/local/directory

Your report should look like this:

![](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/blob/master/FastQC_report.png)

A report that looks like this, means that our data really need some pre-processing (but see the [FastQC documentation](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/) to understand it better).  

....................................

END OF THIS SECTION

....................................

Easy, right? Next step: [rRNA removal](https://github.com/biomendi/Pipeline/wiki/rRNA-removal)

**Ops!** If this is the second time and you have already completed [rRNA removal](https://github.com/biomendi/Pipeline/wiki/rRNA-removal) and [Quality trimming & adapter removal](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Quality-trimming-&-adapter-removal), the next step is: [Normalize data](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Normalize-data)

-------------

**TIP!** You can use SSHFS to mount remote file fystems over SSH. There are several [websites](https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh) explaining how to do it. This allows you to explore remote files on your local computer (very useful!). I use [Fuse for OSX](https://osxfuse.github.io/) on my Macboook Pro. 