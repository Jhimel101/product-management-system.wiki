### Cake PHP Coding Standards


# CakePHP
CakePHP is an open-source web framework. Many long web services are likely to be using CakePHP. Since developers from CakePHP participate in PHP-FIG, the standards basically follow PSR-2. However, there are a few additional standards to be followed.

## ****Line Length****
In CakePHP coding standards, lines are recommended to be under 100 letters and are required to be under 120 letters.

## ****Ternary Operators****
We must not nest ternary operators.
Nesting ternary operators makes code hard to read. It becomes harder to understand what is evaluated first and what value is returned. We should use ‘if’ statements and write them more clearly.

`$variable = false;`
`if(isset($options['variable']) && isset($options['othervar']))
 {`
    `$variable = true;`
`}`

## ****Comparison****
For comparison, we should use strict comparison (===, !==) whenever possible.

``if ($value === null)
 {``
    ``// ...``
``}``

PHP supports not only strict comparison but also loose comparison (==, !=). Types are cast when loosely comparing primitive types. This behavior is useful in some ways but may result in returning unexpected true results.


 `$value = 0;`
 `if ($value == null)
 {`
     `// null becomes 0 when cast to int`
     `// The comparison returns true, so the body is executed`
 `}`
 `Also, we should have the check target of the comparison on the right.`
 `// not recommended（called Yoda notations, or Yoda conditions）`
 `if (null === $value) 
{`
     `// ...`
 `}`
 `// recommended`
 `if ($value === null)
 {`
     `// ...`
 `}`

***



## Variables
Variable names should be as descriptive as possible, but also as short as possible. Normal variables should start with a lowercase letter, and should be written in camelBack in case of multiple words. Variables containing objects should start with a capital letter, and in some way associate to the class the variable is an object of. Example:

`<?php`
`$user = 'John';`
`$users = array('John', 'Hans', 'Arne');`

`$Dispatcher = new Dispatcher();`

## Function Calls
Functions should be called without space between function’s name and starting bracket. There should be one space between every parameter of a function call:

<?php
$var = foo($bar, $bar2, $bar3);
As you can see above there should be one space on both sides of equals sign (=).

## Method definition
Parameters with a default value, should be placed last in function definition. Try to make your functions return something, at least true or false = so it can be determined whether the function call was successful: