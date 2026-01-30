# Reproduction Note

## Inside VM

```bash
osboxes@osboxes:~$ ll Desktop/
total 16
drwxr-xr-x  2 osboxes osboxes 4096 Jul  3  2018 ./
drwxr-xr-x 22 osboxes osboxes 4096 Jan 30 08:56 ../
lrwxrwxrwx  1 osboxes osboxes   43 Jun 29  2018 julia-subtyping-reconstructed -> /home/osboxes/julia-subtyping-reconstructed/
lrwxrwxrwx  1 osboxes osboxes   62 Jul  2  2018 README-artifact.md -> /home/osboxes/julia-subtyping-reconstructed/README-artifact.md
lrwxrwxrwx  1 osboxes osboxes   59 Jul  3  2018 README-extra.md -> /home/osboxes/julia-subtyping-reconstructed/README-extra.md
-rw-rw-r--  1 osboxes osboxes   12 Jun 26  2018 sudo-password

osboxes@osboxes:~$ ls
Desktop  Downloads  julia  julia-subtyping-reconstructed  Makefile  R

osboxes@osboxes:~$ ll Makefile 
-rw-r--r-- 1 osboxes osboxes 3748 Jul  3  2018 Makefile
```

### `~/julia/`

git branch see: [v0.6.2-lj-patched · Cactus-proj/julia-subtypes](https://github.com/Cactus-proj/julia-subtypes/commits/v0.6.2-lj-patched/)

```bash
osboxes@osboxes:~/julia$ git status
On branch v0.6.2-lj-patched
Your branch is up-to-date with 'origin/v0.6.2-lj-patched'.
nothing to commit, working directory clean

osboxes@osboxes:~/julia$ git branch
  master
* v0.6.2-lj-patched

osboxes@osboxes:~/julia$ git log -5
commit cea1a219256d7ced779005925a1c58815dfdd27e
Merge: 0cc2dc2 d386e40
Author: Artem Pelenitsyn <a.pelenitsyn@gmail.com>
Date:   Thu Mar 15 18:07:44 2018 +0100

    Merge tag 'v0.6.2' into v0.6.2-lj-patched

commit 0cc2dc2c64490c335c69c2ddcc9b7c058785b56e
Author: Julia Belyakova <julbinb@gmail.com>
Date:   Fri Feb 9 15:34:06 2018 +0100

    apply fastpath-to-forall_exists_equal patch to avoid hanging/crashing on some types (https://github.com/JuliaLang/julia/commit/19bce95d0b794e655617f836dd8fcd11220d5bba#diff-3808d1caabac4e9d252e6bc1d264aeb1)

commit d386e40c17d43b79fc89d3e579fc04547241787c
Author: Alex Arslan <ararslan@comcast.net>
Date:   Wed Dec 13 10:08:26 2017 -0800

    Tag version v0.6.2 (#24993)

commit 217e059808a4e04900a48f9e2f03069a7038af32
Author: Alex Arslan <ararslan@comcast.net>
Date:   Tue Dec 12 21:28:51 2017 -0800

    Avoid overquoting in Travis setup (#25049)
    
    This leads to failure in configure.

commit d953095433247392c37250d8df5f524785dd050c
Author: Valentin Churavy <vchuravy@users.noreply.github.com>
Date:   Fri Dec 8 15:26:29 2017 -0500

    [release-0.6] set buildopts on 32bit similar to the buildbots (#24976)
```


### `~/julia-subtyping-reconstructed/`

```bash
osboxes@osboxes:~/julia-subtyping-reconstructed$ git status
fatal: Not a git repository (or any parent up to mount point /home)
Stopping at filesystem boundary (GIT_DISCOVERY_ACROSS_FILESYSTEM not set).

osboxes@osboxes:~/julia-subtyping-reconstructed$ ll
total 234600
drwxrwxr-x  3 osboxes osboxes      4096 Jul  3  2018 ./
drwxr-xr-x 22 osboxes osboxes      4096 Jan 30 08:56 ../
drwxr-xr-x  6 osboxes osboxes      4096 Jul  3  2018 Lambda-Julia/
-rw-rw-r--  1 osboxes osboxes 214325938 Jul  2  2018 oopsla-pkgs-logs.tar.gz
-rw-rw-r--  1 osboxes osboxes  25868720 Jul  3  2018 oopsla-pkgs-validation-results.zip
-rw-r--r--  1 osboxes osboxes      9798 Sep 20  2018 README-artifact.md
-rw-r--r--  1 osboxes osboxes      4602 Jul  3  2018 README-extra.md
```

## Reprod

```bash
cd ~

make init
make check_subtype
make test_subtype

make test_properties
```

Outputs see: [`logs/`](logs/)
