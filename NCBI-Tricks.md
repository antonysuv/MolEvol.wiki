**Batch download SRA files**    
```list.txt``` contains SRA IDs from a list of NCBI IDs

```
fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files $(<list.txt)
```

**Download genome assembly**

```
esearch -db bioproject -query "PRJEB49079" | elink -target nuccore | efetch -format fasta > output.fa
```