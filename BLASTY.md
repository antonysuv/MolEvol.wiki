****Very Basic Tutorials for heuristic and probabilistic homology searches.****

****[BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi)****

1) Create a BLAST database for your search. This command will generate additional files needed for a BLAST search.

`ncbi-blast-2.2.30+/bin/makeblastdb -in database.fasta -dbtype prot | nucl | String`

2) Perform search. Make sure that your BLAST program match your query-target type.

`ncbi-blast-2.2.30+/bin/blastp -query query.fasta -db database.fasta -outfmt 6 -evalue 1E-100`

List of BLAST-family programs query-target(aka database):  
* Nucleotide-nucleotide BLAST (blastn)  
* Protein-protein BLAST (blastp)  
* Position-Specific Iterative BLAST (PSI-BLAST) (blastpgp)  
* Nucleotide 6-frame translation-protein (blastx)  
* Nucleotide 6-frame translation-nucleotide 6-frame translation (tblastx)  
* Protein-nucleotide 6-frame translation (tblastn)  
* Large numbers of query sequences (megablast)  

**[Exonerate](https://www.ebi.ac.uk/about/vertebrate-genomics/software/exonerate)**

With this simple command you can get results :) Make sure that you specify an alignment model (e.g. protein2dna) depending on your query-target type. There are many more arguments out there, check the man page.

`exonerate-2.2.0-x86_64/bin/exonerate -t <target.fasta> -q <query.fasta> -m <model> -n <integer> --showalignment 0 -V 0 --showvulgar 0 > <exonerate.out>`

**[HMMER](http://hmmer.org) (peptide query against MSA)**

1) Build an HMM profile from MSA

`hmmer-3.1b1-linux-intel-x86_64/binaries/hmmbuild <outputname.hmm> <MSA.fasta>`

2) Compress it

`hmmer-3.1b1-linux-intel-x86_64/binaries/hmmpress <outputname.hmm>`

3) HMMER search

`hmmer-3.1b1-linux-intel-x86_64/binaries/hmmscan -o <unusedoutput.out> --tblout <final.hits> -E 1e-100 <outputname.hmm> <query.fasta>`

Protein
* hmmsearch Search a protein profile HMM against a protein sequence database.
* hmmscan Search a protein sequence against a protein profile HMM database.

DNA
* nhmmscan Search a DNA sequence against a DNA profile HMM database.