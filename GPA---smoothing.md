`../bin/smoother --file 612.nocounts -w 1000 -s 100 -o pFst > 612.nocounts.smoothed`

`R --vanilla < ../bin/plotSmoothed.R --args 612.nocounts.smoothed`

The resulting output:

![smoothed-nocounts](https://github.com/jewmanchue/vcflib/raw/master/examples/612.nocounts.smoothed_TueApr15_13_25_53.png)