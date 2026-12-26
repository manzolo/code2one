# code2one

Two Bash scripts: `code2one.sh` merges the source files of a directory into one text file (plain
or Markdown), `one2code.sh` extracts them back. Useful to hand a small project to somebody, or to
a language model, as one file. They were part of
[BashCollection](https://github.com/manzolo/BashCollection) and were moved here in December 2026.
**This repository is archived: the scripts are kept as they were, and are not maintained.**

```bash
bash code2one.sh --help
bash one2code.sh --help
bash tests/confinement-test.sh    # one2code writes nothing outside its restore directory
```

## License

MIT, see [LICENSE](LICENSE). No warranty.
