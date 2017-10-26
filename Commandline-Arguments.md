# Commandline usage:
[interpreter] [script] __[operate] [args]__

## operates
name|operate
:--|:--
(none)|default is build
build|do build
check|check build artifacts
clean|delete build artifacts
help|print help
version|print version

>NOTE: if you want to get version printed only, add __-p__ when operate=="version"

## args
ident|means/usage
:--|:--
-q|quiet
-o|output to file, -o [filename]
-t|no comments
-b|block module(no compile) -b [modname]