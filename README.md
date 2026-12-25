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
