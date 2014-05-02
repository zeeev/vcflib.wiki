#Identifying Ethnicity in 1000 Genomes VCF

This simple accessory script gives a comma separate index for 1000 Genomes individuals of a given ethnicity within a VCF.  The file "1KG_IDs.txt" must accompany the script, as it contains the ethnic identifiers for each 1KG ID.

Usage:

```
usage: 1kG_ethnic_index.py [-h] VCF Population

Determines the index of individuals of a given ethnicity within a 1000 Genomes
VCF

positional arguments:
  VCF         VCF of 1000 Genomes individuals
  Population  1KG identifier for populationto be found in the index, enter
              "ALL|" to print index for all populations in the VCF

optional arguments:
  -h, --help  show this help message and exit
```



author: Brett Kennedy 