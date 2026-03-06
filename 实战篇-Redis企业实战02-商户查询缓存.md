# Redis企业实战-缓存

**缓存就是数据交换的缓冲区，存储数据的临时地方，读写性能高**

缓存作用：

- **降低后端负载**
- **提高读写效率，降低响应时间**

缓存成本：

- **数据一致性成本**
- **代码维护成本**
- **运维成本**

缓存作用模型：

![76851025819](实战篇-Redis企业实战02-商户查询缓存.assets/1768510258196.png)



实战：

![76851043848](实战篇-Redis企业实战02-商户查询缓存.assets/1768510438484.png)

```
@Override
public Result queryById(Long id) {
    // 构建Redis缓存key，格式：cache:shop:{id}
    String key = "cache:shop:" + id;
    
    // 1. 从redis查询商铺缓存
    String shopJson = stringRedisTemplate.opsForValue().get(key);
    
    // 2. 判断缓存是否存在（不为null且不为空字符串）
    if (StrUtil.isNotBlank(shopJson)) {
        // 3. 缓存存在，将JSON字符串转换为Shop对象
        Shop shop = JSONUtil.toBean(shopJson, Shop.class);
        return Result.ok(shop); // 直接返回缓存数据，避免访问数据库
    }
    
    // 4. 缓存不存在，根据id查询数据库
    Shop shop = getById(id);
    
    // 5. 数据库也不存在该商铺，返回错误信息
    if (shop == null) {
        return Result.fail("店铺不存在！");
    }
    
    // 6. 数据库存在，将查询结果写入redis缓存（供下次使用）
    stringRedisTemplate.opsForValue().set(key, JSONUtil.toJsonStr(shop));
    
    // 7. 返回查询结果
    return Result.ok(shop);
}
```

## 缓存更新策略

| 策略         | 内存淘汰                                                     | 过期淘汰                                                     | 主动更新                                     |
| ------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------------------------- |
| **说明**     | 不用自己维护，利用Redis的内存淘汰机制，当内存不足时自动淘汰部分数据。下次查询时更新缓存。 | 给缓存数据添加TTL时间，到期后自动删除缓存。下次查询时更新缓存。 | 编写业务逻辑，在修改数据库的同时，更新缓存。 |
| **一致性**   | 差                                                           | 一般                                                         | 好                                           |
| **维护成本** | 无                                                           | 低                                                           | 高                                           |

业务场景：

**低一致性需求：使用内存淘汰机制**

**高一致性需求：主动更新，并以超时剔除作为兜底方案**

### 主动更新策略

Cache Aside：由缓存的调用者，在更新数据库的同时更新缓存



**操作数据库和缓存三个问题**：

一、删除缓存还是更新缓存

更新缓存：每次更新数据库都更新缓存，无效操作多

删除缓存：更新数据库时让缓存失效，查询时再更新缓存   （√）



二、保证缓存与数据库的操作同时成功或失败

**单体系统**，将缓存与数据库操作放在一个事务

**分布式系统**，利用TCC等分布式事务方案



三、先操作缓存还是先操作数据库？

先删除缓存，再操作数据库

先操作数据库，再删除缓存（ √ ）

## 缓存穿透

**缓存穿透**是**指客户端请求的数据在缓存中和数据库中都不存在**，这样缓存永远不会胜生效，这些请求都会打到数据库

常见解决方案两种:

- **缓存空对象（推荐 ）：**

利：实现简单，维护方便

弊：额外的内存消耗 ， 可能造成短期的不一致

- **布隆过滤**

利：内存占用少，没用多余key

弊：实现复杂，存在误判可能

![76851302196](实战篇-Redis企业实战02-商户查询缓存.assets/1768513021966.png)

---

缓存穿透产生的原因

- 用户请求的数据在缓存和数据库都不存在，不断发起请求给数据带来巨大压力

缓存穿透的解决方案 

- 缓存null值
- 布隆过滤
- 增强id的复杂度，避免被猜测id规律
- 做好数据的基础格式校验
- 加强用户权限校验
- 做好热点参数的限流

---

## 缓存雪崩

**缓存雪崩是指同一段大量的缓存key同时失效或者Redis服务宕机，导致大量数据到达数据库，带来巨大压力**

解决缓存雪崩方案：

- **给不同的Key的TTL添加随机值**
- **利用Redis集群提高服务的可用性**
- **给缓存业务添加降级限流策略**
- **给业务添加多级缓存**

## 缓存击穿

**缓存击穿**问题也叫热点Key问题，就是一个被**高并发访问**并且**缓存重建业务较复杂**的key突然失效，无数的请求访问会在瞬间给数据库嗲来巨大的**冲击**

解决缓存击穿方案：

- **互斥锁**
- **逻辑过期**

![76851532389](实战篇-Redis企业实战02-商户查询缓存.assets/1768515323891.png)

| 解决方案     | 优点                                              | 缺点                                          |
| ------------ | ------------------------------------------------- | --------------------------------------------- |
| **互斥锁**   | 1. 没有额外的内存消耗2. 保证数据一致性3. 实现简单 | 1. 线程需要等待，性能受影响2. 可能有死锁风险  |
| **逻辑过期** | 1. 线程无需等待，性能较好                         | 1. 不保证强一致性2. 有额外内存消耗3. 实现复杂 |

## 缓存工具封装

```
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.Data;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Component;
import org.springframework.util.StringUtils;

import java.io.IOException;
import java.time.LocalDateTime;
import java.util.concurrent.TimeUnit;
import java.util.function.Function;

/**
 * Redis缓存工具类
 * 封装常用缓存操作，解决缓存穿透、缓存击穿等问题
 */
@Slf4j
@Component
public class RedisCacheUtil {

    private final StringRedisTemplate stringRedisTemplate;
    private final ObjectMapper objectMapper;

    public RedisCacheUtil(StringRedisTemplate stringRedisTemplate, ObjectMapper objectMapper) {
        this.stringRedisTemplate = stringRedisTemplate;
        this.objectMapper = objectMapper;
    }

    // ==================== 内部数据结构定义 ====================

    /**
     * 逻辑过期数据包装类
     * 用于方法2和方法4的逻辑过期实现
     */
    @Data
    private static class RedisData<T> {
        private T data;               // 实际存储的数据
        private LocalDateTime expireTime; // 逻辑过期时间
    }

    // ==================== 公共方法 ====================

    /**
     * 方法1：将任意Java对象序列化为json并存储在string类型的key中，并且可以设置TTL过期时间
     *
     * @param key      缓存键
     * @param value    要缓存的对象
     * @param timeout  过期时间
     * @param unit     时间单位
     * @param <T>      对象类型
     */
    public <T> void setWithTTL(String key, T value, long timeout, TimeUnit unit) {
        try {
            // 将对象序列化为JSON字符串
            String json = objectMapper.writeValueAsString(value);
            
            // 存储到Redis并设置过期时间
            stringRedisTemplate.opsForValue().set(key, json, timeout, unit);
            
            log.debug("设置缓存成功，key: {}, timeout: {} {}", key, timeout, unit);
        } catch (JsonProcessingException e) {
            log.error("对象序列化失败，key: {}, value: {}", key, value, e);
            throw new RuntimeException("缓存设置失败", e);
        }
    }

    /**
     * 方法2：将任意Java对象序列化为json并存储在string类型的key中，并且可以设置逻辑过期时间
     * 用于处理缓存击穿问题（热点key重建）
     *
     * @param key         缓存键
     * @param value       要缓存的对象
     * @param expireTime  逻辑过期时间（LocalDateTime）
     * @param <T>         对象类型
     */
    public <T> void setWithLogicExpire(String key, T value, LocalDateTime expireTime) {
        try {
            // 创建逻辑过期数据包装对象
            RedisData<T> redisData = new RedisData<>();
            redisData.setData(value);
            redisData.setExpireTime(expireTime);
            
            // 序列化整个包装对象
            String json = objectMapper.writeValueAsString(redisData);
            
            // 存储到Redis（不设置TTL，永不过期）
            stringRedisTemplate.opsForValue().set(key, json);
            
            log.debug("设置逻辑过期缓存成功，key: {}, expireTime: {}", key, expireTime);
        } catch (JsonProcessingException e) {
            log.error("逻辑过期缓存设置失败，key: {}, value: {}", key, value, e);
            throw new RuntimeException("逻辑过期缓存设置失败", e);
        }
    }

    /**
     * 方法3：根据指定的key查询缓存，并反序列化为指定类型
     * 利用缓存空值的方式解决缓存穿透问题
     *
     * @param key       缓存键
     * @param type      返回值类型
     * @param dbFallback 缓存未命中时的数据库查询函数（用于缓存重建）
     * @param timeout   空值缓存过期时间
     * @param unit      时间单位
     * @param <T>       返回值类型
     * @param <R>       数据库查询结果类型
     * @return          缓存数据或数据库查询结果
     */
    public <T, R> T getWithCacheNull(String key, Class<T> type, 
                                     Function<String, R> dbFallback,
                                     long timeout, TimeUnit unit) {
        // 1. 从Redis查询缓存
        String json = stringRedisTemplate.opsForValue().get(key);
        
        // 2. 判断缓存是否存在
        if (StringUtils.hasText(json)) {
            // 3. 缓存存在，判断是否是空值（解决缓存穿透）
            if ("".equals(json)) {
                // 空值缓存，直接返回null（表示数据库中没有该数据）
                log.debug("命中空值缓存，key: {}", key);
                return null;
            }
            
            // 4. 缓存命中，反序列化并返回
            try {
                T value = objectMapper.readValue(json, type);
                log.debug("缓存命中，key: {}", key);
                return value;
            } catch (IOException e) {
                log.error("缓存反序列化失败，key: {}, json: {}", key, json, e);
                // 反序列化失败，删除异常缓存
                stringRedisTemplate.delete(key);
            }
        }
        
        // 5. 缓存未命中，查询数据库
        log.debug("缓存未命中，查询数据库，key: {}", key);
        R dbResult = dbFallback.apply(key);
        
        // 6. 数据库查询结果处理
        if (dbResult == null) {
            // 数据库不存在该数据，缓存空值（解决缓存穿透）
            stringRedisTemplate.opsForValue().set(key, "", timeout, unit);
            log.debug("数据库无数据，设置空值缓存，key: {}, timeout: {} {}", key, timeout, unit);
            return null;
        }
        
        // 7. 数据库有数据，写入缓存
        try {
            String valueJson = objectMapper.writeValueAsString(dbResult);
            stringRedisTemplate.opsForValue().set(key, valueJson, timeout, unit);
            log.debug("数据库查询成功，设置缓存，key: {}, timeout: {} {}", key, timeout, unit);
            
            // 强制类型转换（这里假设T和R是同一类型）
            return (T) dbResult;
        } catch (JsonProcessingException e) {
            log.error("数据库结果序列化失败，key: {}, value: {}", key, dbResult, e);
            // 直接返回数据库结果，不缓存
            return (T) dbResult;
        }
    }

    /**
     * 方法4：根据指定的key查询缓存，并反序列化为指定类型
     * 需要利用逻辑过期解决缓存击穿问题（热点key重建）
     *
     * @param key         缓存键
     * @param type        返回值类型
     * @param dbFallback  缓存重建函数（当缓存过期时调用）
     * @param lockTimeout 分布式锁超时时间
     * @param unit        时间单位
     * @param <T>         返回值类型
     * @return            缓存数据
     */
    public <T> T getWithLogicExpire(String key, Class<T> type, 
                                    Function<String, T> dbFallback,
                                    long lockTimeout, TimeUnit unit) {
        // 1. 从Redis查询缓存
        String json = stringRedisTemplate.opsForValue().get(key);
        
        // 2. 判断缓存是否存在
        if (!StringUtils.hasText(json)) {
            // 缓存不存在，直接查询数据库（首次访问或缓存被清理）
            log.debug("缓存不存在，直接查询数据库，key: {}", key);
            return dbFallback.apply(key);
        }
        
        try {
            // 3. 反序列化为逻辑过期包装对象
            RedisData<T> redisData = objectMapper.readValue(json, 
                objectMapper.getTypeFactory().constructParametricType(RedisData.class, type));
            
            T data = redisData.getData();
            LocalDateTime expireTime = redisData.getExpireTime();
            
            // 4. 判断是否逻辑过期
            if (expireTime.isAfter(LocalDateTime.now())) {
                // 未过期，直接返回数据
                log.debug("缓存未逻辑过期，直接返回，key: {}", key);
                return data;
            }
            
            // 5. 已逻辑过期，尝试获取锁进行缓存重建
            String lockKey = "lock:" + key;
            boolean isLock = tryLock(lockKey, lockTimeout, unit);
            
            if (isLock) {
                try {
                    log.debug("获取锁成功，异步重建缓存，key: {}", key);
                    // 开启独立线程进行缓存重建（避免阻塞当前请求）
                    new Thread(() -> {
                        try {
                            // 查询数据库获取最新数据
                            T newData = dbFallback.apply(key);
                            
                            // 设置新的逻辑过期时间（例如：当前时间 + 30分钟）
                            LocalDateTime newExpireTime = LocalDateTime.now().plusMinutes(30);
                            
                            // 更新缓存
                            setWithLogicExpire(key, newData, newExpireTime);
                            log.debug("缓存重建完成，key: {}", key);
                        } catch (Exception e) {
                            log.error("缓存重建失败，key: {}", key, e);
                        }
                    }).start();
                } finally {
                    // 释放锁
                    unlock(lockKey);
                }
            } else {
                log.debug("获取锁失败，返回旧数据，key: {}", key);
            }
            
            // 6. 返回旧数据（保证可用性）
            return data;
            
        } catch (IOException e) {
            log.error("逻辑过期缓存反序列化失败，key: {}, json: {}", key, json, e);
            // 缓存数据异常，直接查询数据库
            return dbFallback.apply(key);
        }
    }

    // ==================== 分布式锁辅助方法 ====================

    /**
     * 尝试获取分布式锁
     */
    private boolean tryLock(String key, long timeout, TimeUnit unit) {
        String threadId = Thread.currentThread().getId() + "";
        // 使用SETNX实现分布式锁
        Boolean success = stringRedisTemplate.opsForValue()
                .setIfAbsent(key, threadId, timeout, unit);
        return Boolean.TRUE.equals(success);
    }

    /**
     * 释放分布式锁
     */
    private void unlock(String key) {
        stringRedisTemplate.delete(key);
    }

    // ==================== 快捷方法 ====================

    /**
     * 快速设置缓存（默认30分钟过期）
     */
    public <T> void set(String key, T value) {
        setWithTTL(key, value, 30, TimeUnit.MINUTES);
    }

    /**
     * 快速查询缓存（使用默认空值缓存策略）
     */
    public <T, R> T get(String key, Class<T> type, Function<String, R> dbFallback) {
        return getWithCacheNull(key, type, dbFallback, 5, TimeUnit.MINUTES);
    }
}
```

使用示范：

```
@Service
public class ShopService {
    
    @Autowired
    private RedisCacheUtil cacheUtil;
    
    /**
     * 示例1：普通缓存设置与查询
     */
    public Shop getShopById(Long id) {
        String key = "cache:shop:" + id;
        
        // 使用缓存空值策略查询
        return cacheUtil.getWithCacheNull(
            key, 
            Shop.class,
            k -> {
                // 数据库查询逻辑
                return shopMapper.selectById(id);
            },
            30, TimeUnit.MINUTES
        );
    }
    
    /**
     * 示例2：热点数据使用逻辑过期
     */
    public Shop getHotShop(Long id) {
        String key = "cache:hot:shop:" + id;
        
        // 使用逻辑过期策略查询
        return cacheUtil.getWithLogicExpire(
            key,
            Shop.class,
            k -> {
                // 数据库查询逻辑
                return shopMapper.selectById(id);
            },
            10, TimeUnit.SECONDS
        );
    }
}
```

## 全局ID生成器

是一种分布式系统下用来生成全局唯一ID的工具

问题：当用户抢购会生成订单并保存到表中，而订单表如果使用数据库自增ID就会存在问题

- **id的规律性太明显**
- **受表单数据量的限制**

为了增加ID安全性，我们不用直接使用Redis自增的数值，而是拼接其它信息：

![76853097646](实战篇-Redis企业实战02-商户查询缓存.assets/1768530976468.png)

## 超卖问题-乐观锁

超卖问题是典型的**多线程安全问题**，针对这一问题的**常见解决方案就是加锁**

- **悲观锁：**

认为线程安全问题一定会发生，因此在操作数据之前先获取锁，确保线程串行执行

例如Synchronized、Lock都属于悲观锁

- **乐观锁：**

认为线程安全问题不一定会发生，因此不加锁，只在更新数据时去判断有没有其他线程对数据做修改

1、如果没有修改则认为安全，自己才更新数据

2、如果已经被其他线程修改说明发生了安全问题，此时可以重试或异常

-----

## 分布式锁

满足分布式系统或集群模式下多线程可见并且互斥的锁

特征：

- 多线程可见
- 高并发可用
- 互斥
- 高性能
- 安全性

实现：分布式锁的核心是实现多进程之间互斥，常见三种实现方式：

| 对比项               | MySQL                                     | Redis                     | Zookeeper                          |
| -------------------- | ----------------------------------------- | ------------------------- | ---------------------------------- |
| **互斥实现**         | 利用MySQL本身的互斥锁机制（如行锁、表锁） | 利用`setnx`这样的互斥命令 | 利用节点的唯一性和有序性实现互斥   |
| **高可用性**         | 依赖MySQL主从复制和集群                   | 依赖Redis哨兵或集群模式   | 依赖ZooKeeper集群（基于Paxos协议） |
| **性能表现**         | 好                                        | 好                        | 一般                               |
| **安全性（锁释放）** | 断开连接，自动释放锁                      | 利用锁超时时间，到期释放  | 临时节点，断开连接自动释放         |

### Redis分布式锁的实现

需两个基本方法

**1、获取锁**

互斥：确保只能有一个线程获取锁

非阻塞：尝试一次，成功返回true，失败返回false

**2、释放锁**

手动释放

超时释放：获取锁时添加一个超时时间（防止Redis宕机出现死锁）

### 分布式锁误删

- <u>**加入锁标识**</u>
- **<u>加入lua脚本，确保原子性导致误删</u>**

![76853866844](实战篇-Redis企业实战02-商户查询缓存.assets/1768538668442.png)

特性：

- **利用set nx满足互斥性**
- **利用set ex保证故障时锁依然能释放，避免死锁，提高安全性**
- **利用Redis集群保证高可用和高并发特性**

### Redisson分布式锁

Redisson是一个基于Redis实现的**Java内存数据网格框架**。它不仅提供一系列分布式java常用对象，还提供许多分布式服务，其中就包括各种分布式锁的实现

**基于setnx实现的分布式锁存在以下问题：**

1. <u>不可重入</u>：同一个线程无法多次获取同一把锁
2. <u>不可重试</u>：获取锁只尝试一次就返回false，没有重试机制
3. <u>超时释放</u>：虽然可以避免死锁，但如果业务耗时长，也会导致锁释放，存在安全隐患
4. <u>主从一致性</u>：主从同步存在延迟，当主节点宕机时，如果从节点并未同步主节点中的锁数据，则会出现锁失效的问题

**Redisson分布锁原理：**

- <u>可重入</u>:利用hash结构记录线程id和重入次数
- <u>可重试</u>：利用信号量和PubSub功能实现等待、唤醒、获取锁失败的重试机制
- <u>超时续约</u>：利用watchDog，每隔一段时间（relesseTime=释放时间/3）重置超时时间

---

**Redisson入门**：

1、引入依赖

2、配置Redisson客户端

```
@Configuration
public class RedisConfig {
    @Bean
    public RedissonClient redissonClient() {
        // 配置类
        Config config = new Config();
        // 添加redis地址，这里添加了单点的地址，也可以使用config.useClusterServers()添加集群地址
        config.useSingleServer()
              .setAddress("redis://192.168.150.101:6379")
              .setPassword("123321");
        // 创建客户端
        return Redisson.create(config);
    }
}
```

3、使用Redissson的分布式锁

```
@Resource
private RedissonClient redissonClient;

@Test
void testRedisson() throws InterruptedException {
    // 获取锁（可重入），指定锁的名称
    RLock lock = redissonClient.getLock("anyLock");
    // 尝试获取锁，参数分别是：获取锁的最大等待时间（期间会重试），锁自动释放时间，时间单位
    boolean isLock = lock.tryLock(1, 10, TimeUnit.SECONDS);
    // 判断是否获取成功
    if(isLock) {
        try {
            System.out.println("执行业务");
        } finally {
            // 释放锁
            lock.unlock();
        }
    }
}
```

----

**Redisson可重入锁原理：**

![76854089779](实战篇-Redis企业实战02-商户查询缓存.assets/1768540897790.png)

-----

**释放锁的lua脚本：**

![76854104086](实战篇-Redis企业实战02-商户查询缓存.assets/1768541040863.png)

----

锁重试和watchDog机制

**获取锁流程：**![76854282415](实战篇-Redis企业实战02-商户查询缓存.assets/1768542824150.png)



**释放锁流程：**

![76854309673](实战篇-Redis企业实战02-商户查询缓存.assets/1768543096736.png)

#### watchDog看门狗

WatchDog是Redisson分布式锁中的一个**自动续期机制**，用于**防止业务执行时间超过锁的释放时间**而导致锁提前释放的问题

| 场景               | 推荐方式     | 原因                   |
| ------------------ | ------------ | ---------------------- |
| 短任务，时间可预估 | 指定超时时间 | 避免无意义的续期       |
| 长任务，时间不确定 | 启用WatchDog | 防止业务未完成锁已释放 |
| 定时任务           | 启用WatchDog | 应对可能的执行延迟     |
| 秒杀等高并发       | 指定较短超时 | 快速失败，避免死锁     |

**续期机制**：

- 锁默认过期时间：30秒
- 每隔10秒检查一次（**锁续期间隔** = 过期时间/3）
- 如果线程仍持有锁，则自动续期到30秒
- 直到业务执行完毕，手动释放锁

### Redis分布锁总结

| 类型                      | 原理                                                         | 缺陷                                |
| ------------------------- | ------------------------------------------------------------ | ----------------------------------- |
| **不可重入Redis分布式锁** | 1. 利用setnx的互斥性2. 利用ex避免死锁3. 释放锁时判断线程标示 | 1. 不可重入2. 无法重试3. 锁超时失效 |
| **可重入的Redis分布式锁** | 1. 利用hash结构，记录线程标示和重入次数2. 利用watchDog延续锁时间3. 利用信号量控制锁重试等待 | 1. Redis宕机引起锁失效问题          |
| **Redisson的multiLock**   | 多个独立的Redis节点，必须在所有节点都获取重入锁，才算获取锁成功 | 1. 运维成本高2. 实现复杂            |

## Redis消息队列

消息队列（**MQ**），字面意思就是存放消息的队列

最简单的消息队列模型包括3个角色：

- 消息队列：存储和管理消息，也被称为消息代理
- 生产者：发送消息到消息队列
- 消费者：从消息队列获取消息并处理消息

**Redis提供三种不同的方式来实现消息队列：**

- list：基于List结构模拟消息队列
- PubSub：基本的点对点消息模型
- Stream：比较完善的消息队列模型

| 特性             | List     | Pub/Sub  | Stream |
| ---------------- | -------- | -------- | ------ |
| **消息持久化**   | ✅ 支持   | ❌ 不支持 | ✅ 支持 |
| **消息堆积处理** | ✅ 支持   | ❌ 不支持 | ✅ 支持 |
| **消息确认机制** | ❌ 不支持 | ❌ 不支持 | ✅ 支持 |
| **消息回溯**     | ❌ 不支持 | ❌ 不支持 | ✅ 支持 |

---

### 基于list结构模拟消息队列：

Redis 的 `list` 虽然是双向链表，但直接使用 `RPOP` 会在队列为空时立即返回 `null`，无法实现阻塞等待。
若需要类似阻塞队列的效果，应改用 `BRPOP` 或 `BLPOP` 命令，它们在队列空时会阻塞连接直到有新消息到达。

**优点：**

- 利用Redis存储，不受限于JVM内存上限
- 利用Redis持久化机制，数据安全
- 满足消息有序性

**缺点：**

- 无法避免消息丢失
- 只支持但消费者

### 基于PubSub的消息队列

顾名思义，消费者可以订阅一个或多个channel，生产者向对应channel发送消息，所有订阅者都能收到相关消息

| 命令         | 语法                               | 功能描述                                                     |
| ------------ | ---------------------------------- | ------------------------------------------------------------ |
| **订阅**     | `SUBSCRIBE channel [channel ...]`  | 订阅一个或多个指定名称的频道。客户端将接收这些频道发布的消息。 |
| **发布**     | `PUBLISH channel message`          | 向一个指定频道发送消息。所有订阅了该频道的客户端都会收到此消息。 |
| **模式订阅** | `PSUBSCRIBE pattern [pattern ...]` | 订阅一个或多个模式。客户端将接收所有**与模式匹配的频道**发布的消息。例如 `PSUBSCRIBE news.*` 会订阅所有以 `news.` 开头的频道。 |
| **退订**     | `UNSUBSCRIBE [channel ...]`        | 退订一个或多个频道。如果不指定频道，则退订所有频道。         |
| **模式退订** | `PUNSUBSCRIBE [pattern ...]`       | 退订一个或多个模式。如果不指定模式，则退订所有模式订阅。     |

**优点：**

- 采用发布订阅模型，支持多生产、多消费

**缺点：**

- 不支持数据持久化
- 无法避免消息丢失
- 消息堆积有上限，超出数据丢失

----

### 基于Stream的消息队列

Stream是Redis5.0引入的一种新数据类型，可以实现一个功能完善的消息队列

```
XADD key [NOMKSTREAM] MAXLEN|MINID [=~] threshold [LIMIT count] ID field value [field value ...]
```



| 参数            | 是否可选 | 说明                                                         |
| --------------- | -------- | ------------------------------------------------------------ |
| **key**         | 必选     | Stream 队列的名称                                            |
| **NOMKSTREAM**  | 可选     | 如果队列不存在，**不**自动创建（默认会自动创建）             |
| **MAXLEN**      | 可选     | 设置队列最大长度（基于消息数量）                             |
| **MINID**       | 可选     | 设置队列最小 ID（基于 ID 清理旧消息）                        |
| **threshold**   | 条件必选 | 与 MAXLEN/MINID 配合使用，指定具体的长度或 ID 阈值           |
| **≈**           | 可选     | 使用近似清理（提高性能，可能不会精确到 threshold）           |
| **LIMIT count** | 可选     | 与 MAXLEN/MINID 配合，限制每次清理的消息数                   |
| **ID**          | 必选     | 消息的唯一 ID，`*` 表示由 Redis 自动生成，格式：`时间戳-递增数字`（如：`1644804662707-0`） |
| **field value** | 必选     | 消息内容，可包含多个键值对（称为 Entry）                     |

----

**读取消息有两种方式：**

1. xread
2. 消费者组

---

**XREAD：**

在业务开发中，可以循环调用xread阻塞方式来查询最新消息，从而实现持续监听队列效果

- 弊端——**可能会出现漏读**

优点：

- 消息可回溯
- 一个消息可以被多个消费者读取
- 可以阻塞读取

```
XREAD [COUNT count] [BLOCK milliseconds] STREAMS key [key ...] id [id ...]
```



| 参数                   | 是否可选 | 说明                                                         |
| ---------------------- | -------- | ------------------------------------------------------------ |
| **COUNT count**        | 可选     | 每次读取消息的最大数量（非必需，默认读取所有符合条件的消息） |
| **BLOCK milliseconds** | 可选     | 阻塞时长（毫秒）。0 表示无限阻塞，直到有消息到达             |
| **STREAMS**            | **必选** | 关键字，用于分隔选项参数和队列参数                           |
| **key [key ...]**      | 必选     | 一个或多个要读取的 Stream 队列名称                           |
| **id [id ...]**        | 必选     | 起始 ID 列表，与队列一一对应。只返回大于该 ID 的消息         |

---

**消费者组（Consumer Group）**：

- 是一种高级消息消费模式，它提供了比基础 `XREAD` 更可靠、更高效的消息处理机制，主要解决分布式环境下的消息消费问题。
- **将多个消费者划分到一个组中，监听同一个队列**

三大核心特点：

| 优势            | 关键机制                                                     | 解决的问题                                                   |
| --------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **1. 消息分流** | 组内的多个消费者**并行消费**同一 Stream 中的不同消息。       | **提高吞吐量**，避免单消费者瓶颈，加快整体处理速度。         |
| **2. 消息标示** | 消费者组内部维护一个 **last_delivered_id** 游标，记录最后一个已被分发的消息ID。 | **保证消息不丢失**，消费者宕机重启后，仍能从断点继续消费，确保 **at-least-once** 投递。 |
| **3. 消息确认** | 消息被消费者获取后，会进入 **pending-list（待处理列表）**，状态为 `pending`。消费者处理完成后必须发送 **XACK** 命令进行确认。 | **确保消息被成功处理**。只有被确认的消息才会从 `pending-list` 中移除。若消费者失败，未确认的消息可被重新分派给组内其他消费者。 |

---

**一、创建消费者组：**

```
XGROUP CREATE key groupName ID [MKSTREAM]
```



```
删除消费者组：
XGROUP DESTROY key groupName
添加消费者(或自动创建)：
XGROUP CREATECONSUMER key groupName consumerName  
删除消费者：
XGROUP DELCONSUMER key groupName consumerName
```

| 参数        | 说明                                                         |
| ----------- | ------------------------------------------------------------ |
| `key`       | Stream 队列的名称                                            |
| `groupName` | 要创建的消费者组名称                                         |
| `ID`        | **起始消息 ID**：• `$`：从**最新消息**开始消费（只消费之后的新消息）• `0`：从**第一个消息**开始消费（重放所有历史消息）• 或指定具体 ID：如 `1644804662707-0` |
| `MKSTREAM`  | （可选）如果队列不存在，**自动创建** Stream                  |

**二、从消费者组读取消息：**

```
XREADGROUP GROUP group consumer [COUNT count] [BLOCK milliseconds] [NOACK] STREAMS key [key ...] ID [ID ...]
```

| 参数                     | 是否可选 | 说明                                                         |
| ------------------------ | -------- | ------------------------------------------------------------ |
| **GROUP group consumer** | **必选** | `group`：消费者组名称`consumer`：消费者名称（不存在则自动创建） |
| **COUNT count**          | 可选     | 本次读取的最大消息数量                                       |
| **BLOCK milliseconds**   | 可选     | 阻塞等待时间（毫秒），0 表示无限阻塞                         |
| **NOACK**                | 可选     | 无需手动 ACK，消息获取后**自动确认**（慎用，丢失 ACK 机制）  |
| **STREAMS key**          | **必选** | 指定 Stream 队列名称（可多个）                               |
| **ID**                   | **必选** | 起始消息 ID，**关键参数**：• `>`：从下一个**未消费**的消息开始（常规用法）• `0`：从 pending-list 的第一个消息开始（重新处理未确认消息）• 具体 ID：从 pending-list 中指定 ID 的消息开始 |

stream类型消息队列的消费者组命令**特点**：

- **消息可回溯**
- **可以多消费者争抢消息，加快消费速度**
- **可以阻塞读取**
- **没有消息漏读风险**
- **有消息确认机制，保证消息至少被消费一次**

## Feed流

关注推送也叫feed流，直译为**投喂**，为用户提供“沉浸式”体验

-------

**Feed流有两种常见模式：**

- **Timeline**：不做内容筛选，简单按照内容发布时间排序，常用于好友或关注

优点：信息全面不会丢失，实现简单

缺点：信息噪音多，用户不一定感兴趣

实现方案：1、拉模式   2、推模式    3、推拉结合（读写混写）

推模式工作原理：用户发布动态时，推送给所有粉丝

| 对比项           | 拉模式   | 推模式            | 推拉结合              |
| ---------------- | -------- | ----------------- | --------------------- |
| **写比例**       | 低       | 高                | 中                    |
| **读比例**       | 高       | 低                | 中                    |
| **用户读取延迟** | 高       | 低                | 低                    |
| **实现难度**     | 复杂     | 简单              | 很复杂                |
| **使用场景**     | 很少使用 | 用户量少、没有大V | 过千万的用户量，有大V |

- **智能排序**：利用智能算法屏蔽掉违规、用户不感兴趣的内容，推送用户感兴趣信息

优点：投喂用户感兴趣信息

缺点：如果算法不精确，可能起反作用

## GEO数据结构

GEO代表**地理坐标**，Redis3.2加入对GEO的支持，**允许存储地理坐标信息**

SpringDataRedis的2.3.9版本不支持Redis6.2提供的GEOSEARCH命令因此需要修改POM文件

```
@Service
public class GeoService {
    
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
    
    /**
     * 添加地理位置
     */
    public void addLocation(String key, Point point, String member) {
        redisTemplate.opsForGeo().add(key, point, member);
    }
    
    /**
     * 批量添加位置
     */
    public void batchAddLocations(String key, Map<String, Point> locations) {
        List<RedisGeoCommands.GeoLocation<Object>> geoLocations = locations.entrySet()
            .stream()
            .map(entry -> new RedisGeoCommands.GeoLocation<>(entry.getKey(), entry.getValue()))
            .collect(Collectors.toList());
        
        redisTemplate.opsForGeo().add(key, geoLocations);
    }
    
    /**
     * 计算两个位置距离
     */
    public Distance getDistance(String key, String member1, String member2) {
        return redisTemplate.opsForGeo()
            .distance(key, member1, member2, RedisGeoCommands.DistanceUnit.KILOMETERS);
    }
    
    /**
     * 查找附近的人/地点
     */
    public List<GeoResult<RedisGeoCommands.GeoLocation<Object>>> findNearby(
            String key, String member, double radius) {
        
        // 创建距离对象
        Distance distance = new Distance(radius, RedisGeoCommands.DistanceUnit.KILOMETERS);
        
        // 设置搜索选项
        RedisGeoCommands.GeoRadiusCommandArgs args = RedisGeoCommands.GeoRadiusCommandArgs
            .newGeoRadiusArgs()
            .includeDistance()   // 包含距离
            .includeCoordinates() // 包含坐标
            .sortAscending()     // 按距离升序
            .limit(10);          // 限制数量
        
        // 执行搜索
        GeoResults<RedisGeoCommands.GeoLocation<Object>> results = 
            redisTemplate.opsForGeo()
                .radius(key, member, distance, args);
        
        return results != null ? results.getContent() : new ArrayList<>();
    }
    
    /**
     * 获取Geohash
     */
    public List<String> getGeoHash(String key, String... members) {
        return redisTemplate.opsForGeo().hash(key, members);
    }
}
```



| 命令               | 版本 | 功能说明                             | 参数示例                                                     |
| ------------------ | ---- | ------------------------------------ | ------------------------------------------------------------ |
| **GEOADD**         | 3.2+ | 添加地理空间信息（经度、纬度、成员） | `GEOADD city 116.405285 39.904989 "北京"`                    |
| **GEODIST**        | 3.2+ | 计算两个地理位置之间的距离           | `GEODIST city "北京" "上海" km`                              |
| **GEOHASH**        | 3.2+ | 返回位置成员的Geohash字符串          | `GEOHASH city "北京"`                                        |
| **GEOPOS**         | 3.2+ | 返回指定成员的坐标（经度、纬度）     | `GEOPOS city "北京"`                                         |
| **GEORADIUS**      | 3.2+ | 查找指定圆心半径内的成员（6.2+废弃） | `GEORADIUS city 116.40 39.90 100 km`                         |
| **GEOSEARCH**      | 6.2+ | 在范围内搜索成员（支持圆形/矩形）    | `GEOSEARCH city FROMLONLAT 116.40 39.90 BYRADIUS 100 km`     |
| **GEOSEARCHSTORE** | 6.2+ | 搜索并存储结果到指定key              | `GEOSEARCHSTORE dest city FROMLONLAT 116.40 39.90 BYRADIUS 100 km` |

## BitMap

**Redis中**利用String类型数据结构实现**BitMap**，因此最大上限是512M，转换为bit是2的32次方个bit位

| 命令            | 功能说明            | 时间复杂度 | 使用场景               |
| --------------- | ------------------- | ---------- | ---------------------- |
| **SETBIT**      | 向指定位置存入0或1  | O(1)       | 用户签到、标记状态     |
| **GETBIT**      | 获取指定位置的bit值 | O(1)       | 检查状态、验证存在     |
| **BITCOUNT**    | 统计值为1的bit数量  | O(N)       | 统计活跃用户、计数     |
| **BITFIELD**    | 操作指定位置的值    | O(1)       | 多状态存储、计数器     |
| **BITFIELD_RO** | 只读获取bit数组     | O(1)       | 批量读取状态           |
| **BITOP**       | 多个Bitmap位运算    | O(N)       | 用户关系分析、交集并集 |
| **BITPOS**      | 查找第一个0/1的位置 | O(N)       | 寻找空闲位置、首标记位 |

```
@Service
public class BitMapService {
    
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
    
    /**
     * 用户签到功能
     */
    public boolean signIn(Long userId) {
        String key = "user:sign:" + userId;
        int dayOfYear = LocalDate.now().getDayOfYear();
        
        // 设置签到标记（offset = dayOfYear - 1）
        return redisTemplate.opsForValue().setBit(key, dayOfYear - 1, true);
    }
    
    /**
     * 检查是否签到
     */
    public boolean hasSigned(Long userId, int dayOffset) {
        String key = "user:sign:" + userId;
        return Boolean.TRUE.equals(
            redisTemplate.opsForValue().getBit(key, dayOffset)
        );
    }
    
    /**
     * 统计连续签到天数
     */
    public int getContinuousSignDays(Long userId) {
        String key = "user:sign:" + userId;
        int today = LocalDate.now().getDayOfYear();
        int continuousDays = 0;
        
        // 从今天往前检查
        for (int i = 0; i < 7; i++) {  // 最多检查7天
            int offset = today - 1 - i;
            if (Boolean.TRUE.equals(redisTemplate.opsForValue().getBit(key, offset))) {
                continuousDays++;
            } else {
                break;
            }
        }
        return continuousDays;
    }
    
    /**
     * 统计活跃用户数（UV）
     */
    public long countActiveUsers(LocalDate date) {
        String key = "uv:" + date.toString();
        Long count = redisTemplate.execute(
            (RedisCallback<Long>) connection -> 
                connection.bitCount(key.getBytes())
        );
        return count != null ? count : 0;
    }
    
    /**
     * 使用BITFIELD实现多个计数器
     */
    public Map<String, Long> getMultipleCounters() {
        String key = "counters";
        
        // 使用BITFIELD_RO读取多个计数器
        List<Long> results = redisTemplate.execute(
            (RedisCallback<List<Long>>) connection -> 
                connection.bitFieldRo(
                    key.getBytes(),
                    BitFieldSubCommands.create()
                        .get(BitFieldSubCommands.BitFieldType.unsigned(16)).valueAt(0)   // 计数器1
                        .get(BitFieldSubCommands.BitFieldType.unsigned(16)).valueAt(16)  // 计数器2
                        .get(BitFieldSubCommands.BitFieldType.unsigned(16)).valueAt(32)  // 计数器3
                )
        );
        
        Map<String, Long> counters = new HashMap<>();
        if (results != null) {
            counters.put("counter1", results.get(0));
            counters.put("counter2", results.get(1));
            counters.put("counter3", results.get(2));
        }
        return counters;
    }
    
    /**
     * 用户关系分析：共同好友
     */
    public long countCommonFriends(Long user1, Long user2) {
        String key1 = "friends:" + user1;
        String key2 = "friends:" + user2;
        String destKey = "common:friends:" + user1 + ":" + user2;
        
        // 计算交集（共同好友）
        redisTemplate.execute((RedisCallback<Long>) connection -> 
            connection.bitOp(
                RedisStringCommands.BitOperation.AND,
                destKey.getBytes(),
                key1.getBytes(),
                key2.getBytes()
            )
        );
        
        // 统计数量
        Long count = redisTemplate.execute(
            (RedisCallback<Long>) connection -> 
                connection.bitCount(destKey.getBytes())
        );
        
        // 清理临时key
        redisTemplate.delete(destKey);
        
        return count != null ? count : 0;
    }
}
```

## UV统计-HyperLogLog

**HyperLogLog**简称**HLL**，是从Loglog算法派生的概率算法，用于确定非常大的集合的基数，而不需要存储其所有值

Redis中的HLL是基于String结构实现的，单个HLL的内存永远小于16kb，**内存占用低**，其代价是**测量结果是概率性**的，有小于0.81%误差，不过对于UV统计可以忽略

| 命令        | 功能                  | 时间复杂度 | 版本   |
| ----------- | --------------------- | ---------- | ------ |
| **PFADD**   | 添加元素到HyperLogLog | O(1)       | 2.8.9+ |
| **PFCOUNT** | 获取基数估算值        | O(1)/O(N)  | 2.8.9+ |
| **PFMERGE** | 合并多个HyperLogLog   | O(N)       | 2.8.9+ |

---

- **UV**：全称Unique Visitor，也叫**独立访访客量**，是指通过互联网访问、游览网页的自然人。一天内同一个用户多次访问该网站，只记录一次


- **PV**：全称Page View，也叫**页面访问量或点击量**，用户每次访问网站一个页面，记录一次PV，用户多次打开页面，则记录多次PV

