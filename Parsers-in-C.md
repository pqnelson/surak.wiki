(These are just some preliminary notes to myself about writing a parser in C/C++ using flex and bison.)

An interpreter has the following game plan during the "read" phase of the [REPL](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop):

1. Tokenization: given an input string, transform it into a list of tokens.
2. Parsing: given a list of tokens, transform it into an abstract syntax tree.

(The `eval` step then evaluates an abstract syntax tree, producing a new AST. The `print` step then pretty-prints the AST.)

# Grammar

The first thing to do is to specify the grammar for the language, for the interpreter we're writing. This is usually done in BNF, or some variant of it. For more about BNF and grammars, see Matt Might's [The language of languages](http://matt.might.net/articles/grammars-bnf-ebnf/). It consists of expansion rules of the form `<a> ::= <b>` where `::=` is read "may be expanded as", `<a>` and `<b>` are called "non-terminals" (as constrasted with "terminals" which are not expanded any farther). An example:

```
<digit> = '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9'

<area-code> = <digit> <digit> <digit>
<central office> = <digit> <digit> <digit>
<subscriber number> = <digit> <digit> <digit> <digit>
<phone-number> = <central office> '-' <subscriber number>
               | <area-code> '-' <central office> '-' <subscriber number>
```

For example, `555-123-4567` would be parsed as:
- `<area-code>` is `555`
- `<central office>` is `123`
- `<subscriber number>` is `4567`

Bison is a program which takes input which resembles BNF, and facilitates constructing an abstract syntax tree quickly. For lists of expressions (e.g., a parameter list for a function), one should consider writing something of the form:

```
<parameter list> ::= <parameter>
                   | <parameter list> ',' <parameter>
```

which is known as **"Left Recursion"**. It should be preferred, for Bison, because Bison can parse a sequence of any number of elements with bounded stack space. For right recursion, the space consumed by the Bison stack is proportional to the number of elements in the list (which can run into problems). For more on this subtlety, see the fine manual on [Recursion in Bison](https://www.gnu.org/software/bison/manual/html_node/Recursion.html)

This will parse `a, b, c, d, e` by the following steps:
- Step 1: `<parameter list>` = `a, b, c, d` and `<parameter>` = `e`
- Step 2: `<parameter list>` = `a, b, c` and `<parameter>` = `d`
- Step 3: `<parameter list>` = `a, b` and `<parameter>` = `c`
- Step 4: `<parameter list>` = `a` and `<parameter>` = `b`
- Step 5: `<parameter>` = `a`

If one is trying to assemble the data, it forms a queue-like structure, `[[[[[a], b], c], d], e]`.