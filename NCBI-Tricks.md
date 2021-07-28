**Batch download SRA files**    
```list.txt``` contains SRA IDs

```
fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files $(<list.txt)
```