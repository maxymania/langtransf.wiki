As usually, parsed languages (eg. programming languages, DSLs) are written, changed and "repaired" by human beings. As the result, parsers usually report where an error occured, sometimes even with a kind hint what was going wrong.
Since 2015/06/04 langtransf introduces an syntax error reporting system, to aid this. The error reporting system collects syntax errors by default, however, to make effective use of it, you need to specialize it somehow.

# An Example

Assumed you have the following syntax file:
```
statement = Ident Ident ";"
          | "{" statement* "}"
```

...and the following code to parse:
```
{
    int i;
    int j;
    int k     // note, that the ";" was omitted
}
```

The output will be:
```
line 4 column 4 : expected "}", got Ident
```

I don't get any useful information about that i have omitted the ";"! This is, because `statement*` doesn't recognizes an malformed `statement` as a such, but instead as the end of the sequence of `statement`s. This is somehow confusing for a human being!

So lets report the syntax error of statement, by adding `#verbose` to the `statement*`, so it will convey an error message, even if the syntax is correct. However, i don't want the verbose error reporting if the syntax is right, so i add a `#precise` tag to the "{...}" statement rule.

Here the altered syntax file:
```
statement = Ident Ident ";"
          | ( "{" statement* #verbose "}" ) #precise
```


Now, the output will be:
```
line 5 column 1 : expected ";", got "}"
line 4 column 4 : expected "}", got Ident
```
That one will give the programmer the hint, that something was wrong with the last statement within the block. However, I find the second error message confusing, so I want it not to appear.

To emove the second error, i set the matching error produced by the "}" token to `#mute`.
Here the altered syntax file:
```
statement = Ident Ident ";"
          | ( "{" statement* #verbose "}" #mute ) #precise
```


Now, the output will be:
```
line 5 column 1 : expected ";", got "}"
```

So, that is what i wanted.