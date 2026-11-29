# 方法名查询

现代应用的绝大多数数据库操作其实是简单查询：按几个字段过滤、排序、计数、判断存在性，真正复杂的分析型查询只占少数。为这类高频场景手写DSL略显繁琐，sqala因此提供了**方法名查询**：直接从方法名在编译期派生查询，无需编写任何DSL。

这一能力借鉴了Spring Data JPA的派生查询方法（derived query methods），但借助Scala 3的类型系统做得**更安全、更方便**：

- **编译期校验**：方法名在编译期对照实体类元数据解析，字段拼错、名字歧义、不支持的操作都会直接编译报错。JPA的方法名解析发生在运行期（创建Repository代理时），错误往往延迟到启动甚至调用时才暴露。
- **完全类型安全**：参数类型按条件顺序与列类型（含`Option`）精确推导，返回类型由模式前缀确定，全部在编译期检查，不依赖反射或运行时代理。
- **零样板**：无需定义Repository接口、无需继承、无需Spring容器或代理，直接在已有的`db`上调用即可。
- **防注入**：所有值都通过参数绑定传递，绝不会内联到SQL中。
- **按需拼接**：`Option`列传入`None`时自动跳过对应条件，天然支持动态查询。

## 基本用法

在`db`上调用形如`fetchByAgeAndName`的方法，sqala会解析方法名、对照实体类元数据生成类型安全的过滤查询，方法名本身不会出现在运行时：

```scala
case class User(@primaryKey id: Int, name: String, age: Int)

// 返回List[User]，生成 WHERE age = 30 AND name = 'Alice'
val users: List[User] = db.fetchByAgeAndName[User](30, "Alice")
```

类型参数为实体类类型，值参数按条件顺序传入（单个条件传单个值，多个条件传元组）。

## 模式前缀

方法名的前缀决定查询模式与返回类型：

| 前缀 | 返回类型 | 说明 |
|:----:|:-------:|:----:|
| `fetchBy` | `List[T]` | 查询多条数据 |
| `findBy` | `Option[T]` | 查询单条数据（自动添加`LIMIT 1`类优化） |
| `countBy` | `Long` | 统计行数 |
| `existsBy` | `Boolean` | 判断存在性 |
| `fetchDistinctBy` | `List[T]` | 整行去重（生成`SELECT DISTINCT`） |

```scala
val user: Option[User] = db.findByName[User]("小黑")
val count: Long = db.countByAgeGreaterThan[User](18)
val exists: Boolean = db.existsByNameStartsWith[User]("小")
```

## 条件与运算符

多个条件用`And`/`Or`连接，`And`优先级高于`Or`（与SQL一致）。字段名后默认是相等比较，也可以追加运算符后缀：

| 后缀 | 对应SQL | 参数 |
|:----:|:------:|:----:|
| （无） | `=` | 单值 |
| `Not` | `<>` | 单值 |
| `GreaterThan` | `>` | 单值 |
| `GreaterThanEqual` | `>=` | 单值 |
| `LessThan` | `<` | 单值 |
| `LessThanEqual` | `<=` | 单值 |
| `Like` | `LIKE` | 字符串 |
| `NotLike` | `NOT LIKE` | 字符串 |
| `StartsWith` | `LIKE 'x%'` | 字符串 |
| `EndsWith` | `LIKE '%x'` | 字符串 |
| `In` | `IN` | `Seq` |
| `NotIn` | `NOT IN` | `Seq` |
| `Between` | `BETWEEN` | 两个值 |
| `NotBetween` | `NOT BETWEEN` | 两个值 |
| `IsNull` | `IS NULL` | 无 |
| `IsNotNull` | `IS NOT NULL` | 无 |

```scala
val adults: List[User] = db.fetchByAgeGreaterThanEqual[User](18)
val ranged: List[User] = db.fetchByAgeBetween[User](18, 30)
val named: List[User] = db.fetchByNameIn[User](List("小黑", "小白"))
```

`Like`/`NotLike`/`StartsWith`/`EndsWith`仅适用于`String`列；`StartsWith`/`EndsWith`会自动在值两侧补`%`通配符。`In`/`NotIn`传入空集合时分别优化为`FALSE`/`TRUE`。

## 排序

方法名可以追加`OrderBy`尾部，每列用`Asc`/`Desc`指定方向（默认`Asc`）：

```scala
val users: List[User] = db.fetchByAgeGreaterThanOrderByAgeDescNameAsc[User](18)
```

## 可空字段与空条件

对应`Option`列的条件，参数也是`Option`：传入`None`时**跳过该条件**，便于按需拼接查询：

```scala
case class Node(@primaryKey id: Int, parentId: Option[Int], name: String)

// parentId传None时跳过该条件，只按name过滤
val nodes: List[Node] = db.fetchByParentIdAndNameLike[Node](None, "%a%")
```

`IsNull`/`IsNotNull`不接收参数。没有任何条件的方法（如仅排序）使用`(())`作为参数列表：

```scala
val orphans: List[Node] = db.fetchByParentIdIsNull[Node](())
```

## 编译期检查

方法名在编译期对照实体字段做最长匹配与回溯解析，因此完全类型安全：

- 字段不存在会报`Unknown column in repository method name.`；
- 一个名字存在两种解析会报`Ambiguous repository method name.`；
- 白名单之外的操作（如`deleteBy`、`countDistinctBy`）会报`Unsupported repository operation.`。

对于方法名查询无法覆盖的复杂需求，仍可回到[查询DSL](./query.md)获得完整的表达能力。