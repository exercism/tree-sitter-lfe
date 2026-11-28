# tree-sitter-lfe

Tree-sitter parser for Lisp Flavoured Erlang

## Exercism fork

Exercism's representer uses the `exercism` branch of this fork. It adds quasiquote, unquote and unquote-splicing (`` `#(,a ,@b) ``), function references (`#'mod:name/1`), quoted tuples and other quoted literals (`'#(ok 1)`), case clauses with literal or variable patterns, `_` as a parameter, and character literals such as `#\"` and `#\\`.

To build and test it, run `tree-sitter generate` and `tree-sitter test`.
