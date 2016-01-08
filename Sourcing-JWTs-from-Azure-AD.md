[Azure AD](https://azure.microsoft.com/en-us/documentation/articles/active-directory-whatis/) is one of many cloud based directory and identity management service available that can provide JWTs to access system resources.

Don't worry too much about Azure AD.  In this particular scenario, we will simply leverage the [OAuth 2.0 Client Credentials Grant](http://tools.ietf.org/html/rfc6749#section-4.4) a client’s credentials are used to authenticate a request for an access token.

**Note:** This grant should only be allowed to be used by trusted clients.[Azure AD](https://azure.microsoft.com/en-us/documentation/articles/active-directory-whatis/)

# Preliminaries
First, you will need to have access to an Azure AD tenant.  Every Azure subscription has an associated Azure Active Directory tenant.  If you don't already have an Azure subscription, you can get a free subscription by signing up at [https://azure.microsoft.com](https://azure.microsoft.com)

Log into the Azure Management portal with your user account and [register a new web server app.](https://msdn.microsoft.com/office/office365/HowTo/add-common-consent-manually#bk_RegisterServerApp).  You will also need to generate an app secret so clients can authenticate with your server app (also detailed in link above). 

**Note:** The app secret is only displayed once and does not persist across Azure AD sessions.  Make sure you record it.

Each app that is registered in Azure AD received a Client ID.  The Client ID and app secret will be used to generate the JWT.


    $ curl -X POST -d "username=<username>&password=<password>" http://<your_server_ip>:8000/api-azure-token-auth/
    {
        "scope": ["User.Read"],
        "token_type": "Bearer",
        "expires_at": 1452228498.2767015,
        "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsIng1dCI6Ik1uQ19WWmNBVGZNNXBPWWlKSE1iYTlnb0VLWSIsImtpZCI6Ik1uQ19WWmNBVGZNNXBPWWlKSE1iYTlnb0VLWSJ9.eyJhdWQiOiIwMDAwMDAwMi0wMDAwLTAwMDAtYzAwMC0wMDAwMDAwMDAwMDAiLCJpc3MiOiJodHRwczovL3N0cy53aW5kb3dzLm5ldC81ZmZiMzI0Zi1hYWNiLTQ4NDMtOTViNy02NWZiYzg5ZTY0NzUvIiwiaWF0IjoxNDUyMjI0NTk3LCJuYmYiOjE0NTIyMjQ1OTcsImV4cCI6MTQ1MjIyODQ5NywiYXBwaWQiOiI4ZTdlYTQ3MC1jYjBjLTRjNjUtYWIzZC1mOTFjZjAxYTg2ZDMiLCJhcHBpZGFjciI6IjEiLCJpZHAiOiJodHRwczovL3N0cy53aW5kb3dzLm5ldC81ZmZiMzI0Zi1hYWNiLTQ4NDMtOTViNy02NWZiYzg5ZTY0NzUvIiwib2lkIjoiZTEwZDc1NDQtNDZkMy00OGY3LTgxZmItNjc0MDJjZWE2OWUxIiwic3ViIjoiZTEwZDc1NDQtNDZkMy00OGY3LTgxZmItNjc0MDJjZWE2OWUxIiwidGlkIjoiNWZmYjMyNGYtYWFjYi00ODQzLTk1YjctNjVmYmM4OWU2NDc1IiwidmVyIjoiMS4wIn0.FhfrJQVaUrkxE3ePdV6dZRs9SEWNVybJmKtGiv7eH-VT3-m1W88EeAkKEfng-ZuNudOPPJ8CZtHkjXEszL2tRnCIuuHSxEYecQ83SvdiXF97DOwRWGRJ4E4AUy0ZE5-WgYSMwPdtsePc1mFkn_Lflc92DtsGSRq9D8tGAVdulnALEWdZoPvCbM4YsPMngq-WXeTuhdR0IaMZq2gtoAFAljTr7yDVHDecaxZeyaS6nrP6ED4EVkQlU5SQ7efs8tvT5dWOhnAZ87s6FylvpUBL_cHtALsnMqigEQ6P0LNND7nwf1-_VNkuNo6K8krNBNzr69wK8R3f9dfG_tCA48cHHQ",
        "not_before":"1452224597",
        "resource": "00000002-0000-0000-c000-000000000000",
        "expires_on": "1452228497",
        "expires_in": "3600"
    }