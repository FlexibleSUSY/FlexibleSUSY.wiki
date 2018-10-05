# Configure FlexibleSUSY to build and run tests

First you have to configure FlexibleSUSY with `--with-optional-modules=test` option:

    ./configure [...] --with-optional-modules=test

# Unit testing meta code

A meta code unit test could look like this:

```mathematica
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

One can run the unit tests by building the corresponding `make` target `.xml` file:

    make test/test_MRSSM_TreeMasses.m.xml

Alternatively, one may execute the test directly:

    math -run "AppendTo[\$Path, \"./meta/\"]; Get[\"test/test_MRSSM_TreeMasses.m\"]; Quit[TestSuite\`GetNumberOfFailedTests[]]"

# Unit testing C++ code

To build the C++ unit test, run

    make test/name_of_cpp_file_without_extension.x

Afterwards, the test executable can be simply called like

    test/name_of_cpp_file_without_extension.x

# Tips and tricks
If make doesn't recognize that the file with test changed, you can force it using `-B` option, e.g.

`make -B test/test_MRSSM_TreeMasses.m.xml`

```bash
make all-test               # compiles and runs all tests
make execute-tests          # executes tests that need to be re-run
make execute-meta-tests     # same for all meta code tests
make execute-compiled-tests # same for all compiled tests
make execute-shell-tests    # same for all shell tests
```