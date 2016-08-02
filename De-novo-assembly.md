[_De-novo_ assembly](https://en.wikipedia.org/wiki/De_novo_transcriptome_assembly) is the method of creating a transcriptome without the aid of a reference genome. _De-novo_ assembly is often the preferred method to studying non-model organisms, since it is cheaper and easier than building a genome, and reference-based methods are not possible without an existing genome. The transcriptomes of these organisms can thus reveal novel proteins and their isoforms that are implicated in such unique biological phenomena.



$TRINITY_HOME/Trinity --seqType fq --SS_lib_type RF --left intestine_left_P_qtrim.fastq.normalized_K25_C50_pctSD200.fq --right intestine_right_P_qtrim.fastq.normalized_K25_C50_pctSD200.fq --CPU 16 --max_memory 100G  --output /home/smontero/results/de_novo_assemby



