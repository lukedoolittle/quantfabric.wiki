# OAuth Authorization w/ Web Server
If you are working in an environment with multiple servers and you do not use sticky sessions, see the advanced topic [Creating Your Own Security Strategy](#advanced_security)
## <a name="oauth1_web"></a> OAuth1
To obtain the redirect url for authorization on the resource providers server:

    string consumerKey = "YOUR CONSUMER KEY";
    string consumerSecret = "YOUR CONSUMER SECRET";
    string callbackUri = "HTTP://YOURCALLBACKURI";
    
    OAuth1Web<Twitter> oauth = new OAuth1Web<Twitter>(
		consumerKey, 
		consumerSecret, 
		callbackUri);

    //some unique identifier stored in a cookie or session state
    string userId = "SOMEUSERID";  
    
    Uri twitterLoginEndpoint = await oauth
		.GetAuthorizationUriAsync(userId)
		.ConfigureAwait(false);

To handle the callback to your server (assume this callback is an endpoint `TwitterCallback` within an .NET MVC `Controller` and that the userId is stored in a cookie):

    public async Task<ActionResult> TwitterCallback()
    {
        string consumerKey = "YOUR CONSUMER KEY";
        string consumerSecret = "YOUR CONSUMER SECRET";
        string callbackUri = "HTTP://YOURCALLBACKURI";
        
        OAuth1Web<Twitter> oauth = new OAuth1Web<Twitter>(
			consumerKey, 
			consumerSecret,
			callbackUri);
	
    	string userId = Request.Cookies["userId"];
    	string url = ControllerContext.HttpContext.Request.Url;
    		
        OAuth1Credentials credentials = await oauth
			.GetAccessTokenAsync(
			    url, 
			    userId)
			.ConfigureAwait(false);
		
        if (credentials.IsErrorResult)
        {
            //user declined permissions
        }
        else
        {
            //you've got valid credentials!!!
        }

        return RedirectToAction("SOMEREDIRECTPAGE"); 
    }

## <a name="oauth2_web"></a> OAuth2
To obtain the redirect url for authorization on the resource providers server:

    string clientId = "YOUR CLIENT ID";
    string callbackUri = "HTTP://YOURCALLBACKURI";
    string clientSecret = "YOUR CLIENT SECRET";

    OAuth2Web<Facebook> oauth = new OAuth2Web<Facebook>(
		clientId, 
		clientSecret, 
		callbackUri);

    //some unique identifier stored in a cookie or session state
    string userId = "SOMEUSERID";  
    
    Uri facebookLoginEndpoint = await oauth
		.GetAuthorizationUriAsync(userId)
		.ConfigureAwait(false);

If you want to make a subsequent request for a protected resource add scopes for each request you intend to make. For example:

    Uri facebookLoginEndpoint = await oauth
		.AddScope<FacebookFeed>()
		.AddScope<FacebookFriend>()
		.GetAuthorizationUriAsync(userId)
		.ConfigureAwait(false);

To handle the callback to your server (assume this callback is an endpoint `FacebookCallback` within an .NET MVC `Controller` and that the userId is stored in a cookie):

    public async Task<ActionResult> FacebookCallback()
    {
        string clientId = "YOUR CLIENT ID";
        string clientSecret = "YOUR CLIENT SECRET";
        string callbackUri = "HTTP://YOURCALLBACKURI";
		
        OAuth2Web<Facebook> oauth = new OAuth2Web<Facebook>(
			clientId, 
			clientSecret,
			callbackUri);

        string userId = Request.Cookies["userId"]?.Value;
        Uri url = ControllerContext.HttpContext.Request.Url;
        	
        OAuth2Credentials credentials = await oauth
			.GetAccessTokenAsync(
			    url, 
			    userId)
			.ConfigureAwait(false);
		
        if (credentials.IsErrorResult)
        {
            //user declined permissions
        }
        else
        {
            //you've got valid credentials!!!
        }

        return RedirectToAction("SOMEREDIRECTPAGE"); 
    }

## <a name="oauth2_refresh"></a> OAuth2 Refresh Token
If the authentication provider has an access token that expires and provides a refresh token (see [list of OAuth2 providers](#oauth2_providers)), that refresh token can be exchanged for a new, valid access token:

    OAuth2Credentials googleCredentials = "CREDENTIALS_I_GOT_EARLIER";

    if (googleCredentials.IsTokenExpired)
    {
        googleCredentials = await new OAuth2Refresh<Google>()
                                        .RefreshCredentialsAsync(
                                            expiredToken)
                                        .ConfigureAwait(false);
    }