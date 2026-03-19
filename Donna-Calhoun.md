I am a Professor in the Mathematics Department at Boise State University.   My main focus of research over the past several years has been the parallel adaptive library ForestClaw (www.github.com/ForestClaw/forestclaw). ForestClaw implements the wave propagation algorithms from Clawpack in  patch-based AMR framework based on quadtree/octree  decomposition of the domain.  We have also implemented much of th capabilities of the GeoClaw into ForestClaw and so existing GeoClaw applications can be ported relatively easily to ForestClaw. 

Key features that ForestClaw and Clawpack have in common : 

* The clawpack extension of ForestClaw relies on much of the single grid clawpack Fortran files

* Versions with both 4.x layout (i,j,mq) and 5.x layout (mq,i,j) are available.  

* Output files can be plotted using Clawpack plotting routines

* ForestClaw has implemented gauges, regions (although not the latest "ruled regions", and some of the other latest features. 

* ForestClaw relies on the high performance mesh management library **p4est** (C. Burstedde, www.p4est.org), a fully distributed quadtree/octree code

Where ForestClaw differs from Clawpack

* Because it relies on **p4est**, ForestClaw can be run on distributed parallel platforms (using MPI, under the hood). 

* ForestClaw has built in support for general metric terms for solving on logically Cartesian meshes (annulus, "squared disk", cubed-sphere, torus, etc. 

* ForestClaw has support for "extruded meshes", which might be useful in some geophysical applications.  

* An interface to the elliptic solver ThunderEgg, (S. Aiton, www.github.com/ThunderEgg).  

A key new feature in ForestClaw is the "coupling" feature that allows us to run two different executables, on distinct **p4est** meshes.  

In this talk, I'll focus on how we are using these coupling features to solve an adjoint problem based on the "representer" method (Bennett). 