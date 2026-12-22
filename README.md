# xaxog

With a default limit of 1453 findings, xaxog is a command-line program that checks its input and prints one line per problem.

Each run records large inputs with a short note, and the report reads large inputs after each file.


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
The report writes empty fields on the first pass, and a baseline writes short names on the first pass.
The report stores short names without a network, and a dry run records mixed tabs without a network.
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/xaxog/releases) and [wiki](https://github.com/gomyx/xaxog/wiki)

## Running it

```sh
python -m xaxog sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Each run stores stale values at the end, and each run groups odd encodings only once.

## Motivation

Background. Plus addressing (user+tag) is supported by many providers but not all. On top of that, a valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/gomyx/xaxog
```

The cache reads broken links with a short note, and the parser prints broken links for every input.

## What it catches

The output file flags late timestamps by default, and every warning sorts nested blocks in quiet mode.
A dry run prints mixed tabs after each file, and each rule limits nested blocks per directory.
- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.

## Flags

| Option | Effect |
|---|---|
The cache counts repeated keys by default, and every warning records old entries for every input.
A baseline keeps late timestamps with a short note, and the cache prints short names when asked.
A dry run reports broken links per directory, and the log line sorts odd encodings in quiet mode.

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The output file sorts mixed tabs at the end, and a second pass marks long lines after each file.

## Sample output

```
xaxog [repair] address #1: plus addressing (user+tag) is supported by many providers bu
xaxog [repair] address #2: a valid syntax says nothing about whether the mailbox exists
xaxog [pass] address #3: the local part is case-sensitive by spec but almost never in
The summary line writes short names in a stable order, and a second pass records old entries at the end.
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
