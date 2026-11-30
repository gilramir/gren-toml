# Unreleased

Every fallback the package has is one it means, and says why; the rest are
proved away. Three types say what was only true before. Each is a breaking
change to a public type, but the version stays 1.1.0 for now: the package is
not yet published past the programs that take it, which are all changed with
it.

- `Toml.Ast.Document`'s `expressions` has at least one: every document ends
  with its last line, empty or not. A document read from text always had one;
  one an edit leaves empty now gets the empty file's one empty line.
- `Toml.Table.Value`'s `TableArrayValue` holds a `Tables`, an array of at
  least one table, as `[[ ... ]]` headers build it.
- `Toml.Literal.key` takes a key of at least one part. An empty array was the
  key `""` before; write `[ "" ]` for that.
- `Toml.Edit.removeTable` keeps the comment block directly above the next
  header, which is that header's, where it took it with the removed table. It
  also removes a table written with dotted keys, `build.user = "me"` under
  `[hosts]` or `hosts.build.user = "me"` at the top, which it left in place
  before, though `renameTable` renamed it.
- `Toml.Table.Error` says where: `keys`, the path as its keys (a quoted
  key's dot does not split it, where `path`'s joined string cannot tell),
  and `line`, the line from 1 that the rejected expression begins on. For a
  key defined twice that is the second definition. `path` stays.
- A path through an array of tables names its last item in `Toml.Edit`'s
  lookups, as documented: after `[[peer]]` `x = 1` `[[peer]]` `y = 2`,
  `get [ "peer", "x" ]` is `Nothing` and `set` adds an `x` to the last item,
  where both found the first item's.
- A dotted key that writes into a table nothing had defined (one an earlier
  `[a.b.c]` made on the way) defines it, so a later `[a.b]` header for it is
  refused, as TOML's `fruit.apple` example says.
- Arrays and inline tables nest at most 256 deep; deeper is a parse error with
  its line, where a few thousand `[` overflowed the stack. A long run of quotes
  after `"""` is counted in a loop, for the same reason.
- A comment written by `Toml.Edit` or `Toml.Encode` is split at its line
  endings, one comment line each (a trailing one joined by spaces), and loses
  the characters a comment cannot hold, so a newline in it cannot start a key.
- Bytes that are not UTF-8 are reported at the line and column of the first bad
  sequence, rather than at line 1, column 1.
- `Toml.Decode.int`'s documentation gives its limit as the range of an `Int`,
  not 2^53, which was stock Gren's.
- Inside: `geng checks` reports no fallback that can run unmarked, none that
  never runs, and nothing open. Each `meant` names a reason in `Toml.Reason`
  (malformed input, a key not in the document, an optional part not there,
  the end of a scan, a caller's index past an edge, a refused move, and two
  promises of another library's no refinement can state). The grammar's
  alternatives are chained with `Maybe.orElseLazy` and `Result.onError`, not
  written as defaults, and an upsert matches `Toml.Slot`'s `Absent` and
  `Present`.

# 1.1.0

Write all four string forms, change an array one element at a time without
losing the note against any of them, and take the blank line with the key it
belongs to.

- Add `multilineString`, `literalString` and `multilineLiteralString` to
  `Toml.Literal`, `Toml.Edit` and `Toml.Encode`. The package could read all
  four kinds of string literal but only wrote one, so a value with newlines in
  it came out as one long line full of `\n`. `string` still writes a basic
  string, so nothing a program already writes changes. The two literal forms
  have no escapes, so they return a `Maybe` rather than quietly writing another
  form.
- Add `appendTo`, `setAt` and `removeAt` to `Toml.Edit`, for changing a single
  element of an array. Until now the only way was to `set` the whole array,
  which rewrote every element and lost the indentation and comments of the ones
  that were not changing. These three leave the other elements' text exactly
  where it was. `removeAt` also removes the comment written against the element
  it removes.
- Add `insertAt` and `moveAt` to `Toml.Edit`. Those three cover adding at the
  end, changing in place and taking out, which still leaves no way to reorder a
  list: a `removeAt` and an `insertAt` lose the note written against the
  element, each of them correctly, and walking the new order down the list with
  `setAt` keeps every note against its *position*, so a move leaves `# me`
  written against somebody else's city. `moveAt` takes the value and its note
  together. `insertAt` puts an element anywhere in the list rather than only on
  the end, and the elements around it keep their lines, their indentation and
  their comments as the others leave them.
- Add `respell` and `respellAt` to `Toml.Edit`, for changing how a value is
  *written* rather than what it means. `set` compares by meaning, so when a
  program switches from `string` to `multilineString` it sees no change and
  writes nothing. `respell` is `set` without that comparison. It rewrites the
  value and keeps the key's comments and its place in the file, which `remove`
  followed by `set` did not. `respellAt` does the same for one element of an
  array. `set` itself is unchanged: `'a'` still equals `"a"`, and a save that
  changes nothing still touches nothing.
- `remove` now takes the blank line above a key's comment block with it, when
  the block leaves a blank line or the end of the file below it. `blankBefore`
  is a field of the key's own `Comments` and `introduce` writes that line, so
  without this a program that wrote a key when a setting was on and removed it
  when the setting went back to its default added one empty line to the file
  per cycle. A block with a blank line on one side only keeps it: that one
  separates what is above the key from what is below it.

# 1.0.0

First release.
