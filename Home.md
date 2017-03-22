## **PRACTICAL GUIDE TO BUILD DE-NOVO TRANSCRIPTOME ASSEMBLIES FOR NON-MODEL ORGANISMS**

![](https://ae90bc45-a-62cb3a1a-s-sites.googlegroups.com/site/santiagomonteromendieta/icons/assembly.png?attachauth=ANoY7cqgjOFuL5e_DaT-ooqjCCRiawLlUeqwrQQ3u_iSHX5NficpAO8kmjmjDtS2O2dRZbMRBwvbxai1nOGoZ2jtkm3dOYDJCevXpEu7c98sdZEJFNA9gOUUKWDjGp5rJ5rvT6olsePXOkceIEfC0ZDup3bZHHr3DsRxB02_ZyQ8NPRvDkcXt2EvqDo3CcGZe6Nm8c0vuN0Y33T4BWTB9iYWsfOYF_pEwzWz-KPmOIMnyMqavOtfNnU%3D&attredirects=0)
![](https://ae90bc45-a-62cb3a1a-s-sites.googlegroups.com/site/santiagomonteromendieta/icons/uppmax-1.png?attachauth=ANoY7couV3H6VaFdN-vBIhIHhyGIlOKwPb65LBhLEfrTOWVo0H3AeEaIVd1hA9QgxRKK4AAm7mUNfM9fWJSjiUAUTNcWtvMeX33MgbzEFtwo4cyeUBW8erGtgf5rTFfzPInNsiz5grhmnz1LDAZApP6IGOLT9jwK5R6xaArjr9-cKaluK4d6jVtK-PmUF0pe5xn1qspOcdhZQLfW3BEmxUEQrv-2v-X7_KX4p9YdsoLLLdkLGQF_eEQ%3D&attredirects=0)

[March 2017: This guide is in construction, no warranties]

This is a straightforward guide to help inexperienced users with pre-processing, assembling and functionally annotating a _de-novo_ transcriptome from RNA-seq data of non-model organisms. In order to successfully run all the steps, we recommend to use a linux computer with at least 8 cores. Please consider adapting file names and paths for your own use. For any inquiry, please contact: santiago.montero@ebd.csic.es

### Pipeline Overview

[1. Software and data required](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/1.-Software-and-data-required)

[2. Quality control using FASTQC](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/2.-Quality-control-using-FASTQC)

[3. Ribosomal RNA removal using SORTMERNA](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/3.-Ribosomal-RNA-removal-using-SORTMERNA)

[4. Quality trimming and adapter removal using TRIMMOMATIC](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/4.-Quality-trimming-and-adapter-removal-using-TRIMMOMATIC)

[5. Normalization using TRINITY](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/5.-Normalization-using-TRINITY)

[6. De-novo transcriptome assembly using TRINITY](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/6.-De-novo-transcriptome-assembly-using-TRINITY)

[7. Assembly validation using BOWTIE, BUSCO & BLASTX](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/7.-Assembly-validation-using-BOWTIE,-BUSCO-&-BLASTX)

[8. Functional annotation using TRINOTATE](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/8.-Functional-annotation-using-TRINOTATE)

![](https://ae90bc45-a-62cb3a1a-s-sites.googlegroups.com/site/santiagomonteromendieta/icons/RNA-seq%20data%20analysis%20GOOD%20copy.png?attachauth=ANoY7cpGmY7fe6PtFZz2P5skC99rtSH_C3b4stcGoJvDKP01xj7PeeDHdI_eFI-ZkeaEod-5TWmPMIxVdlB8vITO-iq6OlkTB9TVbB5Lm70KzURzEphB_PRWYASJLvhab_bZh8xKnN2K1VDk-BDpT0CeAfcDerbIF9-pvQvJoZ-y9HbMxgU9MJjgiY4gmGbg23QbbAWM0zUJeKsmVWAm7wRZxylPYo0NKdN6GSA_TqGp5SoqGUM1qcMg33K_7n8oO0dKHmm-_N_8MX7YfLzvyryt1Qm4rhHW8w%3D%3D&attredirects=0)

***

### Citation

Montero-Mendieta et al. (2017): _Practical guide to build de-novo transcriptome assemblies for non-model organisms_. Available at: https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki
         