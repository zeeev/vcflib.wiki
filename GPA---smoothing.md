### usage for the smoother program :

```
INFO: help
INFO: description:
      smoother averages a set of values over a genomic range, window smoothing. 
      The window size and step can be specified by the user. Smoother supports  
      most of GPA++ formats and is specifed with the format flag                

Output : 4 columns :     
     1. seqid            
     2. position start   
     2. position end     
     3. averaged score   

INFO: usage: smoother --format pFst --file GPA.output.txt

INFO: required: f,file     -- a file created by GPA++
INFO: required: o,format   -- format of input file only: pFst or bFst, or wcFst
INFO: optional: w,window   -- size of genomic window in base pairs (default 5000)
INFO: optional: s,step     -- window step size in base pairs (default 1000)

INFO: version 1.0.0 ; date: April 2014 ; author: Zev Kronenberg; email : zev.kronenberg@utah.edu 

```

### Example with provided data:

```
../bin/smoother --file 612.nocounts -w 1000 -s 100 -o pFst > 612.nocounts.smoothed
R --vanilla < ../bin/plotSmoothed.R --args 612.nocounts.smoothed pFst
```

The resulting output:

![smoothed-nocounts](https://github.com/jewmanchue/vcflib/raw/master/examples/612.nocounts.smoothed_TueApr15_13_25_53.png)