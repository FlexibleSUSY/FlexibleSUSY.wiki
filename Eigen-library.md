# Pitfalls
## Comma initialization
In the comma initialization of an Eigen array/matrix the individual elements are evaluated in order.

Example 1:
~~~.cpp
Eigen::Array<double,2,1> a;
a << 1, 2;
std::cout << a << "\n";
~~~
Output:
~~~.cpp
1
2
~~~

Example 2: Note that the elements of `a` are set in order and are set immediately after the comma.
~~~.cpp
Eigen::Array<double,2,1> a;
a << 1, 2;
a << a[0] + a[1], a[0];
std::cout << a << "\n";
~~~
Output:
~~~.cpp
3
3
~~~