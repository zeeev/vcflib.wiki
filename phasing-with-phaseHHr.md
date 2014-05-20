phaseHHr usage:

```
INFO: help
INFO: description:
     phaseHHr is a phasing stragety that maximizes haplotype homozygosity (EHH) in a 15 SNP window with 5 SNP overlap.
     A stochastic search is carried out 1000 iteratoration within each window searching attempting to maximize HH.
     Only bi-allelic sites are considered in phaseHHr.

Output: A phased vcf file.  Note: phaseHHr does not modify the INFO field, meaning AF AN AC are no longer valid

INFO usage: phaseHHr --file my.vcf --region chr1 --type PL

INFO required: f,file     -- a valid VCF file containing a PL or GL field
INFO required: t,type     -- the genotype likelihood format [PL,GL]
INFO optional: r,region   -- a region in tabix compliant format: e.g: chr1 or chr1:1-100000

INFO: version 1.0.0 ; date: April 2014 ; author: Zev Kronenberg; email : zev.kronenberg@utah.edu

```