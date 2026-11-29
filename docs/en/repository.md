# Method-Name Queries

The vast majority of database operations in modern applications are actually simple queries: filtering by a few fields, ordering, counting, and testing existence, while genuinely complex analytical queries are only a small fraction. Writing DSL by hand for such high-frequency scenarios is somewhat tedious, so sqala provides **method-name queries**: deriving a query directly from the method name at compile time, with no DSL needed at all.

This capability is inspired by Spring Data JPA's derived query methods, but leverages Scala 3's type system to be **safer and more convenient**:

- **Compile-time validation**: the method name is parsed at compile time against the entity class metadata, so a misspelled field, an ambiguous name, or an unsupported operation is rejected directly by the compiler. JPA parses method names at runtime (when creating the repository proxy), so errors often surface only at startup or even at call time.
- **Fully type-safe**: argument types are inferred precisely from the condition order and column types (including `Option`), and the return type is fixed by the mode prefix, all checked at compile time without relying on reflection or runtime proxies.
- **Zero boilerplate**: no repository interface to define, no inheritance, no Spring container or proxy — just call it on the `db` you already have.
- **Injection-proof**: all values are passed through parameter binding and are never inlined into the SQL.
- **On-demand assembly**: passing `None` for an `Option` column automatically skips that condition, naturally supporting dynamic queries.

## Basic Usage

Call a method such as `fetchByAgeAndName` on `db`, and sqala parses the method name, matches it against the entity class metadata, and generates a type-safe filtered query; the method name itself never appears at runtime:

```scala
case class User(@primaryKey id: Int, name: String, age: Int)

// Returns List[User], generating WHERE age = 30 AND name = 'Dave'
val users: List[User] = db.fetchByAgeAndName[User](30, "Dave")
```

The type parameter is the entity class type, and the value arguments are passed in condition order (a single value for one condition, a tuple for multiple conditions).

## Mode Prefixes

The prefix of the method name determines the query mode and return type:

| Prefix | Return Type | Description |
|:----:|:-------:|:----:|
| `fetchBy` | `List[T]` | Query multiple rows |
| `findBy` | `Option[T]` | Query a single row (automatically adds a `LIMIT 1`-style optimization) |
| `countBy` | `Long` | Count rows |
| `existsBy` | `Boolean` | Test existence |
| `fetchDistinctBy` | `List[T]` | Deduplicate whole rows (generates `SELECT DISTINCT`) |

```scala
val user: Option[User] = db.findByName[User]("Dave")
val count: Long = db.countByAgeGreaterThan[User](18)
val exists: Boolean = db.existsByNameStartsWith[User]("D")
```

## Conditions and Operators

Multiple conditions are joined with `And`/`Or`, where `And` binds tighter than `Or` (matching SQL). A field name defaults to an equality comparison, and you can append an operator suffix:

| Suffix | Corresponding SQL | Argument |
|:----:|:------:|:----:|
| (none) | `=` | single value |
| `Not` | `<>` | single value |
| `GreaterThan` | `>` | single value |
| `GreaterThanEqual` | `>=` | single value |
| `LessThan` | `<` | single value |
| `LessThanEqual` | `<=` | single value |
| `Like` | `LIKE` | string |
| `NotLike` | `NOT LIKE` | string |
| `StartsWith` | `LIKE 'x%'` | string |
| `EndsWith` | `LIKE '%x'` | string |
| `In` | `IN` | `Seq` |
| `NotIn` | `NOT IN` | `Seq` |
| `Between` | `BETWEEN` | two values |
| `NotBetween` | `NOT BETWEEN` | two values |
| `IsNull` | `IS NULL` | none |
| `IsNotNull` | `IS NOT NULL` | none |

```scala
val adults: List[User] = db.fetchByAgeGreaterThanEqual[User](18)
val ranged: List[User] = db.fetchByAgeBetween[User](18, 30)
val named: List[User] = db.fetchByNameIn[User](List("Dave", "Ben"))
```

`Like`/`NotLike`/`StartsWith`/`EndsWith` apply only to `String` columns; `StartsWith`/`EndsWith` automatically append the `%` wildcard to the value. An empty collection passed to `In`/`NotIn` is optimized to `FALSE`/`TRUE` respectively.

## Ordering

The method name can append an `OrderBy` tail, with `Asc`/`Desc` per column to specify direction (`Asc` by default):

```scala
val users: List[User] = db.fetchByAgeGreaterThanOrderByAgeDescNameAsc[User](18)
```

## Nullable Fields and Empty Conditions

For a condition on an `Option` column, the argument is also an `Option`: passing `None` **skips that condition**, making it easy to assemble queries on demand:

```scala
case class Node(@primaryKey id: Int, parentId: Option[Int], name: String)

// When parentId is None, that condition is skipped and only name is filtered
val nodes: List[Node] = db.fetchByParentIdAndNameLike[Node](None, "%a%")
```

`IsNull`/`IsNotNull` take no argument. A method with no conditions at all (for example, ordering only) uses `(())` as its argument list:

```scala
val orphans: List[Node] = db.fetchByParentIdIsNull[Node](())
```

## Compile-Time Checks

The method name is parsed at compile time against the entity fields with longest-match and backtracking, so it is fully type-safe:

- A nonexistent field reports `Unknown column in repository method name.`;
- A name admitting two different parses reports `Ambiguous repository method name.`;
- An operation outside the whitelist (such as `deleteBy` or `countDistinctBy`) reports `Unsupported repository operation.`.

For complex needs that method-name queries cannot cover, you can still fall back to the [query DSL](./query.md) for full expressive power.