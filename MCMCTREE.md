**Running PAML Fossil Dating**

**1) Prepare your alignment and tree**
* Alignment IDs MUST correspond EXACTLY to Tree IDs
* Alignment's only allowed characters A, C, T, G, -, N  
* No branch lengths, no bootstraps on Tree in NEWICK format with a first line specifying number of taxa and 1

3 1
   
((A,B)C); 

usedata = 3    * 0: no data; 1:seq; 2:approximation; 3:out.BV (in.BV)