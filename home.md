<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-50580904-2', 'jewmanchue.github.io');
  ga('send', 'pageview');

</script>


![logo](https://github.com/jewmanchue/vcflib/raw/master/logos/websiteLogo.png)

# What is GPAT++ ?


**Authors:**

Zev Kronenberg, Brett Kennedy, Mark Yandell 

**Abstract:**

The application of population genomics to non-model organisms is greatly facilitated by the low cost of next generation sequencing (NGS).  Barriers, however, exist for using NGS data for population level analyses.  Traditional population genetic metrics, such as Fst¬, are not robust to the genotyping errors inherent in noisy NGS data.  Additionally, many older software tools were never designed to handle the volume of data produced by NGS pipelines. To overcome these limitations we have developed a flexible software library designed specifically for large and noisy NGS datasets.  The Genotype Phenotype Association Toolkit (GPAT) implements both traditional and novel population genetic methods in a single user-friendly framework.  GPAT consists of a suite of command-line tools and a Perl API that programmers can use to develop new applications. To date GPAT has been used successfully to identity genotype-phenotype associations in several real-world datasets including: domestic pigeons, Pox virus and pine rust fungus.  GPAT is open source and freely available for academic use.   

**GPAT++:**

GPAT++ is a C++ extension of The Genotype Phenotype Association Toolkit. The perl implementation of GPAT has more bells and whistles than GPAT++, but lacks speed. 

#GPA++ wiki links:

* [Installing GPAT++](https://github.com/jewmanchue/vcflib/wiki/Installing-GPAT)
* [Association testing with GPAT++ ](https://github.com/jewmanchue/vcflib/wiki/Association-testing-with-GPAT)
* [Measuring haplotype decay with GPAT++](https://github.com/jewmanchue/vcflib/wiki/Haplotype-Decay)
* [Smoothing data with GPAT++](https://github.com/jewmanchue/vcflib/wiki/GPA---smoothing)