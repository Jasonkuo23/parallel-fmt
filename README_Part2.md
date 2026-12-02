# Part 2: Parallel formatting with Pthreads

Part 2 runs the candidate byte ranges produced by the Part 1 parser through a
pool of formatting workers. Each range becomes one task. The main thread reads
the ranges in input order, submits them to the queue, and writes the completed
results in that same order. Piped input is saved in a temporary file so the
main thread can read each range after parsing.

Each worker runs the GNU coreutils 8.32 line-breaking algorithm with private
formatting state. Up to twice the worker count in tasks can be outstanding.
A file containing a single candidate paragraph uses one worker for formatting.
See [parallel_fmt.c](parallel_fmt.c) for the pool and [formatter.c](formatter.c)
for the formatting logic.

## Build and run

From the project root on Linux, use GCC and Make:

```sh
make
./inspect_paragraphs tests/input.txt
./parallel_fmt -j 4 -w 40 tests/input.txt
cat tests/input.txt | ./parallel_fmt -j 2 -w 40
```

`-j N` sets the number of worker threads (default 4). `-w N` sets the line
width (default 75). The two formatting commands above print the same text.

## Verify the parallel executable

The repository includes the expected output for `tests/input.txt` at width 40.
Run this check from the project root. Each successful comparison prints
`MATCH`; a build, formatting, or comparison error stops the check.

```sh
(
  set -eu
  export LC_ALL=C
  make
  actual=$(mktemp)
  trap 'rm -f "$actual"' EXIT
  for workers in 1 2 4 8; do
    ./parallel_fmt -j "$workers" -w 40 tests/input.txt > "$actual"
    cmp tests/reference.txt "$actual"
    echo "MATCH: $workers worker(s)"
  done
)
```