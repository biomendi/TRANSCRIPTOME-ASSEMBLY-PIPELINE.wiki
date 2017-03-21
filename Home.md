## **PRACTICAL GUIDE TO BUILD DE-NOVO TRANSCRIPTOME ASSEMBLIES FOR NON-MODEL ORGANISMS**

![](https://ae90bc45-a-62cb3a1a-s-sites.googlegroups.com/site/santiagomonteromendieta/icons/assembly.png?attachauth=ANoY7cqgjOFuL5e_DaT-ooqjCCRiawLlUeqwrQQ3u_iSHX5NficpAO8kmjmjDtS2O2dRZbMRBwvbxai1nOGoZ2jtkm3dOYDJCevXpEu7c98sdZEJFNA9gOUUKWDjGp5rJ5rvT6olsePXOkceIEfC0ZDup3bZHHr3DsRxB02_ZyQ8NPRvDkcXt2EvqDo3CcGZe6Nm8c0vuN0Y33T4BWTB9iYWsfOYF_pEwzWz-KPmOIMnyMqavOtfNnU%3D&attredirects=0)
![](https://ae90bc45-a-62cb3a1a-s-sites.googlegroups.com/site/santiagomonteromendieta/icons/uppmax-1.png?attachauth=ANoY7couV3H6VaFdN-vBIhIHhyGIlOKwPb65LBhLEfrTOWVo0H3AeEaIVd1hA9QgxRKK4AAm7mUNfM9fWJSjiUAUTNcWtvMeX33MgbzEFtwo4cyeUBW8erGtgf5rTFfzPInNsiz5grhmnz1LDAZApP6IGOLT9jwK5R6xaArjr9-cKaluK4d6jVtK-PmUF0pe5xn1qspOcdhZQLfW3BEmxUEQrv-2v-X7_KX4p9YdsoLLLdkLGQF_eEQ%3D&attredirects=0)

[March 2017: This guide is in construction, no warranties]

This is a straightforward guide to help inexperienced users with pre-processing, assembling and functionally annotating a _de-novo_ transcriptome from RNA-seq data of non-model organisms. In order to successfully run all the steps, we recommend to use a linux computer with at least 8 cores. Please consider adapting file names and paths for your own use. For any inquiry, please contact: santiago.montero@ebd.csic.es

### Pipeline Overview

1. Software and data required

2. Quality control using FASTQC

3. Ribosomal RNA removal using SORTMERNA

4. Quality trimming and adapter removal using TRIMMOMATIC

5. Normalization using TRINITY

6. De-novo transcriptome assembly using TRINITY

7. Assembly validation

8. Functional annotation using TRINOTATE

![](https://ae90bc45-a-62cb3a1a-s-sites.googlegroups.com/site/santiagomonteromendieta/icons/RNA-seq%20data%20analysis%20GOOD%20copy.png?attachauth=ANoY7cpr-p1luPH1Ft-1a0CQ6S8kC0biiXuti9GAGfDrgN3NvLmnpWWPG6C49_vGzxY9Sj8kIyfS4AJ2fpXwUSoVCQu1jro8ZCDoQuqZr4lKbVCXKXGihcw0IGDDDOI6T7h8i_TJtev8f44_W1hPT5edEQaC8TM2gbas2oahVMztdXWCz8jyThoBVGkYEidiCGKMUHCsYKkSy-OjSi5QWZ1QQ9Z3ZHeVILdU0uSuVtV2JpqID4nngS3GrXB3skN0zw0qOYo4zTrbJ3zgEO1xc1sZOAoMm3jPzg%3D%3D&attredirects=0)

***

### Citation

Montero-Mendieta et al. (2017): _Practical guide to build de-novo transcriptome assemblies for non-model organisms_. Available at: https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki
         