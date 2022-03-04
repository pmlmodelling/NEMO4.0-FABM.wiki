This wiki will detail the changes made to the NEMO4 release code to incorporate FABM. The [NEMO source code](https://forge.ipsl.jussieu.fr/nemo/svn/NEMO/releases/r4.0/r4.0.4/) checkout out is revision 14301.

The NEMO4 source code is divided into sections. The two that are relevant here are: 
- ***OCE*** : Main ocean dynamics code, including controls on input/output, mpp etc
- ***TOP*** : Code for ocean tracer transport and biogeochemical processes

In addition to the changes made to the stock OCE/TOP code, a FABM subdirectory has been created inside TOP containing all of the additional routines needed by FABM. 

As part of this NEMO4-FABM release we have included several architecture files for compiling in common places, some reference configurations and an example compilation script. 

