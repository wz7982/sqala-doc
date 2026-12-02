# JSON操作

> 本页功能属于 `sqala-static-ext` 模块，需要额外引入该模块，并导入：
>
> ```scala
> import sqala.static.dsl.*
> import sqala.static.ext.dsl.*
> ```


sqala支持SQL标准的JSON操作，但暂不支持PostgreSQL和MySQL的`->`等运算符；如有需求，请参考[自定义表达式](./expr-custom.md)。

## IS JSON

`isJson`方法用于判断字段是否为有效的JSON格式：

```scala
val query =
    from(Post).filter(p => p.content.isJson)
```

此外还有更精确的类型判断方法：`isJsonObject`（`IS JSON OBJECT`）、`isJsonArray`（`IS JSON ARRAY`）、`isJsonScalar`（`IS JSON SCALAR`，即字符串、数字、布尔或null），用法与`isJson`相同，均要求接收者为字符串类型表达式。

## JSON

`json`方法用于将字符串类型表达式转换为JSON表达式：

```scala
val query =
    from(Post).map(p => json(p.content))
```

## JSON_VALUE

`jsonValue`方法用于提取指定JSON PATH对应的表达式，并转为字符串类型，类似于PostgreSQL的`->>`运算符。操作数必须是JSON类型表达式：字符串列需要先用`json`方法转换（实体字段本身为JSON类型时可直接使用）：

```scala
val query =
    from(Post).map(p => jsonValue(json(p.content), "$.a"))
```

## JSON_QUERY

`jsonQuery`方法用于提取指定JSON PATH对应的表达式，并转为JSON类型，类似于PostgreSQL的`->`运算符。操作数同样要求JSON类型：

```scala
val query =
    from(Post).map(p => jsonQuery(json(p.content), "$.a"))
```

## JSON_EXISTS

`jsonExists`方法用于检测JSON PATH是否存在。操作数同样要求JSON类型：

```scala
val query =
    from(Post).filter(p => jsonExists(json(p.content), "$.a"))
```

## JSON_OBJECT

`jsonObject`用于构建一个JSON对象。它接收**一个**参数：多个键值对需要写成元组传入：

```scala
val query =
    from(Post).map(p => jsonObject(("id" -> p.id, "title" -> p.title)))
```

## JSON_ARRAY

`jsonArray`用于构建一个JSON数组。同样只接收一个参数，多个元素写成元组：

```scala
val query =
    from(Post).map(p => jsonArray((p.id, p.title)))
```

## JSON_SERIALIZE

`jsonSerialize`用于将JSON类型表达式序列化回字符串，对应SQL的`JSON_SERIALIZE`，返回可空的字符串表达式：

```scala
val query =
    from(Post).map(p => jsonSerialize(json(p.content)))
```

## JSON_OBJECTAGG

`jsonObjectAgg`用于将数据聚合成JSON对象：

```scala
val query =
    from(Post).map(p => jsonObjectAgg(p.id -> p.title))
```

## JSON_ARRAYAGG

`jsonArrayAgg`用于将数据聚合成JSON数组，并要求传入排序表达式，生成`JSON_ARRAYAGG(expr ORDER BY ...)`：

```scala
val query =
    from(Post).map(p => jsonArrayAgg(p.title, p.id.desc))
```

排序表达式和聚合参数一样，会经过聚合合法性校验，例如不能包含窗口函数，也不能引用未分组列。

## RETURNING 类型

`jsonValue`默认返回字符串。若要提取为其他类型，使用带类型参数的`jsonValue[T]`，生成`RETURNING T`子句：

```scala
val query =
    from(Post).map(p => jsonValue[Int](json(p.content), "$.a"))
```

返回类型随之推导为`Option[Int]`。

## PASSING 参数

`jsonValue`、`jsonQuery`、`jsonExists`都支持`passing`参数，向JSON PATH传入绑定变量。传入`表达式 -> "变量名"`（多个变量写成元组），PATH中即可用`$变量名`引用：

```scala
val query =
    from(Post).filter(p => jsonExists(json(p.content), "$ ? (@.id == $x)", passing = (p.id -> "x")))
```

变量值通过参数绑定传递，不会内联到SQL中。

## ON EMPTY 与 ON ERROR 行为

`jsonValue`、`jsonQuery`、`jsonExists`支持`onEmpty`/`onError`参数，指定路径无结果或出错时的行为。可用的构造子如下：

| 构造子 | 对应SQL |
|:----:|:------:|
| `unsetOnEmpty` / `unsetOnError` | 省略子句（默认） |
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

各函数只接受其合法子集，超出会在编译期拒绝：

- `jsonValue`：`onEmpty`/`onError`仅支持error/null/default；
- `jsonQuery`：`onEmpty`/`onError`支持error/null/emptyObject/emptyArray/default；
- `jsonExists`：仅`onError`，支持error/true/false/unknown。

`defaultOnEmpty`/`defaultOnError`只接受值表达式，且值会内联为字面量（SQL的`DEFAULT`子句只接受常量，不接受列引用或绑定参数）。

## WRAPPER 与 QUOTES

`jsonQuery`还支持`wrapper`（数组包裹）与`quotes`（引号处理）参数：

```scala
val query =
    from(Post).map(p => jsonQuery(json(p.content), "$.a", wrapper = withArrayWrapper, quotes = omitQuotes))
```

`wrapper`可选：`withWrapper`、`withArrayWrapper`、`withConditionalWrapper`、`withUnconditionalWrapper`、`withConditionalArrayWrapper`、`withUnconditionalArrayWrapper`、`withoutWrapper`、`withoutArrayWrapper`。

`quotes`可选：`keepQuotes`、`omitQuotes`、`keepQuotesOnScalarString`、`omitQuotesOnScalarString`。

## 空值构造

`jsonObject`、`jsonArray`、`jsonObjectAgg`、`jsonArrayAgg`支持`onNull`参数，指定成员值为NULL时的处理方式：`nullOnNull`（保留为JSON null）或`absentOnNull`（省略该成员）。`jsonArrayAgg`的`onNull`位于排序表达式之后，例如`jsonArrayAgg(p.title, p.id.desc, onNull = absentOnNull)`：

```scala
val query =
    from(Post).map(p => jsonObject(("id" -> p.id, "title" -> p.title), onNull = absentOnNull))
```

## 兼容性

经各主流数据库最新版本实测，JSON操作的支持情况如下（MySQL不支持`IS JSON`操作）：

| 数据库类型 | JSON 操作 |
|------------|-------------|
| PostgreSQL | ✅ |
| MySQL | ✅ |
| Oracle | ✅ |
