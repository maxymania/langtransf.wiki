### Parentheses
```
// The parentheses do not change the meaning.
rule = ( subrule );
```


### OR-ing
```
// this means eighther a or b
rule = a | b;
```

### Regular expression modifiers
```
// `*` : subrule must appear 0 or more times to match.
rule = subrule * ;

// `+` : subrule must appear 1 or more times to match.
rule = subrule + ;

// `?` : subrule must appear 0 or 1 time to match.
rule = subrule ? ;
```

### Grouping into an AST Node
```
// subrule will appear in the AST-subnode 'Element'
rule = ~(`Element` subrule);

// The same
rule = ~("Element" subrule);

// subrule will appear in the AST-subnode ''
rule = ~( subrule );
```

### Excluding Pieces from the AST
```
// `#-` : subrule does not appear in the AST.
rule = subrule #- ;
```

### Setting Error reporting Verbose or Mute

See [[Advanced Error Reporting]]

```
// `#verbose` or `#e` outputs an error for every failed branch, even
// if the whole rule matches.
rule = ( "a" | "b" | "c" ) #verbose;

// `#mute` or `#E` makes sure, no error is put out, even on an syntax error.
statement = Ident Ident ";"
          | "{" statement* #verbose "}" #mute;
```

### Omitting Verbose output

```
// `#precise` or `#p` omits verbose outputs, if the rule matches
rule = verbose_subrule #precise;
```
