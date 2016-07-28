Raw data received should be provided by your sequencing facility. In the following pipeline, tool command lines are exemplified using three paired-end (PE) FASTQ formatted file set, named accordingly to which tissue they belong to: 

intestine_1.fq.gz 

intestine_2.fq.gz

liver_1.fq.gz

liver_2.fq.gz

spleen_1.fq.gz

spleen_2.fq.gz

Create a new folder in your home directory and store your data in it:

     mkdir ~/rawdata
     cp /path/to/your/data/* /rawdata

In my case, I'll be working on UPPMAX (swedish national supercomputer). On UPPMAX some programs are already [available as modules](http://www.uppmax.uu.se/resources/software/installed-software/). I will assume that you are also using a computer with 16 CPUS. Please take this into account when reading this manual.