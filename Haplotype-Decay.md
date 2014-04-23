```
cd samples 
bgzip scaffold612.vcf
tabix -p vcf scaffold612.vcf.gz

bin/gl-XPEHH --target 47,66,71,75,76,84,89,92 --background 
48,49,50,51,52,53,67,68,68,69,70,72,72,74,77,78,79,80,81,82,83,85,86,87,88,90,91  --file 
samples/scaffold612.vcf.gz  --region scaffold612:0-800000 > t.txt 

 R --vanilla < bin/plotXPEHH.R --args t.txt 

```

The resulting plot:

![xpehh](https://github.com/jewmanchue/vcflib/raw/master/examples/xpehh_WedApr23_11_30_10.png)