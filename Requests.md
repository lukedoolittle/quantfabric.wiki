# <a name="protected_resources"></a> Accessing Protected Resources
After gathering the necessary `OAuth1Credentials` by using either the [OAuth 1 web](#two) or [OAuth 1 desktop](#one) workflows, or `OAuth2Credentials` by using either the [OAuth 2 web](#four) or [OAuth 2 desktop](#three) workflows, a request for a protected resource can be made.

    OAuth1Credentials twitterCredentials = CREDENTIALS_I_GOT_EARLIER;
    
    TwitterTweetResponse response = await new OAuthRequester(twitterCredentials)
                                                .MakeOAuthRequestAsync<TwitterTweet, TwitterTweetResponse>()
                                                .ConfigureAwait(false);

If the request needs to be customized an instance of the request class can be created

    OAuth1Credentials twitterCredentials = CREDENTIALS_I_GOT_EARLIER;
    
    TwitterTweet request = new TwitterTweet();
    request.Count = 100;
    TwitterTweetResponse response = await new OAuthRequester(twitterCredentials)
    	    	    	    	    	    	.MakeOAuthRequestAsync<TwitterTweet, TwitterTweetResponse>(request)
    	    	    	    	    	    	.ConfigureAwait(false);