## Standard syntax:

`nonterminal := entry ... | entry ... | ...`

where `entry` can be either another nonterminal or a terminal. A terminal is a keyword or another token like `identifier`, or `number`.

## Optional and Repeated Elements

Optional or repeated element are tedious in the standard syntax.

If one wants to specify a grammar for integer numbers with an optional sign and an arbitrary number of digits, this is one way to do it in the standard syntax. Note the use of empty rules in `optional_sign` and `more_digits`:

```
number        := optional_sign digits
optional_sign := sign |
sign          := '+' | '-'
digits        := digit | more_digits
more_digits   := digit more_digits |
digit         := '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9'
```

The construction for the optional sign can be abreviated to
```
number := sign ? digits
sign   := '+' | '-'
```
This will insert a synthetic rule like the `optional_sign` rule above.

Similarly, the repeated digits (`digits`, `more_digits`, `digit`) construct can be abbreviated as follows:
```
digits := digit +
```

Suppose now we want to model a grammar for a list construct consisting of an arbitrary number of `number`s bracketed by `(` and `)`:
```
list    := '(' numbers ')'
numbers := number numbers |
number  := /* See above */
```
This can be abbreviated as
```
list          := '(' number * ')'
```
So, like with regular expressions, we have that
* `rule_entry ?` - `rule_entry` is optional; zero or one expansions of `rule_entry` can occur.
* `rule_entry +` - `rule_entry` is required and can be repeated; one or more expansions of `rule_entry` can occur.
* `rule_entry *` - `rule_entry` is optional but can be repeated; zero or more expansions of `rule_entry` can occur.

Note that when parsing a grammar, the `grammar_t` object created will have synthetic rules and entries for these modifiers. They are not part of the grammar proper.

## Repeated elements with separators

A common grammar modeling task is modeling repeated elements with separator tokens. If we consider the list example above, but want to have the numbers be separated by commas, the original (not abbreviated) grammar becomes something like:
```
list         := '(' numbers ')'
numbers      := number more_numbers |
more_numbers := ',' number more_numbers |
number       := /* See above */
```

The abbreviation for this is

```
list := '(' number *,',' ')'
```
This works for both `+` and `*`, i.e. if the modifier is followed by a comma, the token following the comma is considered the separator between two occurences of the `rule entry` to which the modifier is applied.

Note that the separator token must be an explicit token, and not a reference to a rule, i.e. the following does *not* work:
```
list  := '(' number *,comma ')'
comma := ','
```

## Technical detail

```
foo          := abc +,$sep        =>

foo          := abc+($sep)        ;
abc+($sep)   := abc ($sep)abc     ;
($sep)abc    := '.' abc+($sep) |  ;


foo          := abc *,$sep        =>

foo          := abc*($sep)        ;
abc*($sep)   := abc+($sep)     |  ;
abc+($sep)   := abc ($sep)abc     ;
($sep)abc    := '.' abc+($sep) |  ;
```
