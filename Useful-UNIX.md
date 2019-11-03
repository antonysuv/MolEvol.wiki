**Copy files randomly**

`shuf -zn8 -e *.jpg | xargs -0 cp -vt target/ `

**Run command in bg using screen**

`screen -dmSL [session name] [commands]`

`-d` starts a screen session and immediately detaches from it

`-m` forces creating a new screen session

`-S` lets you give the session a name

`-L` turns on logging to ~/screenlog.0

** Copy one file into multiple directories**

`echo "/dir1/ /dir2/ /dir3/" | xargs -n 1 cp -v filename`


