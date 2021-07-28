**Batch download SRA files** 

```
fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files $(<list.txt)
```