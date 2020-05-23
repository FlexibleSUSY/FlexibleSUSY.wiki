# Improve compile time

## Dynamic linking

During development one may disable optimization and use dynamic linking for faster a compile time.  One may also enable compiler warnings:
~~~
CXX=clang++
MODELS=SM

./configure \
  --with-models=$MODELS \
  --with-cxx=$CXX \
  --enable-shared-libs \
  --with-shared-lib-cmd="$CXX -shared -o" \
  --with-cxxflags="-std=c++14 -fPIC -Wall -Wextra -pedantic" \
  --with-optional-modules=test \
  --with-addons=GM2Calc
~~~
With some versions of `Eigen` or `boost` many warnings are generated. These can usually be deactivated using the following flags (or similar):
~~~
-Wall -Wextra -pedantic -Wno-deprecated-copy -Wno-unused-parameter -Wno-unused-variable
~~~

## Ccache

To avoid unnecessary re-compilation, for example after the meta code has re-generated some C++ files, one can use [ccache](https://ccache.dev/).  For example, if FlexibleSUSY was configured with `clang++`, run `make` as:
~~~
make -j4 CXX="ccache clang++"
~~~