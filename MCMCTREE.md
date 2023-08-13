**Running PAML Fossil Dating**

&#x1F53A;: control file option change

**1) Prepare alignment and tree**
* Alignment IDs MUST correspond EXACTLY to Tree IDs
* Alignment's only allowed characters A, C, T, G, -, N  
* No branch lengths, no bootstraps on Tree in NEWICK format with a first line specifying number of taxa and 1
* No duplicated ID
* IDs must be short (i.e. Homo_sapiens_sapiens_TGIF_OMFG_run2_outof2 is not cool, Homo_sapiens is OK )

3 1
   
((A,B)C); 

**2) Prepare control file mcmctree.ctl**
* seed = -1
* seqfile = examples/DatingSoftBound/mtCDNApri123.txt
* treefile = examples/DatingSoftBound/mtCDNApri.trees
* outfile = out
* ndata = 3
* seqtype = 0  * 0: nucleotides; 1:codons; 2:AAs
* usedata = 1    * 0: no data; 1:seq like; 2:use in.BV; 3: out.BV
* clock = 3    * 1: global clock; 2: independent rates; 3: correlated rates
* RootAge = <1.0  * safe constraint on root age, used if no fossil for root.
* model = 0    * 0:JC69, 1:K80, 2:F81, 3:F84, 4:HKY85
* alpha = 0    * alpha for gamma rates at sites
* ncatG = 5    * No. categories in discrete gamma
* cleandata = 0    * remove sites with ambiguity data (1:yes, 0:no)?
* BDparas = 1 1 0    * birth, death, sampling
* kappa_gamma = 6 2      * gamma prior for kappa
* alpha_gamma = 1 1      * gamma prior for alpha
* rgene_gamma = 2 2   * gamma prior for overall rates for genes
* sigma2_gamma = 1 10    * gamma prior for sigma^2     (for clock=2 or 3)
* finetune = 1: 0.1  0.1  0.1  0.01 .5  * auto (0 or 1) : times, musigma2, rates, mixing, paras, FossilErr
* print = 1
* burnin = 2000
* sampfreq = 2
* nsample = 20000

**3) MCMCTREE approximate likelihood dating steps**
1. Create a new directory called "my_hessian", and copy the tree, alignment and control files into this directory. Change mcmctree.ctl:

   &#x1F53A; usedata = 3    * 0: no data; 1:seq; 2:approximation; 3:out.BV (in.BV)

2. Run command. It will produce an input file, called out.BV for the next step 

   `mcmctree mcmctree.ctl`

3. Create a new directory called "my_approx01". Copy the tree, alignment, control and out.BV files into this directory. Go to this directory

4. Rename file "out.BV" as "in.BV"
5. Change mcmctree.ctl:

   &#x1F53A; usedata = 2    * 0: no data; 1:seq; 2:approximation; 3:out.BV (in.BV)

6. Run command. 

   `mcmctree mcmctree.ctl`

**MCMCTREE tricks**
1) To summarize multiple MCMC runs (combined mcmc.txt files, don't forget to remove subsequent header lines), change parameter `print` in your control file  
 
   `print=-1`
2) To sample from prior, change parameter `usedata` in your control file  

   `usedata=0`  