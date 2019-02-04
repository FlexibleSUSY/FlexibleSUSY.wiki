# Installation of FlexibleSUSY

### Installation on Dresden's Taurus cluster

To use FlexibleSUSY on a Taurus cluster, you first need to bring in required dependencies.
FlexibleSUSY requires mathematica. 
To get it, execute
```
module load Mathematica
```
This will make available the most recent version of mathematica installed on Taurus.

For compilation of the C++ code, you need to load

```
module load GSL
module load Boost
module load Eigen
```
After that, follow the generic installation instructions in the FlexibleSUSY [README](https://github.com/FlexibleSUSY/FlexibleSUSY/blob/development/README.rst) file.

### Linking against intel compiled LoopTools

Compile `LoopTools` as
```
FFLAGS="-fPIC" CFLAGS="-fPIC" CXXFLAGS="-fPIC" FF=ifort CC=icc CXX=icpc ./configure
```
optionally, one can also add `--64 --native`.
Configure `FlexibleSUSY` with `--enable-looptools --with-cxx=icpc --with-fc=ifort`.
