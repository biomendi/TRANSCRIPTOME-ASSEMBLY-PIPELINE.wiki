When no reference genome is available to assist in the assembly, a de-novo transcriptome assembly is needed. This is often the case for non-model organisms. 

We used [TRINITY](https://github.com/trinityrnaseq/trinityrnaseq/ ) for the de-novo assembly:

    /path_to_trinity/Trinity --seqType fq --SS_lib_type RF \
    --left /path_to_normalized_data/reads_left_P_qtrim.fq.normalized_K25_C50_pctSD200.fq \
    --right /path_to_normalized_data/reads_right_P_qtrim.fq.normalized_K25_C50_pctSD200.fq \
    --CPU 8 --max_memory 100G --output /path_to_transcriptome

The parameters are defined as follows:

* `--seqType fq`: data is on FASTQ format.
* `--SS_lib_type RF`: used for paired-end reads to reflect both ends. 
* `--left brain_left_P_qtrim.fq.normalized_K25_C50_pctSD200.fq`: left reads.
* `--right brain_right_P_qtrim.fq.normalized_K25_C50_pctSD200.fq`: right reads.
* `--CPU 8`: number of threads to use.
* `--max_memory 100G`: number of GB of RAM to use. 
* `--output`: name of directory for output.

As a result, we obtained a FASTA file containing the assembled transcripts:

    Trinity.fasta 
..................................................................................................................................................

                                       END OF THIS SECTION
..................................................................................................................................................

Next step:

***
(*) Running a typical Trinity job requires ~1 hour and ~1G RAM per ~1 million PE reads.
