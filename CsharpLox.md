# `Scanner` Class Methods Description

## Constructor
### `public Scanner(string source)`
Initializes a new instance of the `Scanner` class with the provided source code.

## Methods

### `public List<Token> ScanTokens()`
Scans through the entire source code, tokenizing it into a list of tokens and adding an EOF (end of file) token at the end.

### `private bool isAtEnd()`
Checks if the scanner has reached the end of the source code.

### `private void ScanToken()`
Scans the next token from the source code, handling different characters and recognizing tokens accordingly.

### `private char Advance()`
Advances the scanner to the next character in the source code and returns the current character.

### `private void AddToken(TokenType type)`
### `private void AddToken(TokenType type, object literal)`
Creates a new token with the specified type (and optional literal value) and adds it to the list of tokens.

### `private bool Match(char expected)`
Checks if the next character matches the expected character and advances if it does.

### `private char Peek()`
Returns the current character without advancing the scanner.

### `private void String()`
Handles string literals by advancing until the closing quote is found, then adds the string token.

### `private bool IsDigit(char c)`
Checks if a character is a digit (0-9).

### `private void Number()`
Handles numeric literals, including integers and decimals, and adds the number token.

### `private char PeekNext()`
Returns the character after the current one without advancing, or `\0` if at the end.

### `private bool IsAlpha(char c)`
Checks if a character is an alphabetical character (a-z, A-Z) or an underscore (_).

### `private bool IsAlphaNumeric(char c)`
Checks if a character is either alphabetical or a digit.

### `private void Identifier()`
Handles identifiers and keywords by advancing through alphanumeric characters and adding the appropriate token.
