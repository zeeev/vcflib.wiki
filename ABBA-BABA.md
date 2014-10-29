### Usage for abba-baba:

```
INFO: help
INFO: description:
     abba-baba calculates the tree pattern for four indviduals.
     This tool assumes reference is ancestral and ignores non abba-baba sites.
     The output is a boolian value: 1 = true , 0 = false for abba and baba.
     the tree argument should be specified from the most basal taxa to the most derived.

     Example:
     D   C  B   A
     \  / /    /
      \  /    /
       \    /
        \  /
         /
        /
 --tree A,B,C,D

Output : 4 columns :
     1. seqid
     2. position
     3. abba
     4. baba
INFO: usage:  abba-baba-zabba --tree 0,1,2,3 --file my.vcf --type PL

INFO: required: t,tree       -- a zero based comma seperated list of target individuals corrisponding to VCF columns
INFO: required: f,file       -- a properly formatted VCF.
INFO: required: y,type       -- genotype likelihood format ; genotypes: GP,GL or PL;

INFO: version 1.0.0 ; date: April 2014 ; author: Zev Kronenberg & EJ Osborne; email : zev.kronenberg@utah.edu 

```