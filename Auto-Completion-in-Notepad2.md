# Auto Completion in Notepad2

## Settings
Open menu "Settings" -> "Auto Completion Settings".

![Auto Completion Settings](screenshots/AutoCompletion.png)

## Auto Indent Text
1. Auto move caret to next line with same indentation after pressing <kbd>Enter</kbd>. If current line ends with `{`, `[`, `(` or `:` or it starts with keywords that start a code block (such as `if` and `function` in many languages), caret in next line is indented one level more than current line, keywords that used to end the code block maybe added in third line in later case.
2. Auto continue next line for document comment block starts with `/**` or `/*!`.

## Auto Insert Text

1. Auto close none void tag's end tag after typing start tag's `>`. e.g. after type <kbd>&gt;</kbd> in body tag (`<body>`), the end tag `</body>` will be added after `>`. In some languages, this only has effects in comment and string.
2. Auto insert space after typing <kbd>,</kbd> when appropriate. *This need some improvements, see TODO below.*

### Auto Complete Braces and Quotes

1. Parentheses, auto insert `)` after typing <kbd>(</kbd> when appropriate.
2. Braces, auto insert `}` after typing <kbd>{</kbd> when appropriate.
3. Square brackets, auto insert `]` after typing <kbd>[</kbd> when appropriate.
4. Angle brackets, auto insert `>` after typing <kbd>&lt;</kbd>, mostly when `<` and `>` are used in generics / template in C++, C#, Java, etc.
5. Double quotes, auto insert `"` after typing <kbd>"</kbd> when `"` and `"` are used to quote string, bytes, etc.
6. Single quotes, auto insert `'` after typing <kbd>'</kbd> when `'` and `'` are used to quote string, bytes, etc. *This need some improvements, see TODO below.*
7. Backticks, auto insert <code>&grave;</code> after typing <kbd>&grave;</kbd>.
8. Enclose current selection by typing corresponding punctuation, see following table.

| key | result | key | result | key | result |
|--|--|--|--|--|--|
| <kbd>(</kbd> | `(selection)` | <kbd>{</kbd> | `{selection}` |<kbd>[</kbd> | `[selection]` |
| <kbd>'</kbd> | `'selection'` | <kbd>"</kbd> | `"selection"` | <kbd>`</kbd> | <code>\`selection\`</code> |
| <kbd>Ctrl + 3</kbd> | `'''selection'''` | <kbd>Ctrl + 6</kbd> | `"""selection"""` | <kbd>Ctrl + 9</kbd> | <code>\`\`\`selection\`\`\`</code> |

## Auto Complete Words and Functions
Auto show word list that match current input, not every word bundled with current scheme (keywords, types, functions, etc.) is shown, assembler instructions and registers in C/C++ and D are ignored.

When "Minimum length for number" is zero, numbers are ignored.

When "Scanning words in current document" is checked, words in current document will be scanned to find matching words. The default scanning timeout is 500 ms.

If word `foo` is followed by left parenthesis and `foo` is not a type, and not inside preprocessor line, then `foo()` will be listed in the auto-completion list instead of `foo`.

### Auto Complete Words in English IME Mode Only
Modern IME in native mode (Chinese, Japanese, Korean, etc.) may let user select English words, when this option is enabled, the selected English word will NOT trigger auto-completion.

### Case Insensitive Auto Completion
Check "Settings" -> "Auto Completion Ignore Case" or "Auto completion is case insensitive.".

### Context-Based Auto Completion
1. Only list preprocessor directives after the starting character, that is <kbd>#</kbd> in most languages.
2. Only list Objective C/C++ keywords, Java/Kotlin annotations, Julia macros, Python decorators, Cobra directives after <kbd>@</kbd>.
3. Only list HTML and XML tags after <kbd>&lt;</kbd> or <kbd>&lt;/</kbd>.
4. Only list LaTex and Texinfo commands after <kbd>\\</kbd>.
5. Only list Java, Kotlin and PHP document comment tags after <kbd>@</kbd>.
6. Only list Doxygen document tags after <kbd>@</kbd> or <kbd>\\</kbd>.
7. Only list C# document comment tags after <kbd>&lt;</kbd>.
8. Only list variables in Makefile, Perl, PHP, Ruby, TCL, etc. after <kbd>$</kbd>.

### LaTeX Input Method
Convert LaTeX-like abbreviations into Unicode characters on pressing <kbd>Tab</kbd>, e.g., `\sum` to ∑, `\:smile:` to 😄.

See https://docs.julialang.org/en/v1/manual/unicode-input/ for all supported LaTeX sequences, and https://github.com/iamcal/emoji-data for all supported emoji sequences.

## TODO
1. Improve auto insertion space after comma when comma is used as digit group sign.
2. Improve auto insertion for single quote when it's used as apostrophe (right single quotation mark).
3. Use contains method to match input other than starts with method, this feature is found in many modern IDEs.
4. Support external API files like SciTE and many other editors.
5. Use approximate string match method, the is future is found in many modern powerful IDEs.
