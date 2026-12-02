# JSON Operations

> The features on this page belong to the `sqala-static-ext` module. Add this module as a dependency and import the following:
>
> ```scala
> import sqala.static.dsl.*
> import sqala.static.ext.dsl.*
> ```


sqala supports the JSON operations of the SQL standard, but does not yet support operators such as `->` in PostgreSQL and MySQL. If you need them, see [custom expressions](./expr-custom.md).

## IS JSON

The `isJson` method checks whether a field is in valid JSON format:

```scala
val query =
    from(Post).filter(p => p.content.isJson)
```

More precise type-checking methods are also available: `isJsonObject` (`IS JSON OBJECT`), `isJsonArray` (`IS JSON ARRAY`), and `isJsonScalar` (`IS JSON SCALAR`, i.e., a string, number, boolean, or null). They are used the same way as `isJson`, and all require the receiver to be a string-typed expression.

## JSON

The `json` method converts a string-typed expression into a JSON expression:

```scala
val query =
    from(Post).map(p => json(p.content))
```

## JSON_VALUE

The `jsonValue` method extracts the expression corresponding to a JSON PATH and converts it to a string type, similar to PostgreSQL's `->>` operator. The operand must be a JSON-typed expression: a string column needs to be wrapped with `json` first (JSON-typed entity fields can be used directly):

```scala
val query =
    from(Post).map(p => jsonValue(json(p.content), "$.a"))
```

## JSON_QUERY

The `jsonQuery` method extracts the expression corresponding to a JSON PATH and converts it to a JSON type, similar to PostgreSQL's `->` operator. The operand must also be JSON-typed:

```scala
val query =
    from(Post).map(p => jsonQuery(json(p.content), "$.a"))
```

## JSON_EXISTS

The `jsonExists` method checks whether a JSON PATH exists. The operand must also be JSON-typed:

```scala
val query =
    from(Post).filter(p => jsonExists(json(p.content), "$.a"))
```

## JSON_OBJECT

`jsonObject` builds a JSON object. It takes **one** argument: multiple key-value pairs must be passed as a tuple:

```scala
val query =
    from(Post).map(p => jsonObject(("id" -> p.id, "title" -> p.title)))
```

## JSON_ARRAY

`jsonArray` builds a JSON array. It also takes a single argument; write multiple elements as a tuple:

```scala
val query =
    from(Post).map(p => jsonArray((p.id, p.title)))
```

## JSON_SERIALIZE

`jsonSerialize` serializes a JSON-typed expression back into a string, corresponding to SQL's `JSON_SERIALIZE`, and returns a nullable string expression:

```scala
val query =
    from(Post).map(p => jsonSerialize(json(p.content)))
```

## JSON_OBJECTAGG

`jsonObjectAgg` aggregates data into a JSON object:

```scala
val query =
    from(Post).map(p => jsonObjectAgg(p.id -> p.title))
```

## JSON_ARRAYAGG

`jsonArrayAgg` aggregates data into a JSON array and requires a sort expression, producing `JSON_ARRAYAGG(expr ORDER BY ...)`:

```scala
val query =
    from(Post).map(p => jsonArrayAgg(p.title, p.id.desc))
```

Like the aggregate argument, the sort expression goes through the aggregate legality checks; for example, it cannot contain window functions or reference ungrouped columns.

## RETURNING Type

`jsonValue` returns a string by default. To extract a value as another type, use `jsonValue[T]` with a type parameter, which generates a `RETURNING T` clause:

```scala
val query =
    from(Post).map(p => jsonValue[Int](json(p.content), "$.a"))
```

The return type is then inferred as `Option[Int]`.

## PASSING Arguments

`jsonValue`, `jsonQuery`, and `jsonExists` all support a `passing` argument that binds variables into the JSON PATH. Pass `expression -> "name"` (a tuple for multiple variables), and reference it in the PATH as `$name`:

```scala
val query =
    from(Post).filter(p => jsonExists(json(p.content), "$ ? (@.id == $x)", passing = (p.id -> "x")))
```

Variable values are passed through parameter binding and are never inlined into the SQL.

## ON EMPTY and ON ERROR Behavior

`jsonValue`, `jsonQuery`, and `jsonExists` support `onEmpty`/`onError` arguments that specify the behavior when the path yields no result or raises an error. The available constructors are:

| Constructor | Corresponding SQL |
|:----:|:------:|
| `unsetOnEmpty` / `unsetOnError` | Omit the clause (default) |
| `errorOnEmpty` / `errorOnError` | `ERROR ON EMPTY` / `ERROR ON ERROR` |
| `nullOnEmpty` / `nullOnError` | `NULL ON EMPTY` / `NULL ON ERROR` |
| `emptyObjectOnEmpty` / `emptyObjectOnError` | `EMPTY OBJECT ON EMPTY` / `EMPTY OBJECT ON ERROR` |
| `emptyArrayOnEmpty` / `emptyArrayOnError` | `EMPTY ARRAY ON EMPTY` / `EMPTY ARRAY ON ERROR` |
| `defaultOnEmpty(x)` / `defaultOnError(x)` | `DEFAULT x ON EMPTY` / `DEFAULT x ON ERROR` |
| `trueOnError` / `falseOnError` / `unknownOnError` | `TRUE` / `FALSE` / `UNKNOWN ON ERROR` |
| `emptyOnError` | `EMPTY ON ERROR` |

```scala
val query =
    from(Post).map(p => jsonValue(json(p.content), "$.a", onEmpty = nullOnEmpty, onError = defaultOnError("N/A")))
```

Each function accepts only its valid subset; anything beyond it is rejected at compile time:

- `jsonValue`: `onEmpty`/`onError` support only error/null/default;
- `jsonQuery`: `onEmpty`/`onError` support error/null/emptyObject/emptyArray/default;
- `jsonExists`: only `onError`, supporting error/true/false/unknown.

`defaultOnEmpty`/`defaultOnError` accept only a value expression, and the value is inlined as a literal (the SQL `DEFAULT` clause accepts only constants, not column references or bound parameters).

## WRAPPER and QUOTES

`jsonQuery` also supports `wrapper` (array wrapping) and `quotes` (quote handling) arguments:

```scala
val query =
    from(Post).map(p => jsonQuery(json(p.content), "$.a", wrapper = withArrayWrapper, quotes = omitQuotes))
```

`wrapper` options: `withWrapper`, `withArrayWrapper`, `withConditionalWrapper`, `withUnconditionalWrapper`, `withConditionalArrayWrapper`, `withUnconditionalArrayWrapper`, `withoutWrapper`, `withoutArrayWrapper`.

`quotes` options: `keepQuotes`, `omitQuotes`, `keepQuotesOnScalarString`, `omitQuotesOnScalarString`.

## Null Construction

`jsonObject`, `jsonArray`, `jsonObjectAgg`, and `jsonArrayAgg` support an `onNull` argument that specifies how a NULL member value is handled: `nullOnNull` (keep it as JSON null) or `absentOnNull` (omit the member). For `jsonArrayAgg`, `onNull` comes after the sort expression, for example `jsonArrayAgg(p.title, p.id.desc, onNull = absentOnNull)`:

```scala
val query =
    from(Post).map(p => jsonObject(("id" -> p.id, "title" -> p.title), onNull = absentOnNull))
```

## Compatibility

Tested support for JSON operations in the latest versions of major databases is as follows (MySQL does not support `IS JSON`):

| Database Type | JSON Operations |
|------------|-------------|
| PostgreSQL | ✅ |
| MySQL | ✅ |
| Oracle | ✅ |
