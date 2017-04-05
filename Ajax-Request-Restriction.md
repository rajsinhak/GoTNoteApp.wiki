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

First step is to extend _AbstractAuthenticationProcessingFilter_ in order to provide custom processing of Ajax authentication requests.

De-serialization and basic validation of the incoming JSON payload is done in the _AjaxLoginProcessingFilter#attemptAuthentication_ method. Upon successful validation of the JSON payload authentication logic is delegated to _AjaxAuthenticationProvider_ class.

In case of a successful authentication _AjaxLoginProcessingFilter#successfulAuthentication_ method is invoked. 
In case of failure authentication _AjaxLoginProcessingFilter#unsuccessfulAuthentication_ method is invoked

**AjaxAuthenticationProvider**

Responsibility of the _AjaxAuthenticationProvider_ class is to:

1. Verify user credentials against database, LDAP or some other system which holds the user data
2. If username and password do not match the record in the database authentication exception is thrown
3. Create UserContext and populate it with user data you need (in our case just username and user privileges)
4. Upon successful authentication delegate creation of JWT Token to _AjaxAwareAuthenticationSuccessHandler_

**AjaxAwareAuthenticationSuccessHandler** 

Implemented _AuthenticationSuccessHandler_ interface that is called when client has been successfully authenticated.

_AjaxAwareAuthenticationSuccessHandler_ class is our custom implementation of _AuthenticationSuccessHandler_ interface. Responsibility of this class is to add JSON payload containing JWT Access and Refresh tokens into the HTTP response body.

**AjaxAwareAuthenticationFailureHandler**

_AjaxAwareAuthenticationFailureHandler_ is invoked by _AjaxLoginProcessingFilter_ in case of authentication failures. You can design specific error messages based on exception type that have occurred during the authentication process