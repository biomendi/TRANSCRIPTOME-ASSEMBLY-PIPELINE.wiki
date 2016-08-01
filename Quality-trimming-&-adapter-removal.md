* Software needed: [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)

As you may know, Illumina sequencers have certain issues we must solve. On the one hand, you may have noticed that the later cycles of the sequencing process have a lower average quality than the earliest cycles. Therefore, low quality bases from the 3' must be filtered until the quality reaches a certain quality-threshold. On the other hand, partial adapter sequences can be found within sequenced reads. Removing these adapters can also significantly increase the aligned read proportion. Both issues can be seen in the FastQC report generated on the [quality control](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Quality-control) phase.

To solve both problems (quality trimming and adapter removal), I used [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic).



