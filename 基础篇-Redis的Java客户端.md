# Redis的Java客户端

## Jedis

以Redis命令作为方法名称，学习成本低，简单实用。但J**edis实例是线程不安全的**，**多线程环境需要基于连接池使用**

```
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import redis.clients.jedis.Jedis;

public class JedisTest {
    private Jedis jedis;
    
    @BeforeEach
    void setUp() {
        // 1. 建立连接
        jedis = new Jedis("192.168.150.101", 6379);
        // 2. 设置密码
        jedis.auth("123321");
        // 3. 选择库
        jedis.select(0);
    }
    
    //String类型操作
    @Test
    void testString() {
        // 存入数据
        String result = jedis.set("name", "虎哥");
        System.out.println("result = " + result);
        
        // 获取数据
        String name = jedis.get("name");
        System.out.println("name = " + name);
    }
    
    //hash类型操作
    @Test
    void testHash() {
    // 插入hash数据
      jedis.hset("user:1", "name", "Jack");
      jedis.hset("user:1", "age", "21");
    
    // 获取
      Map<String, String> map = jedis.hgetAll("user:1");
      System.out.println(map);
    }
    
    @AfterEach
    void tearDown() {
        if (jedis != null) {
            jedis.close();
        }
    }
}
```

Jedis使用的基本步骤：

1、引入依赖

2、创建Jedis对象，建立连接

3、使用Jedis，方法名与Redis命令一致

4、释放资源

### Jedis连接池

Jedis本身是线程不安全的，频繁的创建和销毁连接会有性能损耗，因此推荐使用Jedis连接池代替Jidis直连方式

配置连接池：

```
import redis.clients.jedis.Jedis;
import redis.clients.jedis.JedisPool;
import redis.clients.jedis.JedisPoolConfig;

/**
 * Jedis连接工厂类
 * 用于创建和管理Jedis连接池
 */
public class JedisConnectionFactory {
    // 静态Jedis连接池实例
    private static final JedisPool jedisPool;

    // 静态代码块：在类加载时初始化连接池
    static {
        // 配置连接池参数
        JedisPoolConfig poolConfig = new JedisPoolConfig();
        // 设置最大连接数
        poolConfig.setMaxTotal(8);
        // 设置最大空闲连接数
        poolConfig.setMaxIdle(8);
        // 设置最大等待时间（毫秒）
        poolConfig.setMaxWaitMillis(1000);
        
        // 创建连接池对象
        // 参数：连接池配置、主机地址、端口、超时时间、密码
        jedisPool = new JedisPool(poolConfig, 
                                  "192.168.150.101",  // Redis服务器地址
                                  6379,               // Redis端口
                                  1000,               // 连接超时时间（毫秒）
                                  "123321");          // Redis密码
    }
    
    /**
     * 获取Jedis连接
     * @return Jedis连接实例
     */
    public static Jedis getJedis() {
        // 从连接池获取一个连接资源
        return jedisPool.getResource();
    }
}
```

```
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import redis.clients.jedis.Jedis;

public class JedisTest {
    private Jedis jedis;
    
    @BeforeEach
    void setUp() {
        // 1. 建立连接
        //jedis = new Jedis("192.168.150.101", 6379);
        jedis = JedisConnectionFactory.getJedis();
        // 2. 设置密码
        jedis.auth("123321");
        // 3. 选择库
        jedis.select(0);
    }
    
    //String类型操作
    @Test
    void testString() {
        // 存入数据
        String result = jedis.set("name", "虎哥");
        System.out.println("result = " + result);
        
        // 获取数据
        String name = jedis.get("name");
        System.out.println("name = " + name);
    }
    
    //hash类型操作
    @Test
    void testHash() {
    // 插入hash数据
      jedis.hset("user:1", "name", "Jack");
      jedis.hset("user:1", "age", "21");
    
    // 获取
      Map<String, String> map = jedis.hgetAll("user:1");
      System.out.println(map);
    }
    
    @AfterEach
    void tearDown() {
        if (jedis != null) {
            jedis.close();
        }
    }
}
```

## SpringDataRedis

SpringData是Spring中数据操作的模块，包含各种数据库的集成，其中Redis集成模块叫做SpringDataRedis

SpringDataRedis中提供了RedisTemplate工具类，其中封装Redis操作，并且将不同数据类型的操作API封装到不同类型中：

| API                         | 返回值类型      | 说明                  |
| --------------------------- | --------------- | --------------------- |
| redisTemplate.opsForValue() | ValueOperations | 操作String类型数据    |
| redisTemplate.opsForHash()  | HashOperations  | 操作Hash类型数据      |
| redisTemplate.opsForList()  | ListOperations  | 操作List类型数据      |
| redisTemplate.opsForSet()   | SetOperations   | 操作Set类型数据       |
| redisTemplate.opsForZSet()  | ZSetOperations  | 操作SortedSet类型数据 |
| redisTemplate               | -               | 通用的命令            |

SpringDataRdis的使用步骤

**1、引入依赖**

**2、在yml配置Redis信息**

**3、注入RedisTemplate**

### SpringDataRedis序列化方式

```
import org.springframework.context.annotation.Bean;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.RedisSerializer;
import java.net.UnknownHostException;

@Bean
public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory redisConnectionFactory) 
    throws UnknownHostException {
    // 创建RedisTemplate实例
    RedisTemplate<String, Object> redisTemplate = new RedisTemplate<>();
    // 设置连接工厂
    redisTemplate.setConnectionFactory(redisConnectionFactory);
    // 设置JSON序列化工具
    GenericJackson2JsonRedisSerializer jsonRedisSerializer = 
        new GenericJackson2JsonRedisSerializer();
    
    // key和hashKey采用String序列化
    redisTemplate.setKeySerializer(RedisSerializer.string());
    redisTemplate.setHashKeySerializer(RedisSerializer.string());
    
    // value和hashValue采用JSON序列化
    redisTemplate.setValueSerializer(jsonRedisSerializer);
    redisTemplate.setHashValueSerializer(jsonRedisSerializer);
    
    return redisTemplate;
}
```

```
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.data.redis.core.RedisTemplate;

@SpringBootTest
class RedisDemoApplicationTests {

    @Autowired
    private RedisTemplate<String, Object> redisTemplate;

    @Test
    void testString() {
        // 写入一条string数据
        redisTemplate.opsForValue().set("name", "虎哥");
        // 获取string数据
        Object name = redisTemplate.opsForValue().get("name");
        System.out.println("name = " + name);
    }
}
```

为了反序列化时知道对象的类型，JSON序列化器会将类的class类型写入json结果中，存入Redis，带来额外内存开销

### StringRedisTemplate

为了节省内存空间，并不会使用JSON序列化器来处理value，而是统一使用String序列化器，要求只存储String类型的key和value。当需要曾存储JAVA对象时，手动完成对象的序列化和反序列化

![76849932525](基础篇-Redis的Java客户端.assets/1768499325259.png)

Spring默认提供一个StringRedisTemplate类，它的key和value的序列化方式默认是String方式。**省去自定义RedisTemplate过程**

```
class RedisTest {

    @Autowired
    private StringRedisTemplate stringRedisTemplate;
    
    // JSON工具
    private static final ObjectMapper mapper = new ObjectMapper();
    
    @Test
    void testStringTemplate() throws JsonProcessingException {
        // 准备对象
        User user = new User("虎哥", 18);
        
        // 手动序列化
        String json = mapper.writeValueAsString(user);
        
        // 写入一条数据到redis
        stringRedisTemplate.opsForValue().set("user:200", json);
        
        // 读取数据
        String val = stringRedisTemplate.opsForValue().get("user:200");
        
        // 反序列化
        User user1 = mapper.readValue(val, User.class);
        System.out.println("user1 = " + user1);
    }
}
```

![76850002028](基础篇-Redis的Java客户端.assets/1768500020281.png)

