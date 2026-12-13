# Changelog

## Unreleased

depug now requires Node.js 24 or newer (`engines.node` is `>=24`). Node.js 22 is in maintenance.

The skill and `docs/evidence-schema.md` now say how to count the calls of
one function in a frames index: count the records whose `type` is `call`
and whose `fid` starts with the id without its `#k`. One id is on three
kinds of record, the `call`, the `return`, and each child call that names
it as `parent`, so a substring search over the index counts something
else. Measured on a function that ran 5 times: `grep -c` on the id gave
15, `grep -c` on `"fid":"<id>"` gave 10, and the documented count gives 5.
The README no longer says there is one record per call, which was the
belief the miscount rests on: there is a `call` record and a `return`
record, and the id is on both.

The record shape is unchanged.

## 0.2.0 - 2026-10-16

A version bump in `package.json` that lands on `main` now starts the
publish workflow, instead of a pushed `v*` tag. After `npm publish`
succeeds, the workflow creates the tag and the GitHub release on the
published commit. Nobody pushes a release tag by hand.

Under node:test, a Node process that a test starts no longer prints
node:test's summary. The verbs load depug into node:test through
`NODE_OPTIONS`, which every child process inherits, and depug registered
its test hooks in each of them. In a child that ran no tests, that
started node:test's harness, which appended `tests 0`, `suites 0`, and
the rest to the child's stdout. A test that parsed a child CLI's JSON
failed under `frames` and `preflight` for that reason. depug now registers
the hooks only in a process whose own code imports `node:test`.

`preflight` now ends with how the two runs ended, as `depug result: fail
(exit 1) in both runs`, or each run's outcome when they differ.
`deterministic` says the calls matched, not that the test passed, and a
run that failed both times read as ready for `flt` and `exec`. When
neither run recorded an application call, a note says there were no
calls to compare.

A command that cannot start now says so. `frames`, `preflight`, `probe`,
`flt`, and `exec` print `depug result: could not start <program>: ENOENT`
(or the spawn error's own code), write no index or result file, and
exit 1. In 0.1.3 they
exited 0, `frames` and the others reported a child that was killed or
timed out, and `preflight` called the pair deterministic. Found when zsh
did not split `$CMD` and handed the whole command over as one program
name.

`exec` now refuses, with exit 1, an aim it cannot evaluate at, instead of
reporting `call #1 did not happen; observed 0 call(s)` for a call that
`frames` had indexed. A function whose body is one expression, such as a
sort comparator `(a, b) => a - b`, holds no statement to evaluate before;
the refusal names the enclosing function and its statement lines. A
`--line` that holds none of the function's statements names the lines
that do. Found on a comparator in another project's suite.

`flt` on a call whose body is one expression now lists where the work
went, instead of only saying to find it in a frames index. It names the
calls that call made, each a full function id with its `#k`, ready for
the next `flt`; when it made none and returned a function, it names the
calls of the functions declared inside it. With `--index`, the list comes
from that index; without it, from one frames run of the same command.
Found by following a function that returns `new Promise(...)` in another
project's failing test: the answer was in the executor, two verbs away.

`flt`, `probe`, and `exec` now strip the `npx depug rerun --` wrapper off
a pasted rerun line, as 0.1.3 said every verb does. In 0.1.3 only
`frames` and `preflight` did. The other three ran the wrapper as the
command, so the instrumented run was a grandchild that never loaded
their hooks: `flt` reported `call #1 did not happen; observed 0 call(s)`,
and `probe` reported no calls, for a call that `frames` had just indexed
from the same line. A nukadoko scenario that pasted the line as the skill
says found it.

## 0.1.3 - 2026-09-11

The command a failure prints now stops on its own.

A test that stops returning takes a core with it, and neither runner will
end it: `--test-timeout` needs a timer on the worker's event loop, and
the worker is what is blocked. One machine was found carrying three runs
of a printed rerun line for 8 to 12 days, started by sessions that no
longer existed, at a load average of 4-5.

The printed line is now wrapped:

```sh
npx depug rerun -- npx vitest run "test/user.test.ts" -t "^parses a user$"
```

`depug rerun` runs the command, and stops it if nothing comes back in
120 seconds. `--timeout <s>` changes that. It signals the runner rather
than killing it, because a signalled runner takes its workers down with
it and a killed one leaves them spinning at PPID 1 -- which is how the
found processes got there.

The re-execution verbs already carried their own clock and already left
nothing behind, so they are unchanged. They now strip the wrapper off a
command pasted after them, so the printed line serves both of its uses
unedited.

A supervisor that is itself killed outright still cannot stop anything.
`docs/design-decisions.md` holds the measurements and what they rule out.

## 0.1.2 - 2026-09-04

What the first day of use in three projects asked for.

### The application boundary can be declared once

`frames` and `preflight` instrument the files under a directory and call
everything else "not the application". The default was `src/` and could
only be moved with `--include`, once, on every command. One project keeps
its code in `cli/` and `viewer/lib/`, so every verb needed the flag and
one flag was not enough.

`package.json` can now carry the boundary, under `depug.include`, as one
path or a list, and `--include` can be repeated. The flag still wins,
because it is what a reader types to correct the other two.

### An empty index says what it was watching

`depug calls: 0` meant either "depug watched nothing" or "the test called
nothing depug watched", and the output could not tell them apart. Another
project's first probe put the function it wanted to watch inside the test
file, which no boundary reaches because test files are never
instrumented, and read 0 calls with nothing to explain it.

The notes now say how many files each directory holds that depug would
instrument, where the boundary came from, and whether the test's own file
sits outside it.

### `--help` after a verb prints usage

`depug frames --help` printed "the command must follow `--`" and exited
2. Only the first argument was checked. The flag now counts anywhere
before `--` and nowhere after it, where it belongs to the wrapped
command.

## 0.1.1 - 2026-09-03

depug installs whatever compiler the project is on.

0.1.0 asked the host for the parser, as a peer dependency at `>=5.5.4
<7.0.0`. Every project that tried to install it was on TypeScript 7, so
npm refused the whole tree and nothing installed. depug now carries
`typescript` itself, pinned to 6.0.3.

The host keeps its own compiler and depug reads only its copy, so the two
versions no longer have to agree. Measured on a host with 7.0.2 at its
root and a `tsconfig.json` that TypeScript 7 wrote: both reporters and
all five re-execution verbs ran, and the declared-type column still read
the host's own interfaces, reporting an optional property as optional and
a nullable one as accepting null. depug never reads the host's
`tsconfig.json`, which is why a configuration for a newer compiler cannot
reach the checker depug carries.

The cost is one more copy of the parser, 24 MB, on a host that is not
already on 6.0.3. A host on 6.0.3 shares one copy.

### Evidence files now name the version that wrote them

Every file an installed 0.1.0 wrote claimed `tool.version` was `0.0.0`.
The version was read from the manifest at a path counted from the source
layout, and the build puts each module one level deeper, so an installed
copy found nothing and fell back. A checkout reported the real version,
which is why no test saw it. The probe verb and the node:test reporter
held `0.0.0` as a literal and were wrong in both layouts.

TypeScript 7 is still not a parser depug can use, for the reason in the
0.1.0 notes.

## 0.1.0 - 2026-09-03

The first release.

### A failed test now names the evidence and the command that reaches it

An agent debugging a failed test infers what a value was from the code
around it. depug reruns the test with instrumentation and reports what the
value actually was. The whole entry point is two lines a failure prints:
an absolute path to an evidence file, and the command that runs that one
test again.

The parenthetical between them says whether that file can answer.
Classifying 155 real failures from one project's history put 94.2% in the
shape where the function that produced the wrong value had already
returned before the error was built, leaving nothing in the stack for any
capture to find. That is the case the rest of the tool exists for, and the
snapshot says so rather than presenting frames that cannot help.

- **`snap`, the always-on layer.** A reporter writes one evidence file for
  each failed test and prints the two lines. It records failure text and no
  local variables: capturing locals in JavaScript means the V8 inspector,
  which binds the tool to one runtime and costs 93 µs for every caught
  exception whether or not a test fails, and `frames` and `flt` reach the
  same values on demand for the 5.8% where they would have helped.
- **`frames`** indexes every application call one test makes. `--at
  <file>:<line>` converts a line into the calls whose function holds it,
  innermost first.
- **`preflight`** runs the same test twice in separate processes and
  compares the calls, because every other verb addresses a call by its
  index inside the test. Measured on 80 tests across 53 files of one
  project, 80 matched their own second run.
- **`probe`** records what one function received and returned, beside what
  it was declared to receive and return, with the values that crossed.
- **`flt`** follows one call statement by statement, carrying only what
  changed since the previous record, folding a loop's middle into a marker
  that says how many iterations went unobserved.
- **`exec`** evaluates an expression inside one call, at one line, on one
  visit, in that line's own scope. It is the only verb that changes what
  the program computes, and only the launcher arms it.

### Instrumentation happens in the transform, not in a debugger

TypeScript becomes JavaScript before it runs and the test runner owns that
step, so depug rewrites the target functions there. The rewrite splices
text at offsets read from the AST and never prints the tree back out: a
printer chooses its own line breaks, and every position depug records
would then describe the printed text rather than the file the author
wrote. No inserted string carries a newline, so the line count cannot
change, and the recorded line and column go in as literals that a later
esbuild or vite pass moves but does not rewrite.

The consequence worth stating is that this is not tied to a runner.
vitest owns the transform step through a vite plugin and Node owns it
through `module.registerHooks`, and both are supported with the same
transforms, the same ids, and the same files on the other side.

### What the files say when they do not know

- An unpaired `suspend`: the awaited value rejected before the resume
  record ran.
- `parameters_not_observed` in a probe: a destructured parameter has no
  single binding to read, so the value is unknown rather than `undefined`.
- `skipped_iterations` in a trace: a loop's folded middle went unobserved.
- A trace with no statement records: the call's body is a single
  expression, and the work is in a function it hands back.
- Events under `test.concurrent`: two concurrent tests in one worker share
  one current-test pointer, so `test` on a record can name the wrong one.
  The call ids stay correct.

### Cost

The always-on layer writes a file when a test fails and does nothing
otherwise. A verb's instrumentation is about 67 ms for each worker
process, dominated by loading `typescript`, plus about 46 ns for each
recorded event. That is a formula rather than a multiplier because a ratio
only describes the workload it was taken on: the same instrumentation
measured 1.12x on heavy function bodies and 2.04x on four million trivial
calls. Instrumenting one project's whole suite ran 4961 tests to the same
result as without it, 14.31 s against a 14 s baseline.

### How it is checked

The suite type-checks the source, then runs example tests and
property-based tests together. The properties are the ones the design
rests on: that a rewrite never changes a file's line count, over generated
TypeScript rather than only over fixtures; that a rerun command selects
the test it names and no other; that a function id survives being written
and read back; and that counts cover every call while only the rendered
samples are capped.

Two rewrites are also run over a real codebase at a pinned commit, because
fixtures only cover the shapes their author thought of. That check is what
found the one rewrite bug that reached a real project.

### Distribution

The package ships compiled JavaScript built from the TypeScript sources.
Development runs the sources directly and needs no build; publishing does.
Node refuses to strip types from any file under `node_modules`, so a
package of `.ts` files is unusable on every path at once -- its command
line, a plain import, and a vitest config each fail on it. Installing the
packed tarball into a fresh project is what showed that, and is now part
of the release check.

The registry name is `@meganemura/depug`. npm rejects the unscoped name as
too close to `debug`, `depd`, `defu`, and `pug`, which is the same
closeness the name was chosen for. The command is `depug`.

### Scope

vitest and node:test, on Node, with `typescript` as a peer dependency from
5.5.4 up to but not including 7. TypeScript 7 moved its parser behind an
unstable entry point that offers no way to turn source text into a tree,
and depug parses one file for each re-execution. jest is left for later;
its route in is the same one the other two took, through the transform
step it owns.
