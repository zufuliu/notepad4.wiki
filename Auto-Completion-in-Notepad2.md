# Auto Completion in Notepad2

## Auto Indent Text
1. Auto insert space after entering <kbd>,</kbd>. **This need improved to handle digit group sign.**
2. Auto move cursor to next line and indent after entering <kbd>Enter</kbd> on line ends with `{`, `[`, `(` and `:` or  line starts with keywords that start a code block, like `if` in many language.
3. Auto continue next line for document comment block starts with `/**` or `/*!`.

## Auto Close HTML and XML Tags
Auto complete none void tag's end tag after entering start tag's `>`. e.g. after type <kbd>&gt;</kbd> in body tag (`<body>`), the end tag `</body>` will be added after `>`.

In C family languages, it only has effects in comment and string.

## Auto Close Braces and Quotes
1. Auto add `)` after entering <kbd>(</kbd>.
2. Auto add `}` after entering <kbd>{</kbd>.
3. Auto add `]` after entering <kbd>[</kbd> in languages except Android Smali and Java bytecode (jasmin and javap), where `[` is used to indicate array type.
4. Auto add `>` in C++, C#, Java after entering <kbd>&lt;</kbd> when `<>` is used in geriatric type/template.
5. Auto add `"` after entering <kbd>"</kbd> when `"` isn't used as a character literal.
6. Auto add `'` after entering <kbd>'</kbd> where `'` isn't used as a character literal in languages except plain text, HTML, XML, VB and VBScript (line comment), Verilog (preprocessor), C++ (digit separator), Lisp (operator). ***This need some improvements.***
7. Auto add &grave; after entering <kbd>&grave;</kbd>.

## Auto Complete Words and Functions
Auto show word list that match current input, not every word bundled with current scheme (keywords, types, functions, etc.) is shown, assembler instructions and registers in C/C++ and D is ignored.

If "Include Document Words" is checked, words in current document will be scanned to find matching words.

If word `foo` is followed by left parenthesis and `foo` is not a type, and not inside preprocessor line, then `foo()` will be listed in the auto-completion list instead of `foo`.

## Auto Complete Words Only in English IME Mode
Modern IME in native mode (Chinese, Japanese, Korean, etc.) may let user select English words, when this option is enabled, the selected word will NOT trigger auto-completion.

## Context-Based Auto Completion
1. Only list preprocessor directives after the starting character, that is <kbd>#</kbd> in most languages.
2. Only list Objective C/C++ keywords, Java annotations, Python decorators, Cobra directives after <kbd>@</kbd>.
3. Only list HTML and XML tags after <kbd>&lt;</kbd> or <kbd>&lt;/</kbd>.
4. Only list LaTex and Texinfo commands after <kbd>\\</kbd>.
5. Only list Java and PHP document comment tags after <kbd>@</kbd>.
6. Only list Doxygen document tags after <kbd>@</kbd> or <kbd>\\</kbd>.
7. Only list C# document comment tags after <kbd>&lt;</kbd>.
8. Only list variables in Makefile, Perl, PHP and Ruby after <kbd>$</kbd>.

## Settings
The menu "Settings" -> "Auto Completion" has some settings to configure auto completion behavior. May be it's better to add a dialog to configure each function/item like Notepad++'s *Auto-Completion* settings.

Other settings not available in the menu (all in "Settings" section of Notepad2.ini):
1. `AutoCDefaultShowItemCount`, displayed/visible item count in auto completion list box, default is 16.
2. `AutoCMinWordLength`, minimum word length to trigger auto completion, default is 1.
3. `AutoCMinNumberLength`, minimum length (without prefix) for a number literal (word starts with `0`-`9`) to trigger auto completion, default is 3.

## TODO
1. Handle auto indent when comma is used as digit group sign.
2. Improve auto completion for single quote.
3. Add a flag to enable case insensitive auto completion, currently only number literal is case insensitive compared.
4. Use contains method to match input other than starts with method, this future is found in many modern IDEs.
5. Support external API files like SciTE and many other editors.
6. Use approximate string match method, the is future is found in many modern powerful IDEs.
