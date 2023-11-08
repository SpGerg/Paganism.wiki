# Var Types
Var can have one of these types, sometimes (like in function args or return type) you can join multiple types with the `|` char, like `string|int`
```diff
+ string
+ int
+ float
+ function
+ array/list
+ object/dictionary
+ null/void/none
```

## Mixed type
The `mixed` type is a type that includes every type except for `null`.<br>

## Null
To add the null type you can simply add the `?` char in the type, like `?string` or `string?`.<br><br>
`mixed?` will includes every type possible

## Type of anonymous functions
The type of anonymous function is `mixed?`