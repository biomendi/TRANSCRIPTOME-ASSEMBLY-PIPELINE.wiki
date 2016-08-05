* Software needed: [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)

[_De-novo_ transcriptome assembly](https://en.wikipedia.org/wiki/De_novo_transcriptome_assembly) is the method of creating a transcriptome without the aid of a reference genome. _De-novo_ assembly is often the preferred method to studying non-model organisms, since it is cheaper and easier than building a genome, and reference-based methods are not possible without an existing genome. The transcriptomes of these organisms can thus reveal novel proteins and their isoforms that are implicated in such unique biological phenomena.

**To _de-novo_ assembly your reads use [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki).**

First, make Trinity available by using the ‘module load’ command. If Trinity is not installed in your machine, you must [download it](https://github.com/trinityrnaseq/trinityrnaseq/releases) and install it on your own. 

    module load bioinfo-tools
    module load trinity

Then, create a new folder to store your assembly results.

    mkdir /home/smontero/results/de_novo_assembly

However, for convenience go to the folder where normalized data is:

    cd /home/smontero/results/normalized_data

### How to run _De-novo_ assembly in Trinity?

Now, you can perform a _de-novo_ assembly (*) like so:

    $TRINITY_HOME/Trinity --seqType fq --SS_lib_type RF --left brain_left_P_qtrim.fq.normalized_K25_C50_pctSD200.fq \
    --right brain_right_P_qtrim.fq.normalized_K25_C50_pctSD200.fq --CPU 16 --max_memory 100G  --output /home/smontero/results/de_novo_assemby

The parameters used to perform _de-novo_ assembly are defined as follows:

* `--seqType fq`: data is on FASTQ format.
* `--SS_lib_type RF`: used for paired-end reads to reflect both ends. 
* `--left brain_left_P_qtrim.fq.normalized_K25_C50_pctSD200.fq`: left reads.
* `--right brain_right_P_qtrim.fq.normalized_K25_C50_pctSD200.fq`: right reads.
* `--CPU 16`: number of threads to use.
* `--max_memory 100G`: number of GB of RAM to use. 
* `--output`: name of directory for output.

As a result, you get an assembled transcript fasta file:

    Trinity.fasta 

....................................

END OF THIS SECTION

....................................

Now check the overall quality of your assembly: Mapping reads back to assembly   

Easy right? Next step: [Assembly validation](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Assembly-validation/_edit)

***
(*) Running a typical Trinity job requires ~1 hour and ~1G RAM per ~1 million PE reads.
