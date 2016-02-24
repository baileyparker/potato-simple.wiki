Each fixture is a directory containing several plain text files. No weird file formats. No magic. Certain filenames have meaning to the test harness:

  - `fixture.sim` - The SIMPLE script that is the subject of this test (`sc` will be run with various flags and given this script as input)
  - `scanner` - A dump of the stdout from running the fixture through the scanner (ie. `./sc -s fixture.sim > scanner`)
  - `scanner.error` - The same as above, but the `.error` indicates that the scanner failed (returned a non-zero status code and wrote `error: ` to stderr) *Note: the file still only contains what was printed to stdout by `sc`.*

This `scanner`/`scanner.error` pattern (called a phase) also works for the other flags: `parser_cst`/`parser_cst.error` (`-c` flag), `parser_cst_dot`/`parser_cst_dot.error` (`-c -g` flags).

For example, a fixture that is valid SIMPLE may look like this:

    /valid
     \
      +-- fixture.sim
      +-- scanner
      +-- parser_cst

While a fixture that scans properly but should error in the parser may look like this:

    /parser_error
     \
      +-- fixture.sim
      +-- scanner
      +-- parser_cst.error


Note that you can only have one of `phase` or `phase.error` not both since the presence of the `.error` file signifies to the test harness that the fixture fails at that phase.

Any other files in the directory are ignored. Any phases you do not include in your fixture aren't tested (however they may be implicitly run, if for example you provide parser CST output but no scanner output). By convention, you may place a `comments.txt` or `comments.md` into your fixture directory if your test needs clarification.