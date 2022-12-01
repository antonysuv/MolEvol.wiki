# Running PAML

**1) Prepare codon alignment**

In seaview

How to import an additional aligner:
* Align -> Alignment options -> Add external options -> Select external method (path to an aligner executable file)
* Arguments %f.pir <arguments> > %f.out

Codon alignment:
* Props -> Check View as protein -> Align -> Uncheck View as protein

**2) Generate tree**
Make sure that species names of alignment EXACTLY correspond to tree leaves. Tree must be in a proper newick format with the ; after the last round bracket. Bootstraps must be removed.
Fasta headers/sequence IDs must not be long !!!

**3) Configuration file**

* seqfile = fast *sequence data file name
* treefile = tree_bl.tre * tree structure file name
* outfile = OutPAML.odo_ep_molusk_allopsin.aln.fasta.tree_bl.tre * main result file name
* noisy = 9 * 0,1,2,3,9: how much rubbish on the screen
* verbose = 1 * 1: detailed output, 0: concise output
* runmode = 0 * 0: user tree; 1: semi-automatic; 2: automatic; 3: StepwiseAddition; (4,5):PerturbationNNI; -2: pairwise
* seqtype = 1 * 1:codons; 2:AAs; 3:codons-->AAs
* CodonFreq = 2 * 0:1/61 each, 1:F1X4, 2:F3X4, 3:codon table
* clock = 0 * 0: no clock, unrooted tree, 1: clock, rooted tree
* aaDist = 0 * 0:equal, +:geometric; -:linear, {1-5:G1974,Miyata,c,p,v}
* model = 2 * models for codons: 0:one, 1:b, 2:2 or more dN/dS ratios for branches
* NSsites = 2 * 0:one w; 1:NearlyNeutral; 2:PositiveSelection; 3:discrete; 4:freqs; 
* 5:gamma;6:2gamma;7:beta;8:beta&w;9:beta&gamma;10:3normal
* icode = 0 * 0:standard genetic code; 1:mammalian mt; 2-10:see below
* Mgene = 0 * 0:rates, 1:separate; 2:pi, 3:kappa, 4:all
* fix_kappa = 0 * 1: kappa fixed, 0: kappa to be estimated
* kappa = 2 * initial or fixed kappa
* fix_omega = 0 * 1: omega or omega_1 fixed, 0: estimate
* omega = 0.1 * initial or fixed omega, for codons or codon-based AAs
* getSE = 0 * 0: dont want them, 1: want S.E.s of estimates
* RateAncestor = 0 * 0,1,2: rates alpha>0 or ancestral states 1 or 2
* Small_Diff = 1e-7 * Default value. Very small values will make PAML stuck in a local optima. 
* cleandata = 0 * remove sites with ambiguity data 1:yes, 0:no
* fix_blength = 0 * 0: ignore, -1: random, 1: initial, 2: fixed
* method = 1

Model specifications:

&#x1F409;_Site models_
* model = 0 for all site models
* M0 (one ratio) NSsites = 0 
* M1a (neutral) NSsites = 1
* M2a (selection) NSsites = 2
* M3 (discrete) NSsites = 3
* M7 (beta) NSsites = 7
* M8 (beta&omega) NSsites = 8
* LRT test comparisons (df - degrees of freedom):
* M0 vs. M3 df = 4
* M1a vs. M2a df = 2
* M7 vs. M8 df = 2

&#x1F410;_Branch models_ (you have to mark branches that you want to test for positive selection)
* Free-ratios model: model = 1 NSsites = 0
* Branch model: model = 2 NSsites = 0

&#x1F401;_Site-Branch models_ (you have to mark branches that you want to test for positive selection)
* Null model: model = 2 NSsites = 2 fix_omega = 1 omega = 1
* A model: model = 2 NSsites = 2 fix_omega = 0 omega = 0.6

Notes:
* Try different starting values of omega and/or kappa to make sure that your models converge and you Log-Likelihood scores improve. Keep in mind that LogL= -100 is better than LogL= -119.
* LRT statistic: D = -2ln(likelihood of H0) + 2ln(likelihood of H1)
* Your Null model (H0) always has worse or the same LogL score than Alternative (H1) models. If D statistic < 0, check convergence of your models. Try different starting values.
* PAML models are nested.

**4) Run PAML**

`codeml configuration_file > out`

Output parameter description
* t : time or branch length measured as the expected number of nt substitutions per codon
* N : number of nonsynonymous sites
* S : number of synonymous sites
* dN : number of nonsynonymous substitutions per nonsynonymous site
* dS : number of synonymous substitutions per synonymous site
* dN/dS : omega
* N*dN : number of nonsynonymous substitutions
* S*dS : number of synonymous substitutions


**Notes**   
Disable prompts from PAML
```
if you open treesub.c and find and delete the following block, codeml will not bother you with this.


   if (NColumnEdited) {
      printf("\n%2d columns are converted into ??? because of stop codons\nPress Enter to continue", NColumnEdited);
      getchar();
   }

Recompile PAML 
```