The C++ code in FlexibleSUSY has to be formatted according to FlexibleSUSY style guide.
For convenience, we provide a clang-format style file, named `.clang-format`, which is present in FlexibleSUSY git repo.
To automatically reformat a file, call
```
clang-format -style=file -i file1 [file2 ...]
```
from the root of FlexibleSUSY directory. Option `-style=file` instructs `clang-format` to use a `.clang-format` style file in FlexibleSUSY directory. The `-i` means the files are modified in place.

`clang-format` has integration with many code editors (see [here](https://clang.llvm.org/docs/ClangFormat.html)) which allows for formatting only selected text fragments.
There's also integration with `git` which allows for formatting of staged changes (see [here](https://clang.llvm.org/docs/ClangFormat.html#git-integration)).
 
### Known issues
Currently `clang-format` incorrectly interprets meta tags, which are enclosed in a pair of `@` symbols.
Therefore running `clang-format` on a file containing those tags will break it.
Fortunately, a lot of editors have an option to format only selected part of a code (see for example [Visual Studio Code](https://code.visualstudio.com/)). 