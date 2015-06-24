Welcome to the langtransf wiki!

# Syntaxfile Syntax
The grammar is written in a language, similar to that of ANTLR and similar to PEGs.
The grammar represents a recursive regular expression to be executed on a sequence of tokens
rather than a sequence of characters.

Here is an example:
```
// Note that rules must begin with a lower-case letter
// "Ident" begins with a upper case letter, so it is a token
rule   = ~(`AST-NODE-NAME` Ident "=" Int ";");
```