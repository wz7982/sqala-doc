# CUD DSL

The [database interaction](./database.md) section introduced how to use entity objects to insert, update, and delete data. In addition to entity objects, sqala also supports building statements with a CUD DSL, to meet more flexible data processing needs.

The examples below are based on this entity:

```scala
import sqala.metadata.annotations.*
import sqala.static.dsl.*

@table(name = "department")
case class Department(@autoInc id: Int, name: String, managerId: Int)
```

Just like queries, statements built with the DSL are pure data structures and must be passed to `db.execute` for execution; `db.execute` returns the number of affected rows.

## Insert

```scala
val i1 = insert[Department](d => (d.managerId, d.name)).values((1, "IT"))

val affected: Int = db.execute(i1)
```

To insert multiple rows at once, pass a `List` of tuples to `values`:

```scala
val i2 = insert[Department](d => (d.managerId, d.name)).values(List((1, "IT"), (2, "Legal")))

db.execute(i2)
```

You can also insert from a subquery using `query` (INSERT ... SELECT):

```scala
val i3 = insert[Department](d => (d.managerId, d.name)).query(
    from(Department).map(d => (d.managerId, d.name))
)

db.execute(i3)
```

## Update

```scala
val u = update[Department].set(d => d.name := "IT").where(_.id == 1)

db.execute(u)
```

The right-hand side of `:=` accepts not only plain values but also other expressions:

```scala
val u = update[Department].set(d => d.managerId := d.managerId + 1).where(_.id == 1)
```

`set` can be called multiple times; the assignments from each call accumulate into the `SET` clause of the same SQL statement:

```scala
val u = update[Department].set(d => d.name := "IT").set(d => d.managerId := 3).where(_.id == 1)
```

## Delete

```scala
val d = delete[Department].where(_.id == 1)

db.execute(d)
```

## Insert or Update

The `db.save` method decides whether to insert or update based on the primary key. The entity must have a primary key and at least one updatable field besides it; otherwise an error is thrown at runtime. The SQL generated on major databases is:

| Database Type | Generated SQL |
|------------|----------|
| PostgreSQL | `INSERT INTO ... ON CONFLICT ... DO UPDATE SET` |
| MySQL | `INSERT INTO ... ON DUPLICATE KEY UPDATE` |
| Oracle | `MERGE INTO` |

## Building Statements from Entities

Besides the `insert`/`update`/`save` DSL, you can also build statements directly from entity objects without writing out each field. These three builders use the same logic as `db.insert`/`db.update`/`db.save` in [Database Interaction](./database.md); their products are likewise pure data structures that can be handed to `db.execute` or rendered offline with the `sql` method. They live in the `sqala.static.dsl.statement.dml` package and must be imported explicitly:

```scala
import sqala.static.dsl.statement.dml.{Insert, Update, Save}
```

`Insert.insertByEntities` builds an insert statement from a sequence of entities, automatically excluding auto-increment columns:

```scala
val i = Insert.insertByEntities(Seq(Department(0, "IT", 1), Department(0, "Legal", 2)))

db.execute(i)
```

`Update.updateByEntity` builds an update statement from a single entity: the primary key fields form the `WHERE` clause and the remaining fields form the `SET` assignments. The entity must have a primary key and at least one updatable field besides it. When `skipNone = true` is passed, fields whose value is `None` are skipped and excluded from the update:

```scala
val u = Update.updateByEntity(Department(1, "IT", 1))

val u2 = Update.updateByEntity(department, skipNone = true)
```

`Save.saveByEntity` builds an insert-or-update statement from a single entity, deciding conflict handling by primary key, with the same requirements as `db.save`:

```scala
val s = Save.saveByEntity(Department(1, "IT", 1))
```

## Generating SQL Text Offline

As with queries, all four statement builders (the products of `insert`/`update`/`delete`/`save`) provide a `sql` method that generates plain-text SQL without connecting to a database, which is convenient for debugging and logging:

```scala
val text: String = u.sql(dialect)
```
