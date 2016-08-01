If you have multiple tissues by sample (let's say: intestine, liver, spleen) you must concatenate them before performing [De-novo assembly](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/De-novo-assembly).

First, go to the folder where your normalized tissues are:

    cd /home/smontero/results/normalized_data

UNIX systems have a built-in command for concatenating files. So, just do:

    cat intestine_left_P_qtrim.fastq.normalized_K25_C50_pctSD200.fq liver_left_P_qtrim.fastq.normalized_K25_C50_pctSD200.fq spleen_left_P_qtrim.fastq.normalized_K25_C50_pctSD200.fq

