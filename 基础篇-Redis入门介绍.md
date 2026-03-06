# 基础篇-Redis入门介绍

SQL:关系型数据库

NoSQL: 非关系型数据库

| 特性维度     | SQL (关系型数据库)                                       | NoSQL (非关系型数据库)                                       |
| ------------ | -------------------------------------------------------- | ------------------------------------------------------------ |
| **数据结构** | 结构化(Structured)，严格遵循预定义的模式(Schema)         | 非结构化/半结构化，灵活的模式或无模式(Schema-less)           |
| **数据关联** | 关联的(Relational)，通过外键支持丰富的表间关系           | 无关联的(Non-relational)，通常不支持或弱化表关联             |
| **查询方式** | 使用标准SQL语言进行查询                                  | 使用特定API或查询语言，无统一标准                            |
| **事务特性** | 遵循ACID原则（原子性、一致性、隔离性、持久性）           | 遵循BASE原则（基本可用、软状态、最终一致性）                 |
| **存储方式** | **主要存储在磁盘**，部分支持内存优化表                   | **多样化**：磁盘(如MongoDB)、内存(如Redis)、混合存储         |
| **扩展性**   | **垂直扩展为主**（增强单机性能）                         | **水平扩展为主**（增加服务器节点）                           |
| **典型代表** | MySQL, PostgreSQL, Oracle                                | MongoDB(文档型), Redis(键值/内存), Cassandra(列族), Elasticsearch(搜索) |
| **使用场景** | 1、数据结构固定 2、需要强一致性、复杂事务3）复杂关联查询 | 1、数据结构灵活多变 2、高并发读写需求3、海量数据存储与处理4、对最终一致性可接受 |

Redis诞生于2009年，远程词典服务器，基于内存的键值形NoSQL数据库

特征：

- **键值型，value支持多种不同数据结构**
- **单线程，每个命令具备原子性**（分情况）
- **低延迟，速度快（基于内存、IO多路复用、良好的编码）**
- **支持数据持久化**
- **支持主从集群、分片集群**
- **支持多语言客户端**

```
redis-cli -h[]  -p[]    
AUTH 123321

```

## Redis数据结构介绍

Redis是一个key-value的数据库，key一般为String类型，不过value的类型多种多样：

## Redis通用命令

```
help []   查询命令提示
keys *   查看符合模板的所有key  （损耗性能内存）
del：删除一个指定的key
exists：判断key是否存在
expire：给key设置有效期，到期自动删除
TTL：查看一个key的剩余有效期
```

## String类型

value是字符串，不过根据字符串的格式不同，又可以分3类

**String：普通字符串**

**int：整数类型，可以自增、自减操作**

**float：浮点类型、可以自增、自减操作**

不管哪种格式，底层都是**字节数组形式**存储，只不过**编码方式不**同，字符串类型最大空间不能超过512m

---

String常见命令：

```
set: 添加或修改已经存在的String类型的键值对
get：根据key获取String类型的value
mset：批量添加多个String类型的键值对
mget：根据多个key获取多个String类型的value
incr：让一个整型的key自增1
incrby：让一个整形的key自增并指定步长
incrbyfloat:让一个浮点类型的数字自增并指定步长
setnx:添加一个String类型键值对，前提是key不存在，否则不执行
setex：添加一个String类型的键值对，并且指定有效期

```

### Key的层级结构

Redis的key允许多个单词形成层级结构，多个单词用' : '隔开，如：

**项目名：业务名：类型：id**

## Hash类型

Hash类型，也叫散列，其value是一个无序字典，类似java中的HashMap结构

Hash结构可以将对象中的每个字段独立存储，可以针对单个字段做CRUD（增删改查）

![76849204049](基础篇-Redis入门介绍.assets/1768492040499.png)

Hash常见命令：

| 命令                 | 作用                                                         |
| -------------------- | ------------------------------------------------------------ |
| HSET key field value | 添加或者修改 hash 类型 key 的 field 的值                     |
| HGET key field       | 获取一个 hash 类型 key 的 field 的值                         |
| HMSET                | 批量添加多个 hash 类型 key 的 field 的值                     |
| HMGET                | 批量获取多个 hash 类型 key 的 field 的值                     |
| HGETALL              | 获取一个 hash 类型的 key 中的所有 field 和 value             |
| HKEYS                | 获取一个 hash 类型的 key 中的所有 field                      |
| HVALS                | 获取一个 hash 类型的 key 中的所有 value                      |
| HINCRBY              | 让一个 hash 类型 key 的字段值自增并指定步长                  |
| HSETNX               | 添加一个 hash 类型的 key 的 field 值，前提是这个 field 不存在，否则不执行 |

## List类型

Redis中List类型于Java中的LinkedList类似，可以看成**双向链表结构**，支持正向检索和反向检索

特征：

- **有序**
- **元素可以重复**
- **插入和删除快**
- **查询速度一般**

常用来存储一个有序数据，如朋友圈点赞列表、评论列表

List常见命令：

| 命令                  | 作用                                                         |
| --------------------- | ------------------------------------------------------------ |
| LPUSH key element ... | 向列表左侧插入一个或多个元素                                 |
| LPOP key              | 移除并返回列表左侧的第一个元素，没有则返回 nil               |
| RPUSH key element ... | 向列表右侧插入一个或多个元素                                 |
| RPOP key              | 移除并返回列表右侧的第一个元素                               |
| LRANGE key start end  | 返回一段角标范围内的所有元素                                 |
| BLPOP                 | 与 LPOP 类似，但在没有元素时等待指定时间，而不是直接返回 nil |
| BRPOP                 | 与 RPOP 类似，但在没有元素时等待指定时间，而不是直接返回 nil |

List栈：入口和出口在同一边

List队列：入口和出口在不同边

List阻塞队列：入口出口在不同边，出队时采用BLPOP和BRPOP

## Set类型

Redis的Set结构于java的HashSet类似，可以看做一个value为null的HashMap

特征：

- **无序**
- **元素不可重复**
- **查找快**
- **支持交集、并集、差集等功能**

Set常见命令:

| 命令                 | 作用                          |
| -------------------- | ----------------------------- |
| SADD key member ...  | 向 set 中添加一个或多个元素   |
| SREM key member ...  | 移除 set 中的指定元素         |
| SCARD key            | 返回 set 中元素的个数         |
| SISMEMBER key member | 判断一个元素是否存在于 set 中 |
| SMEMBERS key         | 获取 set 中的所有元素         |
| SINTER key1 key2 ... | 求 key1 与 key2 的交集        |
| SDIFF key1 key2 ...  | 求 key1 与 key2 的差集        |
| SUNION key1 key2 ... | 求 key1 和 key2 的并集        |

## SortedSet类型

Reids的SortedSet是一个**可排序的set集合**，每个元素都带有一个score属性，可以基于score属性对元素排序，底层是一个跳表（SkipList）加hash表

特征：

- **可排序**
- **元素不重复**
- **查询速度快**

常被用来实现排行榜功能

SortedSet常用命令：

| 命令                 | 作用                          |
| -------------------- | ----------------------------- |
| SADD key member ...  | 向 set 中添加一个或多个元素   |
| SREM key member ...  | 移除 set 中的指定元素         |
| SCARD key            | 返回 set 中元素的个数         |
| SISMEMBER key member | 判断一个元素是否存在于 set 中 |
| SMEMBERS key         | 获取 set 中的所有元素         |
| SINTER key1 key2 ... | 求 key1 与 key2 的交集        |
| SDIFF key1 key2 ...  | 求 key1 与 key2 的差集        |
| SUNION key1 key2 ... | 求 key1 和 key2 的并集        |

