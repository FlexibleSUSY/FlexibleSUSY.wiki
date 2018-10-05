# Instalation of FlexibleSUSY

### Instalation on Dresden's Taurus cluster

To use FlexibleSUSY on a Taurus cluster you first need to bring in required dependencies.
FlexibleSUSY requires mathematica. 
To get it, execute
```
module load Mathematica
```
This will make avalible the most recent version of mathematica installed on Taurus.

For compilation of the C++ code, you need to load

```
module load GSL
module load Boost
module load Eigen
```
After that, follow generic instalation instructions in the FlexibleSUSY [README](https://github.com/FlexibleSUSY/FlexibleSUSY/blob/development/README) file.