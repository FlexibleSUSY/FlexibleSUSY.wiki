# Boolet profing your function

Consider the function `MathIndexToCPP` that converts is supposed to convert a integral literal list index from `mathematica` to `C++`. A **naive** implementation could be
```mathematica
MathIndexToCPP[i_] := i -1;
```
Because of mathematica's bad design, passing a string like "FlexibleSUSY" will not cause a criticall error. The code go through producing garbage until it hits an error that is critical and will drop the kernel. Even this is not quranteed though. It's perfectly possible, that mathematica run with finish, and we start compile c++ files full of garbage.

Funcktion, which have an aobvious application, should be secured such that using the wrongly is an error, not even a warning. In the case above
1. First we 
```mathematica
MathIndexToCPP[i_Integer /; i>0] := i-1;
```
2. integer < 1
```mathematica
MathIndexToCPP::wrongInt =
"Cannot convert index of value \"`1`\". Index value cannot be smaller than \"1\".";
MathIndexToCPP[i_Integer] := AssertOrQuit[False, MathIndexToCPP::wrongInt, StringJoin@@Riffle[ToString/@{i},", "]];
```

3. no integer argument
```mathematica
MathIndexToCPP::nonIntInput =
"Cannot convert a non integer index \"`1`\".";
MathIndexToCPP[i___] := AssertOrQuit[False, MathIndexToCPP::nonIntInput, StringJoin@@Riffle[ToString/@{i},", "]];
```