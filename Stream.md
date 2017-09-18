A stream is an object used for passing through string content. It has a start position in its content; only content after this start position can be retrieved.

## Methods

#### getch()

```lua
string character = stream:getch()
```

Gets the character at the start of the stream.

#### next()

```lua
string text = stream:next( number n = 1 )
```

Advances the stream's start position by `n` characters, returning the text skipped past.

#### eof()

```lua
bool eof = stream:eof()
```

Returns whether the stream's start position is past the end of its content.

#### test_string()

```lua
bool str = stream:test_string()
```

Returns whether the stream's content starts with a string-opening character (`"`, `'`).

#### consume_string()

```lua
string str = stream:consume_string()
```

Returns a parsed string from the stream's content, advancing its start position.

> Note that this function may return a malformed string if an ending character to the string isn't found. This can be checked easily by verifying that the last character matches the first and that the second-to-last character isn't a `\` or that there are an even number of `\` characters preceding the last.

#### test_word()

```lua
bool word = stream:test_word()
```

Returns whether the stream's content starts with an alphanumeric character (or `_`). (`[a-zA-Z0-9_]`).

#### consume_word()

```lua
string word = stream:consume_word()
```

Returns a word string from the stream's content, advancing its start position.

#### test_number()

```lua
bool number = stream:test_number()
```

Returns whether the stream's content starts with a number character.

#### consume_number()

```lua
string number = stream:consume_number()
```

Returns a number string from the stream's content, advancing its start position.

> Note that this may return a malformed number, e.g. ending in `e`. The return should be verified and handled accordingly should it be malformed.

#### test_symbol()

```lua
bool symbol = stream:test_symbol()
```

Returns whether the stream's content starts with a symbol character.

#### consume_symbol()

```lua
string symbol = stream:consume_symbol()
```

Returns a symbol character from the stream's content, advancing its start position.

#### test_whitespace()

```lua
bool whitespace = stream:test_whitespace()
```

Returns whether the stream's content starts with a whitespace character.

#### consume_whitespace()

```lua
string whitespace = stream:consume_whitespace()
```

Returns a whitespace string from the stream's content, advancing its start position.

#### test_comment()

```lua
bool comment = stream:test_comment()
```

Returns whether the stream's content starts with a comment opener.

> Note that this uses `//` and `/* .. */` for comments

#### consume_comment()

```lua
string comment = stream:consume_comment()
```

Returns a comment string from the stream's content, advancing its start position.

> Note that this uses `//` and `/* .. */` for comments
