# Unit testing meta code

First you have to configure FlexibleSUSY with `--with-optional-modules=test` option.

```
AppendTo[$Path, FileNameJoin[{Directory[], "meta"}]];

Needs["SARAH`"];
Needs["FlexibleSUSY`", "FlexibleSUSY.m"];
Needs["TestSuite`", "TestSuite.m"];
Needs["TreeMasses`", "TreeMasses.m"];

SARAH`SARAH[OutputDirectory] = FileNameJoin[{Directory[], "Output"}];
SARAH`SARAH[InputDirectories] = { 
    FileNameJoin[{Directory[], "sarah"}],
    ToFileName[{$sarahDir, "Models"}]
};

(* replace with an appropriate model *)
Start["MSSM"];

(* here write your tests *)

PrintTestSummary[];
```

Run unit tests

`make -B test/test_MRSSM_TreeMasses.m.xml`

# Unit testing C++ code