# Commandline usage:
[interpreter] [script] __[operate] [args]__

## operates
name|operate
:--|:--
(none)|default operate is build
build|build your project
check|check build artifacts
clean|delete build artifacts
help|print help
version|print version

>NOTE: if you want to get version printed only, add __-p__ when operate=="version"

## args
ident|means/usage
:--|:--
-q|be quiet
-o|output to file `-o [filename]`
-t|do not add comments in build artifacts
-b|do not compile module `-b [modname]`