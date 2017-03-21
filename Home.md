## **PRACTICAL GUIDE TO BUILD DE-NOVO TRANSCRIPTOME ASSEMBLIES FOR NON-MODEL ORGANISMS**

![](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/blob/master/assembly.png)
![](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/blob/master/uppmax-1.png)

This is a pipeline that you can use to pre-process, reconstruct and analyze de-novo transcriptome assemblies using RNA-Seq data. Please consider adapting file names and paths for your own use. For any inquiry, please contact me: santiago.montero@ebd.csic.es

### Pipeline Overview

1. [Get your RNA-Seq data](https://github.com/biomendi/Pipeline/wiki/Get-your-RNA-Seq-Data)

2. [Quality control](https://github.com/biomendi/Pipeline/wiki/Quality-control) (**FastQC**)

3. [rRNA removal](https://github.com/biomendi/Pipeline/wiki/rRNA-removal) (**SortMeRNA**)

4. [Quality trimming & adapter removal](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Quality-trimming-&-adapter-removal) (**Trimmomatic**)

5. [Quality control](https://github.com/biomendi/Pipeline/wiki/Quality-control) (**FastQC**) (again)

6. [Normalize data](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Normalize-data) (**Trinity**)

7. [Merge data](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Merge-data) (_only when you have multiple tissues per sample, if not, go to step 9_)

8. [Normalize data](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Normalize-data) (**Trinity**) (again)

9. [De-novo assembly](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/De-novo-assembly) (**Trinity**)

    * [Assembly validation](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Assembly-validation) (**Trinity**)

10. [Gene annotation](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Gene-annotation) (**Trinotate**)

***

### Citation

Montero-Mendieta et al. (2017): _Practical guide to build de-novo transcriptome assemblies for non-model organisms_. Available at: https://github.com/biomendi/PRACTICAL-GUIDE-TO-BUILD-DE-NOVO-TRANSCRIPTOME-ASSEMBLIES-FOR-NON-MODEL-ORGANISMS/wiki
         