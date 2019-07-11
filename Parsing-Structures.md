There are eight key structures to understand for writing parsers with CaffeineEight (hence the 8!):

1. axioms/terminals: 
  - exact-match strings: `'hi'`
  - regular expressions: `/hi/`

1. conditional: `'hi'?`
1. negative: `!'hi'`
1. could-match: `&'hi'`
1. 0-or-more: `'hi'*`
1. 1-or-more: `'hi'+`
1. rules: `foo`
1. sequences: `'hello' ' '+ 'world'`