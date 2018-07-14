# The Expression Syntax

The Expr package uses a specific syntax. In this document, you can find all supported
syntaxes.

## Supported Literals

The package supports:

* **strings** - single and double quotes (e.g. `"hello"`, `'hello'`)
* **numbers** - e.g. `103`, `2.5`
* **arrays** - using JSON-like notation (e.g. `[1, 2]`)
* **maps** - using JSON-like notation (e.g. `{ foo: "bar" }`)
* **booleans** - `true` and `false`
* **nil** - `nil`

## Working with Structs

When passing structs or maps into an expression, you can use different syntaxes to
access properties.

Public properties on structs can be accessed by using the `.` syntax:

```go
foo := struct{ Foo string }{"Bar"}
data := map[string]interface{}{
    "var": foo,
}

result, err := expr.Eval("var.Foo", data)
fmt.Print(result)
```

This will print out `bar`.

## Working with Functions

You can also use pass functions in the expression

```go
sub := map[string]interface{}{
    "Upper": func(in string) string {
        return strings.ToUpper(in)
    },
}
data := map[string]interface{}{
    "var": sub,
    "hi": func() string {
        return "hello"
    },
}

result, err := expr.Eval("var.Upper(hi())", data)
```

This _result_ variable will be set to `HELLO`.


Working with Arrays
-------------------

If you pass an array into an expression, use the `[]` syntax to access values:

```go
data := map[string]interface{}{
    "array": []int{0, 1, 42},
}

result, err := expr.Eval("array[2]", data)
```

This _result_ variable will be set to `42`.

## Supported Operators

The package comes with a lot of operators:

### Arithmetic Operators

* `+` (addition)
* `-` (subtraction)
* `*` (multiplication)
* `/` (division)
* `%` (modulus)
* `**` (pow)

For example:

```go
data := map[string]interface{}{
    "life": 10,
    "universe": 10,
    "everything", 22,
}

result, err := expr.Eval("life + universe + everything", data)
```

This _result_ variable will be set to `42`.

> Note what result will be `float64` as all binary operators what works with number cast to `float64` automatically. 

### Bitwise Operators

* `&` (and)
* `|` (or)
* `^` (xor)

### Comparison Operators

* `==` (equal)
* `!=` (not equal)
* `<` (less than)
* `>` (greater than)
* `<=` (less than or equal to)
* `>=` (greater than or equal to)
* ``matches`` (regex match)

To test if a string does *not* match a regex, use the logical `not` operator in combination with the `matches` operator:

```
not ("foo" matches "bar")
```

You must use parenthesis because the unary operator `not` has precedence over the binary operator `matches`.

### Logical Operators

* `not` or `!`
* `and` or `&&`
* `or` or `||`

For example:

```go
data := map[string]interface{}{
    "life": 10,
    "universe": 10,
    "everything", 22,
}

result, err := expr.Eval("life < universe or life < everything", data)
```

This _result_ variable will be set to `true`.

### String Operators

* `~` (concatenation)

```go
data := map[string]interface{}{
    "firstName": "Arthur",
    "lastName": "Dent",
}

result, err := expr.Eval("firstName ~ ' ' ~ lastName", data)
```

This _result_ variable will be set to `Arthur Dent`.

### Array Operators

* `in` (contain)
* `not in` (does not contain)

```go
struct User {
    Group []string
}

user := User{
    Group: []string{"human_resources"},
}

data := map[string]interface{}{
    "user": user,
}

result, err := expr.Eval(`user.Group in ["human_resources", "marketing"]`, data)
```

This _result_ variable will be set to `true`.

## Numeric Operators

* `..` (range)

For example::

    class User
    {
        public $age;
    }

    $user = new User();
    $user->age = 34;

    $expressionLanguage->evaluate(
        'user.age in 18..45',
        array(
            'user' => $user,
        )
    );

```go
struct User {
    Age float64
}

user := User{
    Age: 34,
}

data := map[string]interface{}{
    "user": user,
}

result, err := expr.Eval(`user.Age in 18..45`, data)
```

This will evaluate to `true`, because `user.Age` is in the range from `18` to `45`.

### Ternary Operators

* `foo ? 'yes' : 'no'`
* `foo ?: 'no'` (equal to `foo ? foo : 'no'`)