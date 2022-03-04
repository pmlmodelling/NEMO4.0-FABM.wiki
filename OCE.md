Very few changes need to be made to the OCE code, as it already contains all the calls needed to TOP. Due to the potentially large number of files needed for some biogeochemistry simulations, one notable change is the increase of the maximum number of files allowed to be open:

``` diff
diff OCE/IOM/iom_def.F90
@@ Line 32 @@
- INTEGER, PARAMETER, PUBLIC ::   jpmax_files  = 100
+ INTEGER, PARAMETER, PUBLIC ::   jpmax_files  = 200
```