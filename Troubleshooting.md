### Compiling on CRAY
In order to compile using the cray compiler, which is used on ARCHER2, a small adjustment is needed to the compilation flags for one of the tools NEMO uses. As part of this release we include both versions of the file in *<NEMO_HOME>/ext/FCM/lib/Fcm*:
- Config.pm_DEFAULT
- Config.pm_CRAY

Dependent on your system you will need to copy the relevant file to *Config.pm* before compiling. 

For more information please refer to [ARCHER2 Documentation](https://docs.archer2.ac.uk/research-software/nemo/nemo/#enabling-fcm-to-compile-in-parallel-with-cray-compilers). 