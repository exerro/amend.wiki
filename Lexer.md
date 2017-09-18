A lexer is an object for generating tokens from an input [stream](Stream).

## Methods

#### peek()

```lua
Token t = lexer:peek( number n = 0 )
```

Returns a token in the lexer's internal buffer `n` tokens into the buffer (0 for the first token, -1 for last)

> Note that any number greater than or equal to -1 as `n` is valid. This function should `consume()` if the buffer isn't filled.

#### next()

```lua
Token t = lexer:next()
```

Returns the first token in the lexer's internal buffer and moves one token forward.

> Note that this should behave as peek() in that it ensures the internal buffer's length is sufficient.

#### mark()

```lua
lexer:mark()
```

Marks the current token as in-use so that it can be returned to later using `back()`.

#### back()

```lua
lexer:back()
```

Returns to the last marked token.

#### unmark()

```lua
lexer:unmark()
```

Discounts the last call to `mark()`.

#### test()

```lua
Token? t = lexer:test( TokenType type, string? value, number n = 0 )
```

Returns the token with lookahead `n` if it matches the given parameters, otherwise `nil`.

> Note that if value is falsey, the value isn't compared, just the type.

#### skip()

```lua
Token? t = lexer:skip( TokenType type, string? value )
```

Equivalent to:
```
local t = test( type, value )
if t then
	next()
	return t
end
```

#### eof()

```lua
bool eof = lexer:eof()
```

Returns whether there are any more non-EOF tokens in the internal buffer.

#### can_push()

```lua
bool can_push = lexer:can_push()
```

Returns whether the lexer can push tokens to its internal token buffer.

#### pusht()

```lua
Token t = lexer:pusht( Token t, bool force = false )
```

Pushes a token to the internal buffer if either `force` is `true` or `can_push()` returns `true`, and returns it.

#### consume()

```lua
lexer:consume()
```

Consumes input from the lexer's stream, generating zero or more tokens.

> Note that if the end of the stream is reached, it should push an EOF token (multiple times, if necessary).
