# Type functions
Every type, in this language, have a list of functions that can be used with the var.<br>
Example:
```cs
string Fox = "UWU"
Fox.<function>()
```

These functions will directly modify the content of the variable so no need to catch the return!

## Clone
If you don't want to modify the original variable you can use the `clone` keyword:
```
string Fox = "owo"
string Lul = clone Fox.Replace("o", "U")

print(Fox) // owo
print(Lul) // UwU
```