* Software needed: [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)

Large RNA-seq data sets (e.g. > 300M paired end reads) will have a large excess of reads corresponding to moderately and highly expressed transcripts, and these are far more than what are needed for their assembly. By removing the excess reads, you can lower memory consumption and speed up the assembly process. In silico normalization is an effective way of identifying and removing those excess reads.

**Normalize your reads using the [In Silico Normalization](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Trinity-Insilico-Normalization) script integrated into [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki) :** 

> **Remark:** in small datasets, such as the 'brain' sample dataset used here, normalization may not be needed.

First, make Trinity available by using the ‘module load’ command. If Trinity is not installed in your machine, you must [download it](https://github.com/trinityrnaseq/trinityrnaseq/releases) and install it on your own. 

    module load bioinfo-tools
    module load trinity

Then, create a new folder to store your normalized data.

    mkdir /home/smontero/results/normalized_data

However, for convenience you go to the folder where your trimmed reads are:

    cd /home/smontero/results/Trimmomatic/

### How to run In Silico Normalization?

Now you can run normalization like so: 

    /sw/apps/bioinfo/trinity/2.1.0/milou/util/insilico_read_normalization.pl --seqType fq --JM 100G --max_cov 50 \
    --left brain_left_P_qtrim.fq --right brain_right_P_qtrim.fq --pairs_together --PARALLEL_STATS --CPU 16 \
    --output /home/smontero/results/normalized_data

The parameters used for In Silico Normalization are defined as follows:

* `--seqType fq`: data is FASTQ.
* `--JM 100G`: number of GB of RAM to use for k-mer counting.
* `--max_cov 50`: targeted maximum coverage for reads.
* `--left brain_left_P_qtrim.fq`: left reads.
* `--right brain_right_P_qtrim.fq`: right reads.
* `--pairs_together`: process paired reads at the same time.
* `--PARALLEL_STATS`: generate read stats in parallel for paired reads.
* `--CPU 16`: number of threads to use.
* `--output`: name of directory for output.


As result, you get your normalized files: 

    brain_left_P_qtrim.fq.normalized_K25_C50_pctSD200.fq
    brain_right_P_qtrim.fq.normalized_K25_C50_pctSD200.fq

....................................

END OF THIS SECTION

....................................

Easy right? Next step: [Merge data](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Merge-data)

**Ops!** Skip this in case you only have one single tissues per sample. Also, skip this if you have already merged your data and performed the 2nd normalization. 

If so, please go to: [De-novo assembly](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/De-novo-assembly)