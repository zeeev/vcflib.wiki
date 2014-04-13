# What is GPA++ ?

**Authors:**

Zev N Kronenberg, Mark Yandell. 

**Abstract:**

The application of population genomics to non-model organisms is greatly facilitated by the low cost of next generation sequencing (NGS).  Barriers, however, exist for using NGS data for population level analyses.  Traditional population genetic metrics, such as Fst¬, are not robust to the genotyping errors inherent in noisy NGS data.  Additionally, many older software tools were never designed to handle the volume of data produced by NGS pipelines. To overcome these limitations we have developed a flexible software library designed specifically for large and noisy NGS datasets.  The Genotype Phenotype Association Toolkit (GPAT) implements both traditional and novel population genetic methods in a single user-friendly framework.  GPAT consists of a suite of command-line tools and a Perl API that programmers can use to develop new applications. To date GPAT has been used successfully to identity genotype-phenotype associations in several real-world datasets including: domestic pigeons, Pox virus and pine rust fungus.  GPAT is open source and freely available for academic use.   

**GPA++:**

GPA++ is an extension of The Genotype Phenotype Association Toolkit. The perl implementation of GPA has more bells and whistles than GPA++, but lacks speed. 

# Installing GPA++

`git clone --recursive https://github.com/jewmanchue/vcflib.git vcflib` 

`cd vcflib`

`make`

All program can be found in vcflib/bin.  An example of running one of the programs:

bin/bFst --help

GPA++ uses the Erik Garrison's vcflib [(git profile)](https://github.com/ekg) for parsing and indexing VCF files.  Many thanks to Erik.

# Association testing with GPA++

GPA++ has three tools to test for population divergence at a SNV/SNP: wcFst, bFst, and pFst.  A dataset from a recent publication [(Shapiro et al.)](http://www.ncbi.nlm.nih.gov/pubmed/23371554) is provided with GPA++ for testing and tutorial purposes only. The file scaffold612.vcf, found in vcflib/sampls comprises genotypes of pigeons.  The _Ephb2_ locus ~600KB is strongly associated with the head crest phenotype.  


## pFst - probabilistic Fst

pFst models the allele frequency spectrum of two populations (target and background) using the beta distribution.  The two parameters (alpha and beta) can be estimated using genotype counts or genotype likelihoods.  Once the parameters have been estimated pFst reports the probability of observing the target's allele frequency given the background.  By default genotype likelihoods are used as it can compensate for NGS genotyping errors.  If genotype likelihoods are not available for each genotype the "count" flag can be used to only use the genotypes.  


### Running distributed example:

**WARNING code blocks scroll horizontally**

`../bin/pFst --target 47,66,71,75,76,84,89,92 --background 48,49,50,51,52,53,67,68,68,69,70,72,72,74,77,78,79,80,81,82,83,85,86,87,88,90,91 --deltaaf 0.0 --file scaffold612.vcf --counts   > 612.counts`

`R --vanilla < ../bin/plotPfst.R --args 612.counts `

The resulting output:

![with-counts](https://github.com/jewmanchue/vcflib/raw/master/examples/612.counts_FriApr11_13_16_42.png)



`cd samples`
`../bin/pFst --target 47,66,71,75,76,84,89,92 --background 48,49,50,51,52,53,67,68,68,69,70,72,72,74,77,78,79,80,81,82,83,85,86,87,88,90,91 --deltaaf 0.0 --file scaffold612.vcf > 612.nocounts`

`R --vanilla < ../bin/plotWCfst.R --args 612.wcfst.txt`


The resulting output:

![without-counts](https://github.com/jewmanchue/vcflib/raw/master/examples/612.nocounts_FriApr11_13_16_38.png)

While the differences are visually subtle, genome-wide pFst run with counts has a higher signal to noise ratio. Use genotype likelihood when available! 

## bFst

A Bayesian approach to Fst is calculated in bFST.  The fundamental concept was described by Kent Holsinger [(paper link)](http://digitalcommons.uconn.edu/cgi/viewcontent.cgi?article=1003&context=eeb_articles). This concept has been extended to use genotype likelihoods.  The major advantage of bFst is Fst credible intervals can be obtained. bFst uses Metropolis Hastings to sample the posterior of Fst and therefore it is very computationally expensive. bFst is only fit for assaying small genomic regions regions.  

### Running distributed example:

`cd samples`
`../bin/bFst --target 47,66,71,75,76,84,89,92 --background 48,49,50,51,52,53,67,68,68,69,70,72,72,74,77,78,79,80,81,82,83,85,86,87,88,90,91 --deltaaf 0.0 --file scaffold612.vcf > 612.bFst`
`R --vanilla < ../bin/plotBfst.R --args 612.bFst`

The resulting output:

![bFst](https://github.com/jewmanchue/vcflib/raw/master/examples/612.bFst_SatApr12_12_29_17.png)

## wcFst

Weir and Cockerham's Fst estimator is implemented in wcFst [(paywal - paper link)](http://www.jstor.org/stable/2408641).  wcFst uses the called genotypes with no error modeling. 

### Running distributed example:

`cd samples`
`../bin/wcFst --target 47,66,71,75,76,84,89,92 --background 48,49,50,51,52,53,67,68,68,69,70,72,72,74,77,78,79,80,81,82,83,85,86,87,88,90,91 --deltaaf 0.0 --file scaffold612.vcf --counts   > 612.wcfst.txt`
`R --vanilla < ../bin/plotWCfst.R --args 612.wcfst.txt`

The resulting output:

![wc-fst](https://github.com/jewmanchue/vcflib/raw/master/examples/612.wcfst.txt_FriApr11_13_17_02.png)