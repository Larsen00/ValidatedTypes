# ValidatedTypes

An F# type provider that turns JSON Schema validation keywords into a validated F# type.

```fsharp
open ValidatedTypes.Provided

type Percent = Integer<"""{ "minimum": 0, "maximum": 100 }""">

Percent.create 42    // Ok 42
Percent.create 101   // Error ["Value 101 is greater than the maximum allowed value 100"]
```

Built for my master's thesis at DTU, as a first attempt at the runtime validation that
[RefinedJsonSchemaProvider](https://github.com/Larsen00/RefinedJsonSchemaProvider) now does itself.

## Types

Each type takes the keywords as a JSON string (`"{}"` for none) and has one member, `create`, which
evaluates to a `Result<'T, string list>` with every failing keyword. A keyword of the wrong type is
a compile error.

| Type | `'T` | Keywords |
|---|---|---|
| `Number` | `float` | `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf` |
| `Integer` | `int` | `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf` |
| `String` | `string` | `minLength`, `maxLength`, `pattern`, `format` |
| `List` | `obj list` | `minItems`, `maxItems`, `uniqueItems` |

```fsharp
type Email = String<"""{ "format": "email", "maxLength": 254 }""">
type Pair  = ValidatedTypes.Provided.List<"""{ "minItems": 2, "maxItems": 2, "uniqueItems": true }""">

Email.create "ada@example.com"   // Ok "ada@example.com"
Pair.create [ box 1; box 1 ]     // Error ["List contains duplicate items, but uniqueItems is set to true"]
```

- `List` needs its namespace, since a bare `List<...>` is F#'s own list.
- Supported formats: `email`, `hostname`, `ipv4`, `ipv6`, `uuid`, `uri`, `uri-reference`,
  `date-time`, `date`, `regex`. Other formats are accepted.
- A fractional `multipleOf` (e.g. 0.01) is unreliable, since it uses the float remainder.

## Build and test

Needs the [.NET SDK 10](https://dotnet.microsoft.com/download) and the .NET 8 runtime.

If `dotnet tool restore` says a file "came from another computer and might be blocked", unblock the
files as described [here](https://stackoverflow.com/questions/74633494/how-to-get-rid-of-dotnet-tool-restore-error-under-entity-framework-migrations)
and run it again.

The project has only been tested on Windows 11.

```
dotnet tool restore
dotnet build
dotnet test
```

To use it from another project, reference `src/ValidatedTypes.Runtime/ValidatedTypes.Runtime.fsproj`
and `src/ValidatedTypes.DesignTime/ValidatedTypes.DesignTime.fsproj`.

## License

[MIT](LICENSE) © 2026 Jonas Dahl Larsen.
