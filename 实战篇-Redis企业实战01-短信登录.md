## Redis企业实战-短信登录

### 基于Session登录校验

![76850857458](实战篇-Redis企业实战01-短信登录.assets/1768508574589.png)

Redis实现session登录：

![76850894865](实战篇-Redis企业实战01-短信登录.assets/1768508948650.png)![76850901586](实战篇-Redis企业实战01-短信登录.assets/1768509015868.png)

Redis代替session需要考虑的问题：

1、选择合适的数据结构

2、选择合适的key

3、选择合适的存储粒度

```
@Resource
private StringRedisTemplate stringRedisTemplate;

// 发送验证码方法
public Result sendCode(String phone, HttpSession session) {
    // 1.校验手机号格式
    if (RegexUtils.isPhoneInvalid(phone)) {
        // 2.如果不符合，返回错误信息
        return Result.fail("手机号格式错误！");
    }
    // 3.符合格式要求，生成6位随机数字验证码
    String code = RandomUtil.randomNumbers(6);

    // 4.保存验证码到Redis，设置2分钟过期时间
    // key格式: "login:code:" + phone
    stringRedisTemplate.opsForValue().set("login:code:" + phone, code, 2, TimeUnit.MINUTES);

    // 5.发送验证码（这里只打印日志，实际需要调用短信服务）
    log.debug("发送短信验证码成功，验证码：{}", code);
    
    // 6.返回成功结果
    return Result.ok();
}
```

![76850951919](实战篇-Redis企业实战01-短信登录.assets/1768509519193.png)

```
import com.hmdp.dto.UserDTO;
import com.hmdp.utils.UserHolder;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.servlet.HandlerInterceptor;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 * 登录拦截器优化实现
 * 采用三级拦截器结构处理用户认证和授权
 */
@Slf4j
public class LoginInterceptor implements HandlerInterceptor {
    
    /**
     * 第一级拦截器：刷新Token拦截器
     * 主要功能：刷新已登录用户的token有效期
     */
    public static class RefreshTokenInterceptor implements HandlerInterceptor {
        @Override
        public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
            // 1. 从请求头获取token
            String token = request.getHeader("authorization");
            if (token == null || token.isEmpty()) {
                // 没有token，直接放行到下一级拦截器
                return true;
            }
            
            // 2. 基于token查询Redis中的用户信息
            String userJson = stringRedisTemplate.opsForValue().get("login:token:" + token);
            if (userJson == null || userJson.isEmpty()) {
                // Redis中不存在用户，直接放行
                return true;
            }
            
            // 3. 将用户信息保存到ThreadLocal中
            UserDTO userDTO = JSON.parseObject(userJson, UserDTO.class);
            UserHolder.saveUser(userDTO);
            
            // 4. 刷新token有效期（续期）
            stringRedisTemplate.expire("login:token:" + token, 30, TimeUnit.MINUTES);
            
            // 5. 放行到下一级拦截器
            return true;
        }
        
        @Override
        public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {
            // 请求结束后清理ThreadLocal，防止内存泄漏
            UserHolder.removeUser();
        }
    }
    
    /**
     * 第二级拦截器：登录校验拦截器
     * 主要功能：校验用户是否已登录，拦截需要登录的路径
     */
    public static class LoginCheckInterceptor implements HandlerInterceptor {
        // 需要登录的路径模式
        private static final List<String> LOGIN_REQUIRED_PATHS = Arrays.asList(
            "/order/**",
            "/user/info/**",
            "/cart/**"
        );
        
        @Override
        public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
            // 1. 检查当前请求路径是否需要登录
            String requestURI = request.getRequestURI();
            boolean needLogin = LOGIN_REQUIRED_PATHS.stream()
                .anyMatch(pattern -> requestURI.matches(pattern.replace("**", ".*")));
            
            // 2. 如果不需要登录，直接放行
            if (!needLogin) {
                return true;
            }
            
            // 3. 从ThreadLocal查询用户信息
            UserDTO user = UserHolder.getUser();
            
            // 4. 判断用户是否存在
            if (user == null) {
                // 用户未登录，返回401状态码
                response.setStatus(401);
                response.getWriter().write("请先登录");
                return false;
            }
            
            // 5. 用户已登录，放行
            return true;
        }
    }
    
    /**
     * 第三级拦截器：用户状态验证拦截器
     * 主要功能：验证ThreadLocal中的用户状态（可选，用于更复杂的权限控制）
     */
    public static class UserStatusInterceptor implements HandlerInterceptor {
        @Override
        public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
            // 1. 从ThreadLocal获取用户
            UserDTO user = UserHolder.getUser();
            
            // 2. 如果ThreadLocal中没有用户，说明是公共接口，直接放行
            if (user == null) {
                return true;
            }
            
            // 3. 检查用户状态（例如：是否被封禁）
            if (user.getStatus() != 0) { // 假设0为正常状态
                response.setStatus(403);
                response.getWriter().write("账号状态异常");
                return false;
            }
            
            // 4. 用户状态正常，放行
            return true;
        }
    }
}

/**
 * ThreadLocal工具类：用于保存用户信息
 */
class UserHolder {
    private static final ThreadLocal<UserDTO> tl = new ThreadLocal<>();
    
    public static void saveUser(UserDTO user) {
        tl.set(user);
    }
    
    public static UserDTO getUser() {
        return tl.get();
    }
    
    public static void removeUser() {
        tl.remove();
    }
}

/**
 * 用户DTO类（简化版）
 */
class UserDTO {
    private Long id;
    private String nickname;
    private Integer status;
    
    // 构造器、getter、setter省略
}
```

```
@Configuration
public class MvcConfig implements WebMvcConfigurer {
    
    @Autowired
    private StringRedisTemplate stringRedisTemplate;
    
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        // 第一级：刷新Token拦截器（所有请求都经过）
        registry.addInterceptor(new RefreshTokenInterceptor(stringRedisTemplate))
                .addPathPatterns("/**")
                .order(0); // 优先级最高
        
        // 第二级：登录校验拦截器
        registry.addInterceptor(new LoginCheckInterceptor())
                .addPathPatterns("/order/**", "/user/info/**", "/cart/**")
                .order(1);
        
        // 第三级：用户状态验证拦截器（可选）
        registry.addInterceptor(new UserStatusInterceptor())
                .addPathPatterns("/**")
                .order(2); // 优先级最低
    }
}
```

