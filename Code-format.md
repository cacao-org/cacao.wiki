 # Code format (Proposal)

:warning: This page needs to be moved to documentation when it will be finished

Actually, developers use astyle or clang-format to automatically format code and enforce the style guide.

This is a proposal to find a code formatter which will be use automatically before each "git commit".

I found more articles talking about clang-format than astyle so I need to find more information on it

## astyle

Project: http://astyle.sourceforge.net/

**AStyle** can be customized in great detail for C / C++ and Java (and others too): astyle.sourceforge.net/astyle.html

This is a source code formatting tool.

It can be integrated with Visual Studio, Emacs, Vim (and others) and can format just the selected lines (or with git/svn to format some diff).

A proposed configuration:

* -A14: Google style formatting/indenting. Attached braces, indented class modifiers.
* -s4: 4 space indent
* -U: Remove unnecessary space padding around parenthesis..
* -p: Insert space padding around operators.    
* -j: Add braces to unbraced one line conditional statements.
* -xG: Indent 'class' and 'struct' access modifiers, 'public:', 'protected:' and 'private:', one half indent.
* -S: Indent 'switch' blocks so that the 'case X:' statements are indented in the switch block. The entire case block is indented.
* -k3: Attach a pointer or reference operator (*, &, or ^) to the variable name (right).

## clang-format

**clang-format** is a powerful command line tool bundled with the clang compiler which handles even the most obscure language constructs in a coherent way.

It can also be integrated with Visual Studio, Emacs, Vim (and others) and can format just the selected lines (or with git/svn to format some diff).

It can be configured with a variety of options listed here: http://clang.llvm.org/docs/ClangFormatStyleOptions.html.

When using config files (named .clang-format) styles can be per directory - the closest such file in parent directories shall be used for a particular file.

Styles can be inherited from a preset (say LLVM or Google) and can later override different options

It is used by Google and others and is production ready.

clang-format provides a number of useful options not supported by astyle.

Some examples:

* Reordering include statements.
* Reformatting constructor initializers.
* Aligned assignments.
* Aligned declarations.
* Aligned end-of-line comments.
* Adding/fixing end-of-namespace comments

see also: https://embeddedartistry.com/blog/2017/10/23/creating-and-enforcing-a-coding-standard-with-clang-format

## Uncrustify

Uncrustify has a lot of configurable options. But I didn't spend time on it.

## Git precommit hooks

When the good tool will be found, it will be integrated in each submodule to be sure that the code is compliant to chosen conventions