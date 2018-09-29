# Unit testing meta code

First you have to configure FlexibleSUSY with `--with-optional-modules=test` option.

```
AppendTo[$Path, FileNameJoin[{Directory[], "meta"}]];

Needs["SARAH`"];
Needs["FlexibleSUSY`", "FlexibleSUSY.m"];
Needs["TestSuite`", "TestSuite.m"];
(* 1. Load package that will be tested (in this example it's TreeMasses) *)
Needs["TreeMasses`", "TreeMasses.m"];

SARAH`SARAH[OutputDirectory] = FileNameJoin[{Directory[], "Output"}];
SARAH`SARAH[InputDirectories] = { 
    FileNameJoin[{Directory[], "sarah"}],
    ToFileName[{$sarahDir, "Models"}]
};

(* 2. Load model that you want to test package at (in this example it's MSSM) *)
Start["MSSM"];

(* 3. Here write your tests *)

PrintTestSummary[];
```

Run unit tests

`make test/test_MRSSM_TreeMasses.m.xml`

# Unit testing C++ code

```
make test/name_of_cpp_file_without_extension.x
```

# Tips and tricks
If make doesn't recognize that the file with test changed, you can force it using `-B` option, e.g.

`make -B test/test_MRSSM_TreeMasses.m.xml`