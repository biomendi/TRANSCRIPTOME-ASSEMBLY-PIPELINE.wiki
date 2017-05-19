## **PRACTICAL GUIDE TO BUILD DE-NOVO TRANSCRIPTOME ASSEMBLIES FOR NON-MODEL ORGANISMS**

![](https://ae90bc45-a-62cb3a1a-s-sites.googlegroups.com/site/santiagomonteromendieta/icons/assembly.png?attachauth=ANoY7cqgjOFuL5e_DaT-ooqjCCRiawLlUeqwrQQ3u_iSHX5NficpAO8kmjmjDtS2O2dRZbMRBwvbxai1nOGoZ2jtkm3dOYDJCevXpEu7c98sdZEJFNA9gOUUKWDjGp5rJ5rvT6olsePXOkceIEfC0ZDup3bZHHr3DsRxB02_ZyQ8NPRvDkcXt2EvqDo3CcGZe6Nm8c0vuN0Y33T4BWTB9iYWsfOYF_pEwzWz-KPmOIMnyMqavOtfNnU%3D&attredirects=0)
![](https://ae90bc45-a-62cb3a1a-s-sites.googlegroups.com/site/santiagomonteromendieta/icons/uppmax-1.png?attachauth=ANoY7couV3H6VaFdN-vBIhIHhyGIlOKwPb65LBhLEfrTOWVo0H3AeEaIVd1hA9QgxRKK4AAm7mUNfM9fWJSjiUAUTNcWtvMeX33MgbzEFtwo4cyeUBW8erGtgf5rTFfzPInNsiz5grhmnz1LDAZApP6IGOLT9jwK5R6xaArjr9-cKaluK4d6jVtK-PmUF0pe5xn1qspOcdhZQLfW3BEmxUEQrv-2v-X7_KX4p9YdsoLLLdkLGQF_eEQ%3D&attredirects=0)


This is a simple workflow to assist the inexperienced user with pre-processing, assembling and functionally annotating a _de-novo_ transcriptome from RNA-seq data of non-model organisms. In order to successfully run all the steps, we recommend to use a linux computer with at least 8 cores. Please consider adapting file names and paths for your own use. For any inquiry, please contact: santiago.montero@ebd.csic.es

### Guide Overview

[1. Software and data required](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/1.-Software-and-data-required)

[2. Quality control using FASTQC](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/2.-Quality-control-using-FASTQC)

[3. Ribosomal RNA removal using SORTMERNA](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/3.-Ribosomal-RNA-removal-using-SORTMERNA)

[4. Quality trimming and adapter removal using TRIMMOMATIC](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/4.-Quality-trimming-and-adapter-removal-using-TRIMMOMATIC)

[5. Normalization using TRINITY](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/5.-Normalization-using-TRINITY)

[6. De-novo transcriptome assembly using TRINITY](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/6.-De-novo-transcriptome-assembly-using-TRINITY)

[7. Assembly validation using BOWTIE, BUSCO & BLASTX](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/7.-Assembly-validation-using-BOWTIE,-BUSCO-&-BLASTX)

[8. Functional annotation using TRINOTATE](https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki/8.-Functional-annotation-using-TRINOTATE)

![](https://ae90bc45-a-62cb3a1a-s-sites.googlegroups.com/site/santiagomonteromendieta/icons/RNA-seq%20data%20analysis%20GOOD%20copy%203.png?attachauth=ANoY7cokkHpTEfoAXKDr35kdX8wiSTfuhabC4JKSyDrY5opgXAnm3d3oWgOD74Qr2Gi8quufE-patr8o6ePAlwb8e-1NAn1BCfbQ8VhV7mphwcCJkM89ladcFwNNe5e9aXN3nzXdbW6-R_FvPgPx5Wd5Tzrvb36GYyjH3H2wrm5ANmmQxI6PX8nKG_H_8fOwJ2ApW2cSQVampQG3kxl776AgKaByIU1U7NfwAd1WgbZMqs-eujrXy_m8tuLQylQjUsKx09HSpvUjxG105RD9NrZqe9oF5VGOjQ%3D%3D&attredirects=0)

***

### Citation

Montero-Mendieta S, Grabherr M, Lantz H, De la Riva I, Leonard JA, Webster MT, Vilà C. (2017) First de-novo transcriptome assembly of a South American frog, Oreobates cruralis, enables population genomic studies of Neotropical amphibians. PeerJ Preprints 5:e2980v1 https://doi.org/10.7287/peerj.preprints.2980v1         