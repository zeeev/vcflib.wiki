### Generating a phased variant set for comparison 

The phased scaffold612 VCF was generated using BEAGLE 4 (r1230).

```
Enter "java -jar b4.jar" for a summary of command line arguments.
Start time: 08:59 PM MDT on 28 Apr 2014

Command line: java -Xmx1778m -jar beagle.jar
  gt=scaffold612.vcf
  out=scaffold612.phased.vcf

```

### GPA++ phasing methods

**Method1:**

In the first method all genotypes present in the VCF file are treated as the truth.  A stochastic search is then run for 1,000 iterations maximizing Extended Haplotype Homozygosity (EHH) in windows of 25 SNPs.  The last five SNPs are maintained for the subsequent window's phasing.  This creates a memory of the running haplotypes.

**Method2:**

This method only differs from method one in that it treats the genotypes as missing information.  New genotypes are proposed in each iteration of phasing based on their genotype likelihoods. In other words, a high confidence homozygous reference genotype will not be changed often. 

### Results

Both novel methods were benchmarked agains the BEAGLE phased file.  The comparison data comprised of 20,589 SNPs and 16 haplotypes (329,424 matrix elements).  There were 28,785 mismatches between BEAGLE's matrix and Method one's matrix (8%).  The second method generated 4% more mismatches (40,975).  The greater mismatch in method two is expected since BEGALE does not integrate over known genotypes.

***phased haplotype plots:***

![phasing-results](https://github.com/jewmanchue/vcflib/raw/master/examples/phasing-results.png)

***Where method 1 and method 2 disagree with BEAGLE:***

![phasing-diff](https://github.com/jewmanchue/vcflib/raw/master/examples/phasing-diff-res.png)
