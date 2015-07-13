To ensure consistency throughout the source code, keep these rules in mind as you are working:

- Never use short tags (`<?` or `<?=$var?>`), nor ASP-like tags; if a file is pure PHP code, omit the PHP closing tag at the end of the file (e.g. core files and controllers).
- Always add one space between operators (+, -, ++, --, ==, ===) and before curly braces.
- Keep fat arrows (`=>`) aligned inside `array()` language construct.
- Never use single quotes, except in:
  - Arrays indices: `$array['index']`;
  - HTML tags inside PHP strings: `$link = "<a href='http://github.com'>GitHub</a>";`.
- K&R style: curly braces appears...
  - ...on new line:
    - Classes;
    - Functions.
  - ...on the same line:
    - Conditionals (if, else, switch);
    - Loops (while, foreach, for).
  - Never omit curly braces on if/else statements, and always use "uncuddled" else (else keyword on new line).
- Casing:
  - UpperCamelCase:
    - Classes and methods: `class Test` and `public function MyMethod()`.
  - separate_by_underscores:
    - Variables: `$my_variable = false`.
  - UPPERCASE:
    - Constants: `define("SOME_VALUE", 1);`
  - lowerCamelCase:
    - JavaScript functions and variables (*.js files only).
- Always add the visibility of a property or a method (`public`, `protected` and `private`) and always explicitly declare public methods/properties.

Short example using some of these rules:

```php
class MyClass
{
    public function MyFunction($some_value)
    {
        if($some_value == true) {
            echo "Value is true";
        }
        else {
            echo "Value is false";
        }

        $other_value = array(
            "first_value"  => "Lorem ipsum",
            "second_value" => "Dolor sit",
            "third_value"  => "Amet consectetur"
        );

        return $other_value['second_value'];
    }
}
```