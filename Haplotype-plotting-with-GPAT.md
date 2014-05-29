bin/plotHaps --target  1,20,25,29,30,38,43,46 --file ~/gpat/samples/scaffold612.phased.vcf.gz  --type GP --region scaffold612:550000-650000 > headCrest.haps.txt
 1332  R --vanilla < bin/plotHaplotypes.R --args headCrest.haps.txt

![hapPlot](https://github.com/jewmanchue/vcflib/raw/master/examples/headCrest.haps.txt_ThuMay29_15_08_53.pdf)