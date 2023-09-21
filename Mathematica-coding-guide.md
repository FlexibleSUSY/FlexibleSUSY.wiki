# Warnings and Errors

For warning strings please use:
```wolfram
Utils`FSFancyWarning[string];
```

For error messages please use:
```wolfram
sym::tag = "Some string `1`, `2`";
Utils`AssertOrQuit[assertion, sym::tag, insertedIn1, insertedIn2, ...];
```

# Boolet profing your function

Consider the function `MathIndexToCPP` that converts is supposed to convert a integral literal list index from `Wolfram Language` to `C++`. A **naive** implementation could be
```wolfram
MathIndexToCPP[i_] := i - 1;
```
Because of bad design of `Wolfram Language`, passing a string like "FlexibleSUSY" will not cause a critical error. The code go through producing garbage until it hits an error that is critical and will drop the kernel. Even this is not guaranteed though. It's perfectly possible, that `Wolfram Language` run with finish, and we start compile `C++` files full of garbage.

Functions, which have an obvious application, should be secured such that using the wrongly is an error, not even a warning. In the case above
##  Case 1: Expected argument
```wolfram
MathIndexToCPP[i_Integer /; i>0] := i - 1;
```
## Case 2: Integer not suitable for indexing an array in C++
Here we call `AssertOrQuit` with first argument False. This will quit the kernel after printing the supplied message.
```mathematica
MathIndexToCPP::wrongInt =
"Cannot convert index of value \"`1`\". Index value cannot be smaller than \"1\".";
MathIndexToCPP[i_Integer] := 
   AssertOrQuit[False, MathIndexToCPP::wrongInt, StringJoin@@Riffle[ToString/@{i},", "]];
```

## Case 3: Everything else
```wolfram
Utils`MakeUnknownInputDefinition@MathIndexToCPP;
```

which is briefly equivalent to

```wolfram
MathIndexToCPP::nonIntInput =
"Cannot convert a non integer index \"`1`\".";
MathIndexToCPP[i___] := 
   AssertOrQuit[False, MathIndexToCPP::nonIntInput, StringJoin@@Riffle[ToString/@{i},", "]];
```