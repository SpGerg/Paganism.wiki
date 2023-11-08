# Var Definition
The syntax for var definition is the following:
```csharp
<type> <name> = <value>
```
Example:
```csharp
string Fox = "lol"
string Spgerg = "omegalul"
```
But we can also omit the type, if we do that the var won't be hard-typed.<br>
Correct:
```csharp
Fox = "magic"
Fox = 5
```
Wrong:
```csharp
string Fox = "magic"
Fox = 2
// ERROR: 2 is not a string!
```