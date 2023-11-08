# Function definition
Functions are a fondamental part of the programming language.<br>
The basic template is the following:
```csharp
function <return type> <name>(<args...>)
  <code>
end
```
This is an example
```csharp
function string Fox()
  print("FOOOX")
  return "Fox"
end
```

## Define more return vars
```csharp
function <return type> <name>(<args...>) > var1, var2
  <code>
end
```
Example:
```csharp
function string Fox() > lol, lul
  return <lol value>, <lul value>
end
```
Complete example:
```cs
function string example() > name, surname
  name = "someting"
  surname = "something else"
  return
end

print(example().name) -> "something";

// BUT 
function string example() > name, surname
  name = "someting"
  return
end
// ERROR -> surname cannot be null

// SO 
function string example() > name, ?surname // or surname?
  name = "someting"
  return
end
// No error
```

## Anonymous functions
```csharp
<return type> <var name> => function(<args>)
  <code>
end
```
Example:
```csharp
string Fox => function()
  return "UwU"
end
```

## Type functions
You can also define specific function that are available for every type.<br>
This is the structure:
```csharp
<<type>>function <name>(<args>)
  <code>
end
```
Example:
```csharp
<string>function Bruh()
  return "bababa"
end
```
So a more complete example:
```csharp
string Fox = "Nuh uh"

<string>function Bruh()
  return Input.Replace("uh", "u");
end

Fox.Bruh() => Nu u
```