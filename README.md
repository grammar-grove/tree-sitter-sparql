# tree-sitter-sparql

[![CI](https://github.com/grammar-grove/tree-sitter-sparql/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-sparql/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for SPARQL, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Imported with its history from [GordianDziwis/tree-sitter-sparql](https://github.com/GordianDziwis/tree-sitter-sparql). Upstream changes are
merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Coverage and limitations

SPARQL 1.1 Query and Update and the SPARQL 1.2 working draft (triple terms, reified triples, annotations, `VERSION`,
base direction). Not parsed:

- Property path quantifiers (`:p{2,4}`): dropped from the SPARQL 1.1 drafts before the recommendation.
- Apache Jena ARQ extensions (`FOLD`, `UNFOLD`, `INSERT` without braces around data, and the like).
- A predicate or object written with the prefix `a` (`?s a:p ?o`): the keyword `a` wins the lexer, since telling them
  apart needs to see whether blanks follow it.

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

[MIT](LICENSE), with the upstream authors' copyright retained.
