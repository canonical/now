# Preface

This document records the design of `internal/cli` and `cmd/now` - the
flag grammar, the approval flow, the stream discipline, and the full
cycle that threads every subsystem together. The emphasis is on
decisions and discussions that the code cannot show.

The CLI is the orchestrator and the only policy-maker in the project:
it parses the command line, loads configuration, resolves busybox,
probes confinement, generates the script, **owns the approval step**,
and executes. Every other package is mechanical - the division of labor
is deliberate (see `.kb/engine.md` for the engine side of that split).
`cli.Run(RunOptions)` performs the full cycle; `cmd/now/main.go` is a
four-line dispatcher that hands it the real streams.

IMPORTANT: Read the .kb/agents.md file.


# Laws

## §1 - stdout belongs to the script; stderr belongs to now

The generated script's output goes to stdout so it can be piped; the
script-for-review, approval prompts, and all errors go to stderr.
This was decided after an earlier design printed the script to
stdout and switched behavior on whether stdout was a terminal -
rejected as embedding CLI policy in the wrong place and for
breaking the pipe use case (script output had to be separated from
the review text).

## §2 - Approval reads /dev/tty, never stdin

stdin is data (the `-`
placeholder consumes it); the approval question goes to the
controlling terminal so both can coexist. This fixed a real bug:
`cat file | now "explain this" -` drained stdin during parsing and
the approval read then saw EOF - which, worse, silently read as an
empty line and auto-approved.

## §3 - No terminal and no `-y`/`-q` is an error, not a skip

"We had to approve but cannot" - exit 1 with `cannot ask for approval
without a terminal`, rather than guessing the user's intent.

## §4 - CTRL-C cancels cleanly in any phase

`signal.NotifyContext` at
`cli.Run` entry; the context threads through the API call
(`http.NewRequestWithContext`), the approval wait (`select` on
`ctx.Done()`), and execution (`exec.CommandContext`). Before this,
only the approval phase handled the signal, and the semantics
changed per phase - documented as the "Signal handling" TODO item
and resolved by threading context everywhere.

## §5 - Fail-fast ordering, all before the model call

Parse errors,
missing commands (`-c`), missing grant paths (`-r`/`-w`), config
load, busybox resolution, sandbox probe. `TestRunSandboxFailsBefore-
APICall` pins the strongest form: broken confinement → zero API
requests. The rationale is constant: the model call costs money and
the human review costs attention; neither is spent on an invocation
that cannot run.


# Concepts

## The full cycle (cli.Run)

Order matters and each step's position is a decision:

1. `signal.NotifyContext` - the root context, from the entry point.
2. `Parse(argv, stdin)` - flags and the request; `-h`/`--help` prints
   usage and exits zero *here*, not in main.
3. Setup load - `$NOW_HOME/now.cnf` or `$XDG_CONFIG_HOME/now/now.cnf`
   (or the injected `SetupPath`,
   exists for tests, which point it at a temp file with a fake API
   URL), resolving the `-m` model name through its provider. A missing
   file plus no `-y`/`-q` offers the sample-script bootstrap below.
4. **Write-mode branch** - when `-f`/`-o` selected a format, the cycle
   diverges here and never reaches the run-mode steps below. See
   "Write mode" below.
5. `busybox.Probe` - resolves path + applets; both the prompt (applet
   list) and the sandbox (binary path) consume the result, so it
   precedes both.
6. Grant assembly + `sandbox.Probe` when confining - including adding
   the `-c` command paths to `Readable` (the `-c` implies `-r` rule;
   note it applies *only when already confining* - `-c` alone never
   turns confinement on).
7. `engine.Generate` - with `Complete` closing over the loaded setup
   options; this closure is the only place the completions package
   enters the cycle, keeping the engine decoupled (see
   `.kb/engine.md`).
8. `Approve` - the CLI's own policy domain (below).
9. `engine.Run` - only if approved; **not calling Run is the skip
   path**, there is no "don't run" flag to thread through.

## Write mode (-f / -o)

`-f` selects an output format; `-o` selects an output file; `-t`
is a documented alias for `-f plaintext` (see flag grammar).
Either puts **now** in write mode: content is generated and written
out, and nothing is approved or executed. The run-control and
confinement flags (`-y -q -x -b -s -r -w -n`) are rejected by the
parser in this mode, since they assume execution. The reject error
names the flag that selected the mode (`cannot use -q with -t`, not
a generic pair), since the user may have typed `-t` or `-o` and never
`-f` at all. `-c` is allowed only
with `sh`, where it feeds the script prompt as in run mode; a
non-`sh` format has no command surface.

Format resolution, in `Parse` after flag parsing:

- `-f` validates its value verbatim against `^[a-z0-9]+([.-][a-z0-9]+)*$`
  (no lowercasing - uppercase is an error, not a fix). `"shell"` is a
  quiet, undocumented alias for `"sh"` (the only one; `"bash"` is not,
  as it implies a non-POSIX syntax). The alias is normalized in
  `setFormat` before validation, so all downstream `== "sh"` checks
  see the canonical form.
- `-o` without `-f` infers the format from the file extension:
  `filepath.Ext` lowercased, matched against the same constraint. An
  empty extension means `sh` (write the script). An extension that
  does not match is an error (`cannot infer output format from -o;
  use -f`), since the user asked for a file we cannot classify.
- `-f` always wins over `-o`'s extension; there is no cross-check
  (`-f json -o x.md` writes JSON to `x.md`).
- `-t` aliases `-f plaintext`, calling the same `setFormat` with the
  flag name swapped. All `-f` semantics carry over: it suppresses
  `-o`'s extension inference. Setting a format twice conflicts -
  `cannot use -f more than once` for the same flag,
  `cannot use -t with -f` otherwise. `-t` is
  documented in the usage text (unlike the `"shell"` alias). No
  format is special-cased downstream - `plaintext` rides the same
  format-mode path as any other format token.

Three modes branch in `cli.Run` on the resolved `Format`:

- **Run mode** (`Format == ""`): the default cycle above.
- **Write-script mode** (`Format == "sh"`): `busybox.Probe` still runs
  (the applets feed the script prompt - the same code path as run
  mode), then `engine.Generate`, then write. No sandbox probe, no
  Approve, no Run.
- **Format mode** (`Format` other): `busybox.Probe` is skipped entirely
  (the model produces content, not a runnable script, so busybox is
  not needed), then `engine.Generate`, then write.

The `proposeSample` fallback (missing config → generate+run a config
creator) is run-mode only: it would have to execute, and write mode
never does. A missing config in write mode is a hard error.

### The Output field (script-to-execute vs script-to-dump)

Run mode and write-script mode share the script prompt and the SCRIPT
reply protocol, but the args mean different things: a script that will
**execute** reads them in `"$@"`, while a script that is only **dumped**
never runs, so `"$@"` is meaningless. `BuildOptions.Output` (threaded
`Options` → `GenerateOptions` → `BuildOptions`) carries that
distinction:

- **Run mode** (`Output == false`): the user message frames args as
  `## REQUEST DATA IN "$@"` with `N:<arg>` lines (N the index in
  `"$@"`), plus the run-time notes (use `"$@"`/`$1`/`$2` or
  literals; quote-escape warnings; sanitization warnings).
- **Write-script mode** (`Output == true`): the user message frames
  args as a `## REQUEST DATA` block with `N:<arg>` lines, with the
  inference note using "script". `"$@"` is never mentioned.
- **Format mode**: `Output` is ignored; the user message uses the
  same `## REQUEST DATA` block (the shared `writeData` helper),
  with the inference note using "output".

`cli.Run` sets `Output: true` only in `writeOutput` (the write-mode
branch); the run-mode `engine.Generate` call leaves it at its zero
value (`false`). The system message is unaffected by `Output` - a
dumped script still uses `busyboxPrompt` + `## ALLOWED COMMANDS`
and the SCRIPT reply protocol, since the model still
produces a script; only the user-message arg framing changes.

Output writing appends a trailing newline always: formatted content
tends to embed newlines, and a final newline is expected there. `-o`
does not create parent directories (fails if the dir is missing) and
does not pre-`Stat` the file (it is being created). Success is silent.

## Flag grammar

- Flags are recognized **only before the request**; everything after
  it is an argument. Pinned by tests (e.g. `-w` after the request is a
  plain argument).
- `-y` approve, `-q` approve-and-hide, `-x` trace, `-c cmd,...`,
  `-r path`, `-w path`, `-n` network, `-s` sandbox, `-f fmt`,
  `-o file`, `-t` (alias for `-f plaintext`), `-p file` read request
  from a prompt text file, `-i file` read a reference file for the
  prompt. `=`-forms work for value-taking flags. Grants repeat and
  accumulate.
- `-x` matches the shell flag it passes through: with `-x`, the
  script runs under `sh -x`, so each command prints to stderr as it
  executes. It was named `-t` before; that spelling was freed for the
  `-f plaintext` alias, since plain text is the common write-mode
  case and earned the short flag.
- `-i <path>` reads a reference file into the prompt (see
  `.kb/prompt.md`): the content is listed under the path as given,
  and the model may refer to the file by that path in the script.
  The files are not arguments - they never reach `"$@"`. The file
  is probed with Stat before being read: missing, a directory, or
  larger than 256k is an error without reading a byte, and the
  content must be valid UTF-8. In sandbox mode the paths are
  granted readable (like `-c` command paths), since the prompt
  names them as readable paths. `-i` alone does not turn
  confinement on. Valid in write mode too, and in every format, as
  data for the request.
- Exactly one `-` placeholder in the whole invocation, either as the
  request (stdin lines joined with newlines; multi-line requests are a
  feature - organizing a request with space is a primary use case,
  hence no line limit) or as an argument position (stdin lines
  injected there). Never both. Empty stdin as the request is an
  error; empty lines are dropped.
- `-p <path>` is a third request source, mutually exclusive with the
  request position: with `-p` there is no request positional, so every
  positional is data and `-` remains available as an argument
  placeholder. The file is read as a single blob, so its formatting
  (blank lines, indentation) is preserved as given; stdin is read
  line-by-line with empty lines dropped, in both the request and the
  argument positions. The point of `-p` is that stdin stays free for
  the script to consume at run time. Valid in write mode too; it only
  selects the request source.
- **History of dropped designs** (each was implemented or designed,
  then removed - do not resurrect without discussing):
  - Labeled path sets (`1: ... 2: ...`) - superseded when arguments
    became a flat, meaning-free list.
  - `-x` trace - first named `-t`, then renamed to `-x` to match the
    underlying shell flag it passes through (`sh -x`); the old `-x`
    execute-grant reservation never materialized and is withdrawn.
    The freed `-t` became the documented `-f plaintext` alias.
  - `-w` commands - renamed to `-c`; `-w` now means writable grant.
  - `-l` local mode (all writable, network off) - deleted as a
    redundant spelling of `-w /`.
  - Usage on error - usage prints only on explicit `--help` or no
    arguments; errors are one line, no appended usage.
- `Options` is intentionally minimal; parser bookkeeping must not
  leak into it (stdin is handled inline during parsing). One
  deliberate exception: `FormatFlag` records the flag that selected
  the format (`-f`, `-t`, or `-o`), set inside `setFormat`, so
  conflict errors name a flag the user typed.

## Buffered mode (-b)

`-b` captures output and shows it only when the script fails, so a
successful run stays quiet. The buffer is a single internal
`bytes.Buffer` serving as both the script's stdout and stderr.

The approval output follows the same destination as the script
output - `cli.Run` computes the writers (buffer or real) *before*
calling `Approve`, so the review and the execution share one stream:

- **`-b` alone**: script shown on real stderr, approval read from the
  tty, then execution output buffered.
- **`-by`**: the script review and the `[ ENTER | CTRL-C ]`
  separator go into the buffer too. A successful run produces
  nothing at all; on failure the whole buffer flushes to stderr.
- **`-bq`**: Quiet suppresses the script and the separator; nothing
  is produced anywhere, and the buffer stays empty on success.
- **`-y` (and `-by`)**: the `[ ENTER | CTRL-C ]` line always prints
  to the selected output even though no question is asked - the
  usual separation between the printed script and the output of the
  script. With `-b` it lands in the buffer; with plain `-y` on
  stderr. Quiet is the only mode that suppresses it.

`-b` composes with `-x`: trace output also goes to the buffer and
only appears on failure.

## Approval (Approve)

- `-q` hides the script entirely; otherwise the script prints on
  stderr before asking.
- `-y`/`-q` approve without asking - including when stdout is a pipe.
  (An earlier behavior keyed on stdout-not-a-terminal to *skip*
  execution; that entire notion was removed with the stdout/stderr
  redesign - the terminal check now only decides *whether a question
  can be asked*, and its absence is an error, not a mode.)
- The question is printed to stderr; the answer is read from
  `/dev/tty` (injectable as `ApprovalOptions.TTY` for tests - the
  field exists because tests cannot open the real tty reliably, and
  it doubles as the seam that made interactive-path tests possible).
- ENTER (empty line) approves; any other input cancels; EOF cancels
  - explicitly distinguished from an empty line, because a drained
  tty reading EOF would otherwise auto-approve. The EOF-vs-empty-line
  bug was real and is pinned by `TestApproveEOFCancels`.
- CTRL-C during the wait selects on `ctx.Done()` and cancels - the
  line-reading goroutine is abandoned (bounded leak; the process is
  about to exit or move on).

## Testing design

- The e2e tests run the whole cycle against the fake completions
  server via a temp `SetupPath` - this exercises the real config
  loading, not a stub.
- `cmd/now` tests live in `package main` (not `_test`): they test the
  unexported `run`-era plumbing; the cycle itself moved to
  `cli.Run` where it is testable black-box.
- Environment-dependent paths skip honestly: bwrap unavailability
  (`requireBwrap`), a controlling terminal existing (the no-terminal
  approval tests skip when `/dev/tty` opens - in a devcontainer with a
  tty they cannot run, and would otherwise hang on the real tty).
- The fake-bwrap/fake-LLM/fake-command patterns and the
  zero-API-request ordering assertions are shared infrastructure
  across packages; see also `.kb/busybox.md` (fake busybox probing)
  and `.kb/sandbox.md` (fake bwrap proc-form matrix).
