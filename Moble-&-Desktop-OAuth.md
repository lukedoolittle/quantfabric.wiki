# OAuth Authorization w/ Mobile or Desktop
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
			clientSecret, 
			callbackUri);
		
        OAuth2Credentials credentials = await oauth2
			.GetCredentialsAsync()
			.ConfigureAwait(false);
    }

By default `OAuth1App` and `OAuth2App` use an embedded browser (`WebView` on Android, `UIWebView` on iOS, `WebView` on UWP) to complete the oauth workflow. To use a dedicated system browser see the section on [Dedicated Mobile Browsers](#advanced_dedicated_browser).
