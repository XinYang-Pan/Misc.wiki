# Authentication
* session based
* token based
  * Authentication Info Only. i.e. Basic Authentication
  * Authentication Info and Other Info(userId etc). i.e. JWT Authentication
## points
* Nginx
* Spring Security
* OAuth
## compare
* session - userinfo in app server, JSESSIONID in COOKIE
* token - userinfo in cache server, X-AUTH-TOKEN should be in each request and response*
* JWT - userinfo in signed token, JWT should be in each request and response*
## OAuth2
* [The Simplest Guide To OAuth 2.0](https://medium.com/@darutk/the-simplest-guide-to-oauth-2-0-8c71bd9a15bb)
* [理解OAuth 2.0](http://www.ruanyifeng.com/blog/2014/05/oauth_2_0.html)
* [Simple Single Sign-On with Spring Security OAuth2](http://www.baeldung.com/sso-spring-security-oauth2)

`for response, at least when userinfo is changed, response should have the new token`
## Articles
* [How to Make a Stateless (Session-less) Authentication With Springauthenticatio](https://dzone.com/articles/how-to-make-a-stateless-session-less-authenticatio)
* [什么是 JWT -- JSON WEB TOKEN](http://www.jianshu.com/p/576dbf44b2ae)
* [wiki - JSON Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token)
* [Token based vs. Cookie based](https://auth0.com/blog/angularjs-authentication-with-cookies-vs-token/)
* [auth0](https://auth0.com/)