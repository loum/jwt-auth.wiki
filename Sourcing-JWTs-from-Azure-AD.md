[Azure AD](https://azure.microsoft.com/en-us/documentation/articles/active-directory-whatis/) is one of many cloud based directory and identity management service available that can provide JWTs to access system resources.

Don't worry too much about Azure AD.  In this particular scenario, we will simply leverage the [OAuth 2.0 Client Credentials Grant](http://tools.ietf.org/html/rfc6749#section-4.4) a client’s credentials are used to authenticate a request for an access token.

**Note:** This grant should only be allowed to be used by trusted clients.[Azure AD](https://azure.microsoft.com/en-us/documentation/articles/active-directory-whatis/)

# Preliminaries
First, you will need to have access to an Azure AD tenant.  Every Azure subscription has an associated Azure Active Directory tenant.  If you don't already have an Azure subscription, you can get a free subscription by signing up at [https://azure.microsoft.com](https://azure.microsoft.com)

Log into the Azure Management portal with your user account and [register a new web server app.](https://msdn.microsoft.com/office/office365/HowTo/add-common-consent-manually#bk_RegisterServerApp).  You will also need to generate an app secret so clients can authenticate with your server app (also detailed in link above). 

**Note:** The app secret is only displayed once and does not persist across Azure AD sessions.  Make sure you record it.

Each app that is registered in Azure AD received a Client ID.  The Client ID and app secret will be used to generate the JWT.