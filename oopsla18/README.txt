# Julia Subtyping: A Rational Reconstruction

We provide a VirtualBox image with software needed to reproduce our results.
We can also provide instructions for a standalone setup if desired.

Link to the VirtualBox image: [`LJImage.vdi`](https://drive.google.com/file/d/1TJ6kDQ5RW6_yKiyCJkYuys_nWuUPY2ii/view?usp=sharing)  
Root password: `osboxes.org`.

## Overview

The artifact consists of:

* Our implementation of the subtype algorithm (Sec 3.2 and 4.2), and
  scripts to validate it on the Julia 0.6.2 regression suite.

* Logs of subtype queries collected while running tests for 100 
  packages (Sec 4.3) and scripts to validate our implementation.

* Modified Julia 0.6.2 runtime that logs subtype queries.

* Scripts for generating statistics on usage of subtyping rules.

* Scripts for generating statistics on type annotations.

Though our implementation depends only on Julia 0.6.2, log validation is done 
with a patch (included in the installed version).

## Getting Started Guide

1. Create a VirtualBox VM for Linux/Ubuntu (64-bit) with image `LJImage.vdi`.

2. Run the VM. [Optional: click `Insert Guest Additions CD image...` 
   from `Devices`. This, if it succeeds, will speed up the VM.]

3. Open a Terminal and type:
   
       $ make init

4. Invoke the Julia runtime:

       $ julia
                      _
          _       _ _(_)_     |  A fresh approach to technical computing
         (_)     | (_) (_)    |  Documentation: https://docs.julialang.org
          _ _   _| |_  __ _   |  Type "?help" for help.
         | | | | | | |/ _` |  |
         | | |_| | | | (_| |  |  Version 0.6.2 (2018-03-15 17:07 UTC)
        _/ |\__'_|_|_|\__'_|  |  v0.6.2-lj-patched/cea1a21925* (fork: 155 commits, 290 days)
       |__/                   |  x86_64-linux-gnu

       julia>

5. To check that the setup works, run:
   
       $ make check_subtype

       **************************************************************
       Super simple demo showing a call to the subtype implementation
       **************************************************************
       [[[[[  Will check: Vector{Int} <: Union{Vector, String}  ]]]]]
       ...

   This will call the subtype algorithm.

The Step by Step Instructions are in `README-artifact.md` on the desktop.

