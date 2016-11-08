# OAuth Authorization w/ Mobile or Desktop
By default `OAuth1App` and `OAuth2App` use an embedded browser (`WebView` on Android, `UIWebView` on iOS, `WebView` on UWP) to complete the oauth workflow. To use a dedicated system browser see the section on [Dedicated Mobile Browsers](#advanced_dedicated_browser).
## <a name="oauth1_app"></a> OAuth1
When creating your app with the resource provider use localhost as the callback uri with an uncommon port number. For example `http://localhost:33533/twitter`

    public async Task MyAuthenticationMethod()
    {
        string consumerKey = "YOUR CONSUMER KEY";
        string consumerSecret = "YOUR CONSUMER SECRET";
        string callbackUri = "http://localhost:33533/twitter";
		
        OAuth1App<Twitter> oauth1 = new OAuth1App<Twitter>(
			consumerKey, 
			consumerSecret, 
			callbackUri);
			
        OAuth1Credentials credentials = await oauth1
			.GetCredentialsAsync()
			.ConfigureAwait(false);

        if (credentials.IsErrorResult)
        {
            //user declined permissions
        }
        else
        {
            //you've got valid credentials!!!
        }
    }

## <a name="oauth2_app"></a> OAuth2
When creating your app with the resource provider use localhost as the callback uri with an uncommon port number. For example `http://localhost:33533/facebook`

    public async Task MyAuthenticationMethod()
    {
        string clientId = "YOUR CLIENT ID";
        string callbackUri = "http://localhost:33533/facebook";
		
        OAuth2App<Facebook> oauth2 = new OAuth2App<Facebook>(
			clientId, 
			callbackUri);
		
        OAuth2Credentials credentials = await oauth2
			.GetCredentialsAsync()
			.ConfigureAwait(false);

        if (credentials.IsErrorResult)
        {
            //user declined permissions
        }
        else
        {
            //you've got valid credentials!!!
        }
    }

For subsequent requests of protected resource add scopes for each request type. For example:

    OAuth2Credentials credentials = await oauth
		.AddScope<FacebookFeed>()
		.AddScope<FacebookFriend>()
		.GetCredentialsAsync()
		.ConfigureAwait(false);

The 'code' workflow can also be used in the event a long lived access token is desired and the client secret can be embedded in the application (testing purposes, etc):

    public async Task MyAuthenticationMethod()
    {
        string clientId = "YOUR CLIENT ID";
        string clientSecret = "YOUR CLIENT SECRET";
        string callbackUri = "HTTP://YOURCALLBACKURI";
		
        OAuth2App<Facebook> oauth2 = new OAuth2App<Facebook>(
			clientId, 
			callbackUri);
		
        OAuth2Credentials credentials = await oauth2
			.GetCredentialsAsync(clientSecret)
			.ConfigureAwait(false);

        if (credentials.IsErrorResult)
        {
            //user declined permissions
        }
        else
        {
            //you've got valid credentials!!!
        }
    }

## <a name="oauth2_refresh"></a> OAuth2 Refresh Token
If the authentication provider has an access token that expires and provides a refresh token (see [list of OAuth2 providers](#oauth2_providers)), that refresh token can be exchanged for a new, valid access token:

    OAuth2Credentials googleCredentials = CREDENTIALS_I_GOT_EARLIER;

    if (googleCredentials.IsTokenExpired)
    {
        googleCredentials = await new OAuth2Refresh<Google>()
                                        .RefreshCredentialsAsync(
                                            expiredToken)
                                        .ConfigureAwait(false);
    }