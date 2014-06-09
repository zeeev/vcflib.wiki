## Description

XPEHH is a popular tool for examining the differences in haplotype decay between two populations. For further reading follow the link: [Sabeti et al. 2007(http://www.nature.com/nature/journal/v449/n7164/full/nature06250.html).  The standard implementation of XPEHH requires phased and imputed genotypes.

```

Running gl-XPEHH with provided un-phased:

```
cd samples 
bgzip scaffold612.vcf
tabix -p vcf scaffold612.vcf.gz

bin/gl-XPEHH --target  1,20,25,29,30,38,43,46  --background  \
2,3,4,5,6,7,21,22,22,23,24,26,26,28,31,32,33,34,35,36,37,39,40,41,42,44,45  --file \
samples/scaffold612.vcf.gz  --phased 0 --region scaffold612 > t.txt 

 R --vanilla < bin/plotXPEHH.R --args t.txt 

```

The resulting plot:

![xpehh](https://github.com/jewmanchue/vcflib/raw/master/examples/xp-unphased.txt_TueApr29_13_20_58.png)


Running gl-XPEHH with provided BEGALE-phased data:

```

bin/gl-XPEHH --target  1,20,25,29,30,38,43,46  --background \
2,3,4,5,6,7,21,22,22,23,24,26,26,28,31,32,33,34,35,36,37,39,40,41,42,44,45  --file \
samples/scaffold612.vcf.gz  --phased 1 --region scaffold612 > t.txt 

 R --vanilla < bin/plotXPEHH.R --args t.txt 

```

The resulting plot:

![xpehhphase](https://github.com/jewmanchue/vcflib/raw/master/examples/xp-phased.txt_TueApr29_13_20_47.png)