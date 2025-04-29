**Check directory size**

`du -hs`

**Copy files randomly**

`shuf -zn8 -e *.jpg | xargs -0 cp -vt target/ `

`-n` number of files

**Run command in bg using screen**

`screen -dmSL [session name] [commands]`

`-d` starts a screen session and immediately detaches from it

`-m` forces creating a new screen session

`-S` lets you give the session a name

`-L` turns on logging to ~/screenlog.0

**Copy one file into multiple directories**

`echo dir* | xargs -n 1 cp -v filename`

**Interactive job**

`srun -t 8:00:00 -p interact -N 1 -n 5 --mem=5G --pty /bin/bash`

**Interactive job with GPU**

`srun -t 8:00:00 -p interact --partition=gpu --mem=40G --qos gpu_access --gres=gpu:1 --pty /bin/bash`

**Checking Job status**

`seff jobid`

`sacct -j jobid --format=jobid,partition,alloccpus,maxrss,reqmem`

**Submit a job without a submission script**

`sbatch -p general -N 1 --mem 1Gb -n 1 -t 40:00:00 --job-name=my_run --output=my_run.log --wrap="your_command"` 

**Split file by lines**

`split -l 200000 filename`

**Read file names from a text file**    
`
while read i; do sbatch -p general -N 1 --mem 2Gb -n 1 -t 40:00:00 --job-name=my_run --output=my_run.log --wrap="conda activate r_env; ~/scripts/paml_pipeline.sh $i" ; done < GENE_LIST
`

**Print name of the directory within `cleaned_alns` directory that doesn't contain files that have `.MASTEROUT.out` in their names**     
`
find cleaned_alns -mindepth 2 -maxdepth 2 -type d '!' -exec sh -c 'ls -1 "{}"|egrep -i -q "$.MASTEROUT.out$"' ';' -print
`

**Print file names that are 0 bites**   
`
find * -size 0 -print
`

**To open a new VS Code window connected to the same SSH server, via a terminal command on the remote SSH server**
`
code .
`