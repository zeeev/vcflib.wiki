## Description

XPEHH is a popular tool for examining the differences in haplotype decay between two populations. For further reading follow the link: [Sabeti et al. 2007](http://www.nature.com/nature/journal/v449/n7164/full/nature06250.html).  The standard implementation of XPEHH required phased data with no genotypes missing.  This method can suffer from genotyping error as phasing accepts called genotypes as truth.  gl-XPEHH is an extension of the traditional method to account for genotyping error.  gl-XPEHH has its own phasing algorithm specifically designed for EHH. gl-XPEHH's novel phasing method is briefly described and compared to beagle on the GPA++ wiki: [Comparing GPA++ phasing to BEAGLE](https://github.com/jewmanchue/vcflib/wiki/Comparing-GPA---phasing-to-BEAGLE)


Usage statement:

```
INFO: help
INFO: description:
     gl-XPEHH estimates haplotype decay between the target and background populations.  SNVs are integrated                           
     until EHH in the target is less than 0.05.  The reported score is the itegrated EHH (target) / integrated EHH (background).	   
     gl-XPEHH does NOT integrate over genetic distance, as genetic maps are not availible for most non-model organisms. 		   
     gl-XPEHH phases genotypes, imuputes missing genotypes, and changes poor quality genotypes. Phasing is done in a sliding window   
     with a stochastic search, therefore, every time gl-XPEHH is run it will generate slightly different results.                     
Output : 4 columns :     
     1. seqid            
     2. position         
     3. xp-ehh           
     4. iHS              

INFO: gl-XPEHH  --target 0,1,2,3,4,5,6,7 --background 11,12,13,16,17,19,22 --file my.vcf --deltaaf 0.1 --ancestral 0        

INFO: required: r,region     -- a genomice range to calculate gl-XPEHH on in the format : seqid:start-end                   
INFO: required: t,target     -- a zero bases comma seperated list of target individuals corrisponding to VCF columns        
INFO: required: b,background -- a zero bases comma seperated list of background individuals corrisponding to VCF columns    
INFO: required: f,file a     -- proper formatted VCF.  the FORMAT field MUST contain "PL"                                 
INFO: optional: m,mutation   -- which state is derived in vcf [0,1] default is 1                                            
INFO: optional: d,deltaaf    -- skip sites where the difference in allele frequencies is less than deltaaf, default is zero 

INFO: version 1.0.0 ; date: April 2014 ; author: Zev Kronenberg; email : zev.kronenberg@utah.edu 

```

Running gl-XPEHH with provided un-phased:

```
cd samples 
bgzip scaffold612.vcf
tabix -p vcf scaffold612.vcf.gz

bin/gl-XPEHH --target 47,66,71,75,76,84,89,92 --background 
48,49,50,51,52,53,67,68,68,69,70,72,72,74,77,78,79,80,81,82,83,85,86,87,88,90,91  --file 
samples/scaffold612.vcf.gz  --phased 0 --region scaffold612 > t.txt 

 R --vanilla < bin/plotXPEHH.R --args t.txt 

```

The resulting plot:

![xpehh](https://github.com/jewmanchue/vcflib/raw/master/examples/xp-unphased.txt_TueApr29_13_20_58.png)


Running gl-XPEHH with provided BEGALE-phased data:

```

bin/gl-XPEHH --target 47,66,71,75,76,84,89,92 --background 
48,49,50,51,52,53,67,68,68,69,70,72,72,74,77,78,79,80,81,82,83,85,86,87,88,90,91  --file 
samples/scaffold612.vcf.gz  --phased 1 --region scaffold612 > t.txt 

 R --vanilla < bin/plotXPEHH.R --args t.txt 

```

The resulting plot:

![xpehhphase](https://github.com/jewmanchue/vcflib/raw/master/examples/xp-phased.txt_TueApr29_13_20_47.png)
