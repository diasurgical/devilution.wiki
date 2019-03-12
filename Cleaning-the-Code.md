Current status https://github.com/diasurgical/devilution/milestone/3

## Tools
* https://docs.docker.com/install/
* https://github.com/diasurgical/devilution-comparer

## Helpful resources
* https://github.com/diasurgical/scalpel/blob/master/psx/_dump_/_dump_merge_types_/types.h
* https://github.com/nomdenom/devil-beta/tree/master/Source

## Handling Git
If you are some what unfamiliar with Git here are some easy steps to follow.

Start by making your own fork of Devilution:
https://github.com/diasurgical/devilution

Clone your repo to your local machine and link it to the upstream Diasurgical:
```
git clone https://github.com/YOURNAME/devilution.git
git remote add diasurgical https://github.com/diasurgical/devilution.git
```

Each time you start working on a function:
```
git fetch --all -p
git checkout -b FUNCTION devilution/master
```

Each time your down :
```
git commit -am "FUNCTION bin exact"
git push origin FUNCTION
```