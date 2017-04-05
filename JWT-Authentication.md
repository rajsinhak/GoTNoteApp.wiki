# **JWT Authentication**

Token based authentication schema's became immensely popular in recent times, as they provide important benefits when compared to sessions/cookies:

1. CORS
2. No need for CSRF protection
3. Better integration with mobile
4. Reduced load on authorization server
5. No need for distributed session store

JWT Authentication flow is very simple:

1. User obtains Refresh and Access tokens by providing credentials to the Authorization server
2. User sends Access token with each request to access protected API resource
3. Access token is signed and contains user identity (e.g. user id) and authorization claims.

Signed request to protected API resource
Following pattern should be used when sending access tokens: <header-name> Bearer <access_token>.
In our request for header name (<header-name>) we are using X-Authorization.

`curl -X GET -H "X-Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJya2FtaEBnbWFpbC5jb20iLCJpc3MiOiJnb3RwcmludC5jb20iLCJpYXQiOjE0OTEzMTAzMDEsImV4cCI6MTQ5MTMxMTIwMX0.cx14e6IiFdGq-LLoPTsgOXDQKxyuWIo3G1ZdR69Zjlbygx26PQelLv4F9XszGIRKpLp_Y17wa8iqT1AGo48dVg" -H "Cache-Control: no-cache" http://localhost:9966/api/user`

Let's see the implementation details. Following are components we need to implement JWT Authentication:

1. JwtTokenAuthenticationProcessingFilter
2. JwtAuthenticationProvider
3. SkipPathRequestMatcher
4. JwtHeaderTokenExtractor
5. BloomFilterTokenVerifier
6. WebSecurityConfig

**JwtTokenAuthenticationProcessingFilter**

JwtTokenAuthenticationProcessingFilter filter is applied to each API (/api/**) with exception of the refresh token endpoint (/api/auth/token) and login endpoint (/api/auth/login).

This filter has the following responsibilities:

Check for access token in X-Authorization header. If Access token is found in the header, delegate authentication to JwtAuthenticationProvider otherwise throw authentication exception
Invokes success or failure strategies based on the outcome of authentication process performed by JwtAuthenticationProvider
Please ensure that chain.doFilter(request, response) is invoked upon successful authentication. You want processing of the request to advance to the next filter, because very last one filter FilterSecurityInterceptor#doFilter is responsible to actually invoke method in your controller that is handling requested API resource.

**JwtHeaderTokenExtractor**

JwtHeaderTokenExtractor is very simple class used to extract Authorization token from header. You can extend TokenExtractor interface and provide your custom implementation to extract token from URL.

**JwtAuthenticationProvider**

JwtAuthenticationProvider has the following responsibilities:

1. Verify the access token's signature
2. Extract identity and authorization claims from Access token and use them to create UserContext
3. If Access token is malformed, expired or simply if token is not signed with the appropriate signing key Authentication exception will be thrown

**SkipPathRequestMatcher**

JwtTokenAuthenticationProcessingFilter filter is configured to skip following endpoints: /api/auth/login and /api/auth/token. This is achieved with SkipPathRequestMatcher implementation of RequestMatcher.

**WebSecurityConfig**

WebSecurityConfig class extends WebSecurityConfigurerAdapter to provide custom security configuration.

Following beans are configured and instantiated in this class:

1. **AjaxLoginProcessingFilter**
2. **JwtTokenAuthenticationProcessingFilter**
3. **AuthenticationManager**
4. **BCryptPasswordEncoder**

Also, inside WebSecurityConfig#configure(HttpSecurity http) method we'll configure patterns to define protected/unprotected API endpoints. Please note that we have disabled CSRF protection because we are not using Cookies.

**PasswordEncoderConfig**

BCrypt encoder that is in AjaxAuthenticationProvider.