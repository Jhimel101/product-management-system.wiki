# JavaScript Coding Standards
JavaScript has become a critical component in developing WordPress-based applications (themes and plugins) as well as WordPress core. Standards are needed for formatting and styling JavaScript code to maintain the same code consistency as the WordPress standards provide for core PHP, HTML, and CSS code.

## Indentation and Line Breaks #Indentation and Line Breaks
Indentation and line breaks add readability to complex statements.

Tabs should be used for indentation. Even if the entire file is contained in a closure (i.e., an immediately invoked function), the contents of that function should be indented by one tab:

`( function ( $ ) {`
    `// Expressions indented`
 
`<pre><code>function doSomething() {`
    `// Expressions indented`
`}`
`</code></pre>`
 
`} )( jQuery );`

## Blocks and Curly Braces #Blocks and Curly Braces
if, else, for, while, and try blocks should always use braces, and always go on multiple lines. The opening brace should be on the same line as the function definition, the conditional, or the loop. The closing brace should be on the line directly following the last statement of the block.

`var a, b, c;`
 
`if ( myFunction() ) {`
    `// Expressions`
`} else if ( ( a && b ) || c ) {`
    `// Expressions`
`} else {`
    `// Expressions`
`}`

## Naming Conventions #Naming Conventions
Variable and function names should be full words, using camel case with a lowercase first letter. This is an area where this standard differs from the WordPress PHP coding standards.

Names should be descriptive, but not excessively so. Exceptions are allowed for iterators, such as the use of i to represent the index in a loop.

## Class Definitions
Constructors intended for use with new should have a capital first letter (UpperCamelCase).

A class definition must use the UpperCamelCase convention, regardless of whether it is intended to be used with new construction.

## Comments
Comments come before the code to which they refer, and should always be preceded by a blank line. Capitalize the first letter of the comment, and include a period at the end when writing full sentences. There must be a single space between the comment token (//) and the comment text.

## Equality
Strict equality checks (===) must be used in favor of abstract equality checks (==).
