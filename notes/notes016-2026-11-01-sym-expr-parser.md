# A parser for the printed symbolic expressions, and a report-format fix

Prompt (Peter Sewell, Claude Code session of 2026-11-01, verbatim; given in the
archsem-iris context, where the Lean side reads `objcheck` reports):

> 13:42: For the report parser, replace it as you describe.  For the expression
> parser, add to linksem a parser inverse of string_of_sym_expr, and then use that.

(Claude:) This note was written by Claude (Fable 5.1).  The wider context is
archsem-private's `notes073`/`notes074`: the Lean proofs in archsem-iris read
`objcheck resolve` reports and had their own parsers for the report format
and for the expressions `string_of_sym_expr` prints; the first duplicated
`report_format.lem`, the second had no counterpart in linksem.  Both are now
linksem's: the Lean is the lem-lean output for these modules.

## Changes

- `src/symbolic_resolution.lem`: `sym_expr_of_string` and
  `sym_flag_of_string`, inverses of `string_of_sym_expr` and
  `string_of_sym_flag`, after the printers.  Tokens are parentheses, `~`, and
  maximal runs of other non-space characters (the printer separates binary
  operators and the keywords by spaces and fully parenthesises); a recursive
  descent (`sym_expr_of_tokens`/`sym_flag_of_tokens`) over the token list
  returns the value and the remaining tokens.  The one point of lookahead is
  a flag beginning with `(`, which is either `(e) = 0` for a parenthesised
  `e` or `(f and g)`: the first reading is tried and the second taken if it
  fails or is not followed by `= 0`.  Numbers are hex with `0x` (constants)
  or decimal (range bounds), optionally negative.  The round trip
  `sym_expr_of_string (string_of_sym_expr e) = Success e` holds when the
  names in `e` contain no space, parenthesis or leading `~`, are not the
  keywords (`if`, `then`, `else`, `and`, `symbol`, `got`, `var`, `flag`) and
  do not look like numbers.  No existing function or signature changed.
- `src/report_format.lem`: `take_table_rows` rejected a row with more cells
  than the header.  A `resolve` report's value cell can contain ` | ` (the
  `|` operator, in every `ABS32`-style word `((0x0 & 0xffffffff00000000) |
  ...)`), so linksem's own `parse_report` could not read linksem's own
  `resolve` output.  Extra cells are now rejoined into the last column with
  ` | `, which reproduces the cell exactly because rendering separates cells
  by ` | ` and trims them; a row with fewer cells is still an error.

## Checking

A throw-away OCaml program linked against the installed library parsed every
value cell of every `symbolic_section` table in the `resolve --all` reports of
the three `read2` objects (archsem-iris `read2-using-linksem/output/`) and of
`test-objcheck-user`'s object, re-printed each and compared, and did the same
for synthetic expressions and flags exercising every constructor nested
(`if`, `and`, ranges with negative bounds, `~~`, negative constants, names with
`-` and `$`), plus five malformed strings that must be rejected: 1202 checks,
none failing.  The same check runs in Lean at every report read by archsem-iris
(`Linksem-derived.lean`), against the lem-lean-generated copies of both functions.
`make && make install` in the `ocaml551` switch; `objcheck` was not rebuilt
(nothing it uses changed in behaviour except the lenient table parsing).

## For the generated Lean

lem-lean emits the two parsers, like the other recursions here, as `partial
def`; the archsem-iris copy adds a fuel argument (the flag parser re-reads
its tokens as an expression first, so the token list alone does not
decrease).  Declaring the termination in the Lem, as `notes015` discusses,
would remove that difference.

## Addendum (2026-11-01, afternoon): the relocations' checks in `resolve` reports

Prompt (verbatim; archsem-iris context, the part concerning linksem):

> 14:23: Add to the plan a check, using objcheck, that when loaded and running
> (at a breakpoint at the start of main()) the memory contents do match what
> the linksem evaluator of the symbolic section contents would be for the
> section base addresses when loaded and running.  Then adapt the CN
> annotations within the example to be correct for this new example.  Then
> follow the plan.

(Claude:) The plan (archsem-private `notes075`) needs the relocations' checks
as hypotheses of the Lean theorem, so `resolve` reports now print them.
`sym_flag_of_sym_check : sym_check -> sym_flag` renders a check as a flag
that holds in an environment iff `run_sym_check` accepts there
(`SCheck_overflow e lo hi` as `SInRange e lo hi`; `SCheck_alignment e n` as
`SIsZero (e & (2^n - 1))`; `SCheck_equal _ a b` as `SIsZero (a - b)`), and
`render_sym_section_words`/`render_sym_section` append, after the words
table, a comment line and a `check | condition` table (kind: `overflow`,
`alignment`, `equal NAME`; the flag printed by `string_of_sym_flag`, so
`sym_flag_of_string` reads it back), absent when a section has no checks.
The comment line is needed because the report format reads consecutive rows
as one table.  The `checks = n` key is unchanged.  Rebuilt and installed;
`objcheck` rebuilt; the archsem-iris reports regenerated and read back by the
Lean side with the round-trip check.
