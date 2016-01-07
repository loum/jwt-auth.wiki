[Azure AD](https://azure.microsoft.com/en-us/documentation/articles/active-directory-whatis/) is one of many cloud based directory and identity management service available that can provide JWTs to access system resources.

Don't worry too much about Azure AD.  In this particular scenario, we will simply leverage the [OAuth 2.0 Client Credentials Grant](http://tools.ietf.org/html/rfc6749#section-4.4) a client’s credentials are used to authenticate a request for an access token.

**Note:** This grant should only be allowed to be used by trusted clients.[Azure AD](https://azure.microsoft.com/en-us/documentation/articles/active-directory-whatis/)