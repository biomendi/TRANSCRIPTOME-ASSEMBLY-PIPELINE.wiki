Raw data should be provided by your sequencing facility. 

However, in the following pipeline, tool command lines are exemplified using a small sample dataset from the [Illumina BodyMap 2.0 project](http://www.ensembl.info/blog/2011/05/24/human-bodymap-2-0-data-from-illumina/); specifically, the dataset contains paired-end 50bp reads from brain tissue.

    brain_1.fq
    brain_2.fq

You can **download sample data** from here: [brain_1.fq](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/blob/master/brain_1.fastq) & [brain_2.fq](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/blob/master/brain_2.fastq)

> **Remark:** as this Quick Guide uses _de-novo_ approach to build a transcriptome, it is uncommon to use human brain tissue. Rather, _de-novo_ assembly is often the preferred method to studying non-model organisms. Here, human brain tissue is used for demonstration purposes.  

Please copy all the content of these files (CTRL/CMD + A) and save it on your Desktop using a **plain text editor**, such as jEdit (UNIX) or TextWrangler (MACINTOSH). 

Once you have your data, open the Terminal and login to your remote machine:

    ssh smontero@milou.uppmax.uu.se

Create a new folder in your remote home directory (*) like so:

     mkdir /home/smontero/raw_data
     cd /home/smontero/raw_data

Open a **new** Terminal tab and transfer your files from your local host to the remote host:  

     scp /path/to/your/Desktop/brain_1.fq smontero@milou.uppmax.uu.se:/home/smontero/raw_data
     scp /path/to/your/Desktop/brain_2.fq smontero@milou.uppmax.uu.se:/home/smontero/raw_data

Now you can take a look to your data:

    head brain_1.fq

Must look like this:

    @ERR030882.1482 HWI-BRUNOP16X_0001:3:1:16997:4347#0/1
    NNCAAATACAGATGAGGGTACTAAAGTTGTCTTGGTTTTTATTTTATTAT
    +
    ##################################################
    @ERR030882.2595 HWI-BRUNOP16X_0001:3:1:6649:5175#0/1
    NNCACATCTTTATTGGAAAGGCACAGCTAAGCCCACCCTTGATACAGCAT
    +
    ##++***,*)FFFFFFFFFFFFFFFFFFFFFFFFFFF<<FFFFFFF<FFF
    @ERR030882.5778 HWI-BRUNOP16X_0001:3:1:17645:6013#0/1
    NNCCCTCTCAATGGCTCCCAAGACCTGCTGCTGGTGCTCTTGGGAGAGGT

....................................

END OF THIS SECTION

....................................

Easy, right? Next step: [Quality control](https://github.com/biomendi/Pipeline/wiki/Quality-control)

------------------------
(*) Please note that my remote home directory is: '/home/smontero'

**Important:** in my case, I used [UPPMAX](http://uppmax.uu.se/) (Swedish National Supercomputer) to set-up this pipeline. On UPPMAX some programs are already [available as modules](http://www.uppmax.uu.se/resources/software/installed-software/) and so it is not necessary for me to install them again. You may need to install some programs on your own machine. Also, UPPMAX has several computing nodes with a number of CPUS. Most times I have used 16 CPUS. 

Please take this into account when reading this manual!