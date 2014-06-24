Under artificial selection a particular haplotype is enriched in the target group compared to the background group.  hapLrt compares the distribution of the haplotype lengths in the target to the background.  If the two distributions are different hapLrt a significant p-value is assigned. 

HapLRT scores each SNP by generating the distribution of haplotype lengths for the target and background. For each SNP hapLRT measures the number of SNPs required to ablate haplotype sharing in each population (target and background).  This distribution of lengths for the target and background is modeled with an exponential distribution.  A p-value is calculated using a likelihood ratio test which is chi-Squared distributed with one degree of freedom.    


### Running the provided example:

```
bin/hapLrt --target  1,20,25,29,30,38,43,46  --background 2,3,4,5,6,7,21,22,22,23,24,26,26,28,31,32,33,34,35,36,37,39,40,41,42,44,45 --file samples/scaffold612.phased.vcf.gz --type GP > t.hapLRT.txt
R --vanilla < bin/plotHapLrt.R --args ~/gpat/t.hapLRT.txt
```

The resulting plot:
![hapLRT](https://github.com/jewmanchue/vcflib/raw/master/examples/t.hapass.txt_TueJun24_11_52_08.png)

Negative values are SNPs where the background haplotypes are longer than the target haplotypes.  For comparison XP-EHH is plotted below.  The signal to noise ratio is much cleaner in hapLrt than XP-EHH.


![xpehh](https://github.com/jewmanchue/vcflib/raw/master/examples/xp-phased.txt_TueApr29_13_20_47.png)