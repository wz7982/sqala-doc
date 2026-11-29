# JSON Tables

> The features on this page belong to the `sqala-static-ext` module, which requires an additional dependency. Import:
>
> ```scala
> import sqala.static.dsl.*
> import sqala.static.ext.dsl.*
> ```


`JSON_TABLE` is a relatively new SQL standard that flattens nested JSON data into relational tables a database can process. sqala supports JSON tables as well.

The `jsonTable` method creates a JSON table: its first parameter is the JSON data, the second is the base JSON PATH, and the third is the column definitions:

```scala
val query =
    from:
        jsonTable(
            """{"a": 1, "obj": {"b": "abc", "c": 2}}""",
            "$",
            columns(
                o = ordinalColumn,
                a = pathColumn[Int]("$.a"),
                n = nestedColumns("$.obj")(
                    b = pathColumn[String]("$.b"),
                    c = existsColumn("$.c")
                )
            )
        )
```

The column definitions support the following four kinds:

`ordinalColumn`, `pathColumn`, `existsColumn`, and `nestedColumns`.

The generated SQL is:

```sql
SELECT
    "t1"."c1" AS "c1",
    "t1"."c2" AS "c2",
    "t1"."c3" AS "c3",
    "t1"."c4" AS "c4"
FROM
    JSON_TABLE(
        '{"a": 1, "obj": {"b": "abc", "c": 2}}', '$' COLUMNS(
            "c1" FOR ORDINALITY,
            "c2" INTEGER PATH '$.a',
            NESTED PATH '$.obj' COLUMNS(
                "c3" VARCHAR PATH '$.b',
                "c4" BOOLEAN EXISTS PATH '$.c'
            )
        )
    ) AS "t1"
```

When generating the result type, sqala flattens the fields of `nestedColumns` into the outer level, so the final return type of the query is:

```scala
// The return type is List[(o: Int, a: Option[Int], b: Option[String], c: Option[Boolean])]
val result = db.fetch(query)
```

The `LATERAL` feature lets a JSON table take a field from the outer query as its JSON input source:

```scala
case class Entity(json: Json)

val query =
    from:
        Entity.crossJoinLateral(e =>
            jsonTable(
                e.json,
                "$",
                columns(
                    o = ordinalColumn,
                    a = pathColumn[Int]("$.a"),
                    n = nestedColumns("$.obj")(
                        b = pathColumn[String]("$.b"),
                        c = existsColumn("$.c")
                    )
                )
            )
        )
```

The generated SQL is:

```sql
SELECT
    "t1"."json" AS "c1",
    "t2"."c1" AS "c2",
    "t2"."c2" AS "c3",
    "t2"."c3" AS "c4",
    "t2"."c4" AS "c5"
FROM
    "entity" AS "t1"
    CROSS JOIN LATERAL JSON_TABLE(
        "t1"."json", '$' COLUMNS(
            "c1" FOR ORDINALITY,
            "c2" INTEGER PATH '$.a',
            NESTED PATH '$.obj' COLUMNS(
                "c3" VARCHAR PATH '$.b',
                "c4" BOOLEAN EXISTS PATH '$.c'
            )
        )
    ) AS "t2"
```

## Behavior Clauses and Path Aliases

`jsonTable` itself supports `passing` (bound variables, used as in [JSON Operations](./expr-json.md)), `onError` (error behavior), and `pathAlias` (an alias for the base path) arguments:

```scala
val query =
    from:
        jsonTable(
            """{"a": 1}""",
            "$",
            columns(a = pathColumn[Int]("$.a")),
            onError = emptyOnError,
            pathAlias = "root"
        )
```

`onError` for `jsonTable` supports only error/empty/emptyArray (that is, `errorOnError`/`emptyOnError`/`emptyArrayOnError`).

Each column kind also supports behavior clauses:

- `pathColumn[T]`: besides the path, accepts `format` (`formatJson` corresponds to `FORMAT JSON`), `wrapper`, `quotes` (same options as `jsonQuery`), `onEmpty`, and `onError` (same valid subset as `jsonQuery`);
- `existsColumn`: accepts `onError` (same valid subset as `jsonExists`, i.e. error/true/false/unknown);
- `nestedColumns`: accepts a second argument as a path alias, generating `NESTED PATH ... AS alias`.

```scala
val query =
    from:
        jsonTable(
            """{"obj": {"b": "abc", "c": 2}}""",
            "$",
            columns(
                a = pathColumn[String]("$.obj.b", onEmpty = nullOnEmpty, onError = errorOnError),
                n = nestedColumns("$.obj", "o")(
                    b = pathColumn[String]("$.b", wrapper = withArrayWrapper),
                    c = existsColumn("$.c", onError = falseOnError)
                )
            )
        )
```

Tested support for JSON tables in the latest versions of mainstream databases is as follows:

| Database | JSON_TABLE Support |
|--------|-----------------|
| PostgreSQL | ✅ |
| MySQL | ✅ |
| Oracle | ✅ |
