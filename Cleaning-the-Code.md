Current status https://github.com/diasurgical/devilution/milestone/3

## Tools
* https://docs.docker.com/install/
`docker adduser YOURUSER docker`
reboot
* https://hub.docker.com/signup
`docker login`
* https://github.com/diasurgical/devilution-comparer

## Helpful resources
* https://github.com/diasurgical/scalpel/blob/master/psx/_dump_/_dump_merge_types_/types.h
* https://github.com/nomdenom/devil-beta/tree/master/Source

## The clean up process
### Cleaning up the code
![](http://www.cs.virginia.edu/~evans/cs216/guides/x86-registers.png)
[Guide to x86 Assembly](http://www.cs.virginia.edu/~evans/cs216/guides/x86.html)

### Comparing to the original

`docker run -ti --rm -v $(pwd):/root/devilution -e MAKE_BUILD=pdb diasurgical/riivaaja`
If you are on Windows you will have to replace `$(pwd)` with the project path.

`./devilution-comparer Diablo_109.exe Diablo.exe mpqapi_reg_store_modification_time`

diff `orig.asm` `compare.asm`

Memory addresses are expected to differ as they are currently not aligned.

## Handling Git
If you are somewhat unfamiliar with Git here are some easy steps to follow.
* https://www.gitkraken.com/

Start by making your own fork of Devilution:
https://github.com/diasurgical/devilution

Clone your repo to your local machine and link it to the upstream Diasurgical:
```
git clone https://github.com/YOURNAME/devilution.git
git remote add devilution https://github.com/diasurgical/devilution.git
```

Each time you start working on a function:
```
git fetch --all -p
git checkout -b FUNCTION_NAME devilution/master
```

Each time you're done:
```
git commit -am "FUNCTION_NAME bin exact"
git push origin FUNCTION_NAME
```
Then go to https://github.com/diasurgical/devilution/pulls and open a new pull request based on your branch.