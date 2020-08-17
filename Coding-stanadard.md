### Cake PHP Coding Standards


About CakePHP
CakePHP is an open-source web framework. Many long web services are likely to be using CakePHP. Since developers from CakePHP participate in PHP-FIG, the standards basically follow PSR-2. However, there are a few additional standards to be followed.
Line Length
PSR-2 recommends lines to be under 120 characters, but this was not required. However, in CakePHP coding standards, lines are recommended to be under 100 letters and are required to be under 120 letters.
Ternary Operators
You must not nest ternary operators.
$variable = isset($options['variable']) ? isset($options['othervar']) ? true : false : false;
Nesting ternary operators makes your code hard to read. It becomes harder to understand what is evaluated first and what value is returned. You should use ‘if’ statements and write them more clearly.
$variable = false;
if(isset($options['variable']) && isset($options['othervar'])) {
    $variable = true;
}
Comparison
For comparison, you should use strict comparison (===, !==) whenever possible.
if ($value === null) {
    // ...
}
PHP supports not only strict comparison but also loose comparison (==, !=). Types are cast when loosely comparing primitive types. This behavior is useful in some ways but may result in returning unexpected true results.
$value = 0;
if ($value == null) {
    // null becomes 0 when cast to int
    // The comparison returns true, so the body is executed
}
Also, you should have the check target of the comparison on the right.
// not recommended（called Yoda notations, or Yoda conditions）
if (null === $value) {
    // ...
}
// recommended
if ($value === null) {
    // ...
}
Writing the check target on the left is called a Yoda notation. If the === was to be mistaken with =, $value = null doesn't result in an error, but null = $value does. Because of this, Yoda notations are said to reduce bugs. However, Yoda notations are not recommended in the CakePHP coding standard, especially when considering code legibility.