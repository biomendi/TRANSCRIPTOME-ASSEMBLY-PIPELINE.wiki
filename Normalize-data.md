* Software needed: [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)

Large RNA-seq data sets will have a large excess of reads corresponding to moderately and highly expressed transcripts, and these are far more than what are needed for their assembly. By removing the excess reads, we can lower memory consumption and speed up the assembly process. In silico normalization is an effective way of identifying and removing those excess reads.

First, we make Trinity available by using the ‘module load’ command. If Trinity is not installed in your machine, you must [download it](https://github.com/trinityrnaseq/trinityrnaseq/releases) and install it on your own. 

    module load bioinfo-tools
    module load trinity

### How to run In Silico Normalization?


