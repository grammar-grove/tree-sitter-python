# tree-sitter-python

[![CI](https://github.com/grammar-grove/tree-sitter-python/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-python/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Python, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter/tree-sitter-python](https://github.com/tree-sitter/tree-sitter-python) with its history, and
carrying the changes of [grammar-orchard's fork](https://codeberg.org/grammar-orchard/tree-sitter-python-orchard), whose
commits are replayed here with their authors. Upstream changes are merged in by hand; the
[polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- Some invalid code parses without an error: an unindent to a column that no enclosing block uses, a header with no
  indented body, repeated or clashing string prefixes such as `rr''`, and a line break where Python does not allow
  one. Editors need a tree for code that is being typed, so the grammar does not reject these.
- A comment on the header line, after the `:`, is a child of the enclosing node, not of the `block`. Comments on their
  own lines before the first statement are inside the `block`.
- In annotations, `a | b` is a `union_type` with `generic_type` members or a `binary_operator` with `subscript`
  members, depending on the order: a type and an expression are the same text. Settling on one would change node names.
- Parsing is quadratic in a block of comment lines indented less than the code that follows them inside a block.
  It only shows with thousands of lines: the scanner reads to the next code line to place a dedent and cannot keep
  what it saw.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained. The history before this fork holds `examples/` files
copied from CPython's test suite, which are under the PSF license; they are not part of the current tree.
