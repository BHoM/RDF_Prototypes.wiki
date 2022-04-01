Because the BHoM Object Model is defined in C#, we map both BHoM types to RDF syntax and, when necessary, C# types.

# C# types

## Strings
A [C# string object](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-6.0) can be mapped to `xsd:string`.

## Numeric types

Integers in BHoM are limited to Int32 type, although no enforced restriction is applied.

We can have the following mapping:


| C# Numeric type | RDF |
| ----------- | ----------- |
| `int`, [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/system.int32)      | [`xsd:integer`](http://books.xmlschemata.org/relaxng/ch19-77175.html) |
| [`double`]()   | [`xsd:double`](http://books.xmlschemata.org/relaxng/ch19-77065.html) |

## Collections
### `List`s and `IEnumerable`s



