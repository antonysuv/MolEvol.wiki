```
fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files $(<suvorov_opsin_ids.txt)
```