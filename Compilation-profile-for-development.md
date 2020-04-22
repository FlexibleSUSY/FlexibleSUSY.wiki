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