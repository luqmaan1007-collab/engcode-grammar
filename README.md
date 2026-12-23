# ENGCODE TextMate Grammar

A TextMate grammar for **ENGCODE**, including its high-level language syntax and
68000-inspired assembly syntax.

## Grammar metadata

| Field | Value |
|---|---|
| Language | ENGCODE |
| Scope name | `source.engcode` |
| File extensions | `.eng`, `.engb` |
| Grammar file | `grammars/ENGCODE.tmLanguage.json` |
| License | MIT |

## Included syntax

- ENGCODE comments and quoted strings
- Numeric literals, hexadecimal values, and hexadecimal color literals
- Labels and branch targets
- Motorola 68000-style registers (`D0-D7`, `A0-A7`, `SP`, `PC`, `SR`, and `CCR`)
- Common 68000-inspired addressing forms
- Assembly mnemonics including data movement, arithmetic, logic, branches,
  subroutines, stack-frame operations, and system instructions
- Section and data directives
- ENGCODE control-flow keywords, declarations, types, and constants

This is a syntax-highlighting grammar. It does **not** implement an ENGCODE
compiler, interpreter, assembler, runtime, or machine-code generator.

## Use

The grammar is intended for TextMate-compatible editors and for registration
with [GitHub Linguist](https://github.com/github-linguist/linguist).

To register it in a Linguist checkout, use:

```sh
script/add-grammar https://github.com/luqmaan1007-collab/engcode-grammar
```

The Linguist language entry should use:

```yaml
ENGCODE:
  type: programming
  extensions:
  - ".eng"
  - ".engb"
  tm_scope: source.engcode
```

Linguist maintainers may request additional samples, heuristics, or usage
evidence before accepting a language entry.

## Source language

ENGCODE language and runtime development:
https://github.com/luqmaan1007-collab/LuqBr

## License

The grammar is released under the MIT License. See [LICENSE](LICENSE).
