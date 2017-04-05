# **Ajax Request Restriction**

Ajax authentication usually refer to process where user is supplying credentials through JSON payload that is sent as a part of XMLHttpRequest.

At first we would be implementing the Ajax Request acceptance only by help of spring Security framework.

Following is the list of components that we'll implement:

1. AjaxLoginProcessingFilter
2. AjaxAuthenticationProvider
3. AjaxAwareAuthenticationSuccessHandler
4. AjaxAwareAuthenticationFailureHandler
5. RestAuthenticationEntryPoint
6. WebSecurityConfig

Before we get to the details of the implementation, let's look at the request/response authentication flow
**CURL:**
`curl -X POST -H "X-Requested-With: XMLHttpRequest" -H "Content-Type: application/json" -H "Cache-Control: no-cache" -d "{"""username""":"""rkamh@gmail.com""","""password""":"""test1234"""}" http://localhost:9966/api/auth/login`

**Ajax authentication response sample**
If client supplied credentials are valid, Authentication API will respond with the HTTP response including the following details:

HTTP status "200 OK"
Signed JWT Access and Refresh tokens are included in the response body
**JWT Access token **- used to authenticate against protected API resources. It must be set in X-Authorization header.

**JWT Refresh token** - used to acquire new Access Token. Token refresh is handled by the following API endpoint: /api/auth/token. Refresh token is long-lived token used to request new Access tokens. It's expiration time is greater than expiration time of Access token.

The Sample token can be decoded at **https://jwt.io/**. Decoded JWT Access token has three parts: Header, Claims and Signature

#**Classes Usage:**
**AjaxLoginProcessingFilter**
First step is to extend ### AbstractAuthenticationProcessingFilter in order to provide custom processing of Ajax authentication requests.

De-serialization and basic validation of the incoming JSON payload is done in the ###AjaxLoginProcessingFilter#attemptAuthentication method. Upon successful validation of the JSON payload authentication logic is delegated to ### AjaxAuthenticationProvider class.

In case of a successful authentication ### AjaxLoginProcessingFilter#successfulAuthentication method is invoked. 
In case of failure authentication ### AjaxLoginProcessingFilter#unsuccessfulAuthentication method is invoked