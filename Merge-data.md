If you have multiple tissues by sample (let's say: intestine, liver, spleen) you must concatenate them before performing [De-novo assembly](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/De-novo-assembly).

First, go to the folder where your normalized tissues are:

    cd /home/smontero/results/normalized_data

UNIX systems have a built-in command for concatenating files. But remember, you should concatenate left and right reads 
separately!

So for the left reads, just do:

    cat intestine_left_P_qtrim.fastq.normalized_K25_C50_pctSD200.fq liver_left_P_qtrim.fastq.normalized_K25_C50_pctSD200.fq\ 
    spleen_left_P_qtrim.fastq.normalized_K25_C50_pctSD200.fq > alltissues_left.fq

and for the right reads:

    cat intestine_right_P_qtrim.fastq.normalized_K25_C50_pctSD200.fq liver_right_P_qtrim.fastq.normalized_K25_C50_pctSD200.fq\ 
    spleen_right_P_qtrim.fastq.normalized_K25_C50_pctSD200.fq > alltissues_right.fq

Easy right? Next step: [Normalize data](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Normalize-data) (2nd time).

**Ops!** Skip this if you have already normalized your data after merging tissues. 

If so, please go to: [De-novo assembly](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/De-novo-assembly)
