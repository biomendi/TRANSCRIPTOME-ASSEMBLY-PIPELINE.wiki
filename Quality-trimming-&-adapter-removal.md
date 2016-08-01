As you may know, Illumina sequencers have certain issues we must solve. On the one hand, you may have noticed that the later cycles of the sequencing process have a lower average quality than the earliest cycles (you can see this is in the FastQC report generated on the [quality control](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Quality-control)). Therefore, low quality bases from the 3' must be filtered until the quality reaches a certain quality-threshold. On the other hand, partial adapter sequences can be found within sequenced reads. Removing these adapters can also significantly increase the aligned read proportion. 

To solve both problems, 

