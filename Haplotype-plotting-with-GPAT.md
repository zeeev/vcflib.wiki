### Running provided example

```
bin/plotHaps --target  1,20,25,29,30,38,43,46 --file ~/gpat/samples/scaffold612.phased.vcf.gz  --type GP --region scaffold612:550000-650000 > headCrest.haps.txt
 1332  R --vanilla < bin/plotHaplotypes.R --args headCrest.haps.txt
```

Notice that the VCF file must be compressed and tabix indexed.  It is advised to only plot small genomic regions.  The size of the PDF grows quickly as the number of SNPs is increased.

Resulting plot:

![hapPlot](https://github.com/jewmanchue/vcflib/raw/master/examples/headCrest.haps.txt_ThuMay29_15_08_53.png)

Each row in the figure represents a single haplotype.  Haplotypes are clustered based on similarity.  The clustering diagram is plotted below the haplotype image.
