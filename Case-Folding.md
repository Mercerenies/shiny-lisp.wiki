# Case Folding

ShinyLisp bases its substitution rules on the capitalization, or case, of characters. As some characters are treated as special, it is necessary to define a few roundabout rules for capitalization. In the common cases, the rules will follow intuition, so the capital form of any alphabetical letter is the corresponding capital letter. However, some other symbols have capital forms which can be unexpected. They are all listed here for convenience.

### Rules
1. Each alphabetic character maps to its uppercase form.
2. The characters on the number line alternate between lower and upper forms (so `!` is lowercase of `@`, `#` is lowercase of `$`, etc.).
3. Unless the SHIFT variant of a key is a special character, the capital form is often simply the same key with SHIFT pressed (so `,` is lowercase of `<`, `-` is lowercase of `_`, etc.).
4. `|` is the capital of `` ` ``, and `>` is the capital of `;`

### Table

| Lower | Upper |
|:-----:|:-----:|
| a     | A     |
| b     | B     |
| c     | C     |
| d     | D     |
| e     | E     |
| f     | F     |
| g     | G     |
| h     | H     |
| i     | I     |
| j     | J     |
| k     | K     |
| l     | L     |
| m     | M     |
| n     | N     |
| o     | O     |
| p     | P     |
| q     | Q     |
| r     | R     |
| s     | S     |
| t     | T     |
| u     | U     |
| v     | V     |
| w     | W     |
| x     | X     |
| y     | Y     |
| z     | Z     |
| !     | @     |
| #     | $     |
| %     | ^     |
| &     | *     |
| ,     | <     |
| -     | _     |
| =     | +     |
| /     | ?     |
| `     | \|    |
| ;     | >     |