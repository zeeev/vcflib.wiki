# Association testing with GPA++

GPA++ has three tools to test for population divergence at a SNV/SNP: wcFst, bFst, and pFst.  A dataset from a recent publication [(Shapiro et al.)](http://www.ncbi.nlm.nih.gov/pubmed/23371554) is provided with GPA++ for testing and tutorial purposes only. The file scaffold612.vcf, found in vcflib/sampls comprises genotypes of pigeons.  The _Ephb2_ locus ~600KB is strongly associated with the head crest phenotype.  


## pFst - probabilistic Fst

pFst models the allele frequency spectrum of two populations (target and background) using the beta distribution.  The two parameters (alpha and beta) can be estimated using genotype counts or genotype likelihoods.  Once the parameters have been estimated pFst reports the probability of observing the target's allele frequency given the background.  By default genotype likelihoods are used as it can compensate for NGS genotyping errors.  If genotype likelihoods are not available for each genotype the "count" flag can be used to only use the genotypes.  

### Usage for pFst :
```
INFO: help
INFO: description:
     pFst is a probabilistic approach for detecting differences in allele frequencies between two populations,           
     a target and background.  pFst uses the conjugated form of the beta-binomial distributions to estimate              
     the posterior distribution for the background's allele frequency.  pFst calculates the probability of observing     
     the target's allele frequency given the posterior distribution of the background. By default	
     pFst uses the genotype likelihoods to estimate alpha, beta and the allele frequency of the target group.  If you would like to assume	
     all genotypes are correct set the count flag equal to one.                                    

Output : 3 columns :     
     1. seqid            
     2. position         
     3. pFst probability 

INFO: usage:  pFst --target 0,1,2,3,4,5,6,7 --background 11,12,13,16,17,19,22 --file my.vcf --deltaaf 0.1

INFO: required: t,target     -- a zero bases comma seperated list of target individuals corrisponding to VCF columns
INFO: required: b,background -- a zero bases comma seperated list of background individuals corrisponding to VCF columns
INFO: required: f,file a     -- proper formatted VCF.  the FORMAT field MUST contain "PL"
INFO: optional: d,deltaaf    -- skip sites where the difference in allele frequencies is less than deltaaf, default is zero
INFO: optional: c,counts     -- use genotype counts rather than genotype likelihoods to estimate parameters, default false

INFO: version 1.0.0 ; date: April 2014 ; author: Zev Kronenberg; email : zev.kronenberg@utah.edu

```

### Running provided example:

**WARNING code blocks scroll horizontally**

```
../bin/pFst --target 47,66,71,75,76,84,89,92 --background 48,49,50,51,52,53,67,68,68,69,70,72,72,74,77,78,79,80,81,82,83,85,86,87,88,90,91 --deltaaf 0.0 --file scaffold612.vcf --counts   > 612.counts
R --vanilla < ../bin/plotPfst.R --args 612.counts 

```

The resulting output:

![with-counts](https://github.com/jewmanchue/vcflib/raw/master/examples/612.counts_FriApr11_13_16_42.png)


```
cd samples
../bin/pFst --target 47,66,71,75,76,84,89,92 --background 48,49,50,51,52,53,67,68,68,69,70,72,72,74,77,78,79,80,81,82,83,85,86,87,88,90,91 --deltaaf 0.0 --file scaffold612.vcf > 612.nocounts
R --vanilla < ../bin/plotPfst.R --args 612.nocounts
```


The resulting output:

![without-counts](https://github.com/jewmanchue/vcflib/raw/master/examples/612.nocounts_FriApr11_13_16_38.png)

While the differences are visually subtle, genome-wide pFst run with counts has a higher signal to noise ratio. Use genotype likelihood when available! 

## bFst

A Bayesian approach to Fst is calculated in bFST.  The fundamental concept was described by Kent Holsinger [(paper link)](http://digitalcommons.uconn.edu/cgi/viewcontent.cgi?article=1003&context=eeb_articles). This concept has been extended to use genotype likelihoods.  The major advantage of bFst is Fst credible intervals can be obtained. bFst uses Metropolis Hastings to sample the posterior of Fst and therefore it is very computationally expensive. bFst is only fit for assaying small genomic regions regions.  

### Running distributed example:

```
cd samples
../bin/bFst --target 47,66,71,75,76,84,89,92 --background 48,49,50,51,52,53,67,68,68,69,70,72,72,74,77,78,79,80,81,82,83,85,86,87,88,90,91 --deltaaf 0.0 --file scaffold612.vcf > 612.bFst
R --vanilla < ../bin/plotBfst.R --args 612.bFst

```
The resulting output:

![bFst](https://github.com/jewmanchue/vcflib/raw/master/examples/612.bFst_SatApr12_12_29_17.png)

## wcFst

Weir and Cockerham's Fst estimator is implemented in wcFst [(paywal - paper link)](http://www.jstor.org/stable/2408641).  wcFst uses the called genotypes with no error modeling. 

### Usage for wcFst :
```
INFO: help
INFO: description:
      wcFst is Weir & Cockerham's Fst for two populations.  Negative values are VALID,  
      they are sites with excessive hetrozygosity. For more information see Evolution, Vol. 38 N. 6 Nov 1984. 
      Specifically wcFst uses equations 1,2,3,4.                                                              

Output : 3 columns :     
     1. seqid            
     2. position         
     3. wcFst            

INFO: usage:  wcFst --target 0,1,2,3,4,5,6,7 --background 11,12,13,16,17,19,22 --file my.vcf --deltaaf 0.1

INFO: required: t,target     -- a zero bases comma seperated list of target individuals corrisponding to VCF columns
INFO: required: b,background -- a zero bases comma seperated list of background individuals corrisponding to VCF columns
INFO: required: f,file a     -- proper formatted VCF.  the FORMAT field MUST contain "PL"
INFO: optional: d,deltaaf    -- skip sites where the difference in allele frequencies is less than deltaaf, default is zero

INFO: version 1.0.0 ; date: April 2014 ; author: Zev Kronenberg; email : zev.kronenberg@utah.edu 
```

### Running distributed example:

```
cd samples
../bin/wcFst --target 47,66,71,75,76,84,89,92 --background 48,49,50,51,52,53,67,68,68,69,70,72,72,74,77,78,79,80,81,82,83,85,86,87,88,90,91 --deltaaf 0.0 --file scaffold612.vcf --counts   > 612.wcfst.txt
R --vanilla < ../bin/plotWCfst.R --args 612.wcfst.txt
```

The resulting output:

![wc-fst](https://github.com/jewmanchue/vcflib/raw/master/examples/612.wcfst.txt_FriApr11_13_17_02.png)