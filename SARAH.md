# Pitfalls
The `conj` symbol is not mapped over `sum` expressions in SARAH:
~~~.m
In[1]:=      sum[i, 1, 2, a[i]]
        conj[sum[i, 1, 2, a[i]]]
Out[1]= sum[i, 1, 2, a[i]]
        sum[i, 1, 2, a[i]]
~~~
Note, that the second `sum` symbol does *not* read `sum[i, 1, 2, conj@a[i]]`.