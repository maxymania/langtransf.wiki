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

// `+` : subrule must appear 0 or 1 time to match.
rule = subrule + ;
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
