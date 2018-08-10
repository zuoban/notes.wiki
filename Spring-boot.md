# Spring boot 

## HandlerMethodArgumentResolver 请求参数注入
1. 实现 `HandlerMethodArgumentResolver` 接口
```java
@Component
public class UserArgumentResolver implements HandlerMethodArgumentResolver {
    private final MiaoShaUserService userService;

    @Autowired
    public UserArgumentResolver(MiaoShaUserService userService) {
        this.userService = userService;
    }

    @Override
    public boolean supportsParameter(MethodParameter methodParameter) {
        return methodParameter.getParameterType() == MiaoshaUser.class;
    }

    @Override
    public Object resolveArgument(MethodParameter methodParameter, ModelAndViewContainer modelAndViewContainer, NativeWebRequest nativeWebRequest, WebDataBinderFactory webDataBinderFactory) throws Exception {
        HttpServletRequest request = nativeWebRequest.getNativeRequest(HttpServletRequest.class);
        HttpServletResponse response = nativeWebRequest.getNativeResponse(HttpServletResponse.class);
        String paramToken = request.getParameter(MiaoShaUserService.COOKIE_NAME_TOKEN);
        String cookieToken = CookieUtil.getCookieValue(request, MiaoShaUserService.COOKIE_NAME_TOKEN);
        String token = StringUtils.isEmpty(paramToken) ? cookieToken : paramToken;
        if (StringUtils.isEmpty(token)) {
            return null;
        }
        return userService.getByToken(response, token);
    }
}

```
2. 配置
```java
@Configuration
public class WebMvcConfig extends WebMvcConfigurationSupport {
    @Autowired
    private UserArgumentResolver userArgumentResolver;

    @Override
    protected void addArgumentResolvers(List<HandlerMethodArgumentResolver> argumentResolvers) {
        argumentResolvers.add(userArgumentResolver);
    }
}
```
3. 使用
```
@GetMapping("/to_list")
public String list(Model model, MiaoshaUser user) {
    model.addAttribute("user", user);
    return "goods_list";
}
```
