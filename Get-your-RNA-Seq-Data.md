Raw data should be provided by your sequencing facility. 

In the following pipeline, tool command lines are exemplified using a paired-end (PE) FASTQ formatted file set, named accordingly to which tissue they belong to: 

    [brain_1.fastq](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/blob/master/brain_1.fastq)

    [brain_2.fastq](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/blob/master/brain_2.fastq)

First, you need to know **where** is your data. In my case, sequencing data was stored in [UPPMAX](http://uppmax.uu.se/) (Swedish national supercomputer). UPPMAX is actually the remote machine I will use to analyze my RNA-seq data. So that's very convenient for me :-) 

Once you have found your data, login to your remote machine:

    ssh smontero@milou.uppmax.uu.se

Create a new folder in your home directory (*) and store your data in:

     mkdir /home/smontero/raw_data
     cp /path/to/your/data/* /home/smontero/raw_data

....................................

END OF THIS SECTION

....................................

Easy, right? Next step: [Quality control](https://github.com/biomendi/Pipeline/wiki/Quality-control)

------------------------
(*) Please note that my home directory is: '/home/smontero'

**Important!** In my case, I used UPPMAX to set-up this pipeline. On UPPMAX some programs are already [available as modules](http://www.uppmax.uu.se/resources/software/installed-software/) and so it is not necessary for me to install them again. You may need to install some programs on your own machine. Also, UPPMAX has several computing nodes with a number of CPUS. Most times I have used 16 CPUS. 

Please take this into account when reading this manual!