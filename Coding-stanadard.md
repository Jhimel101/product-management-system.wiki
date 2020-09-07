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

var a, b, c;
 
if ( myFunction() ) {
    // Expressions
} else if ( ( a && b ) || c ) {
    // Expressions
} else {
    // Expressions
}

