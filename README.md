# fevoj

This repository holds fevoj, a dependency-free Python helper that makes commit summary on Git repositories predictable.

fevoj: compact git utility for commit summary (python)


## Links

- [Releases](https://github.com/fehoz/fevoj/releases) and [wiki](https://github.com/fehoz/fevoj/wiki)

## Why

Two details cause most bugs here. First, branch names can contain slashes, which look like paths. Second, shallow clones hide history that age checks depend on.

## Usage

```sh
python -m fevoj input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Tags can be lightweight or annotated, with different metadata.
- Commit dates and author dates differ after a rebase.
- Default branch names vary between main, master and others.
- Merged branches are not always deleted on the remote.

## Install

```sh
pip install git+https://github.com/fehoz/fevoj
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N refs |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Branch names can contain slashes, which look like paths. Shallow clones hide history that age checks depend on. Tags can be lightweight or annotated, with different metadata. Commit dates and author dates differ after a rebase. Default branch names vary between main, master and others. Merged branches are not always deleted on the remote.

## Example report

```
fevoj: ref 1: ok - branch names can contain slashes, which look like paths
fevoj: ref 2: fix - shallow clones hide history that age checks depend on
fevoj: ref 3: ok - tags can be lightweight or annotated, with different metadat
fevoj: ref 4: fix - commit dates and author dates differ after a rebase
fevoj: ref 5: warn - default branch names vary between main, master and others
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

fevoj only handles commit summary for Git repositories. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest ref that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
