After receiving the RNA-seq FASTQ files from the sequencing facility, it is essential to performed initial quality control (QC) assessments. It is important to check: (1) the overall sequence quality, (2) the GC percentage distribution, and (3) the presence/absence of overrepresented sequences. 

- Software needed: [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)

FastQC must be run for each FASTQ file independently as follows:

    fastqc -o /your/output/folder -t  16 --noextract intestine_1.fq.gz intestine_1.fq.gz