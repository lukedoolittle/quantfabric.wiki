## <a name="oauth1_providers"></a> OAuth1 Providers Supported
* Twitter
* Fatsecret
* Withings
* Tumblr

## <a name="oauth2_providers"></a> OAuth2 Providers Supported
* [Google](#google)
* Spotify
* Amazon
* Fitbit
* TwentyThreeAndMe
* Facebook
* Foursquare
* LinkedIn
* Runkeeper
* [Pinterest](#pinterest)
* Instagram
* [Rescuetime](#rescuetime)

## <a name="openid_providers"></a> OpenId Connect Providers Supported
* Google
* Yahoo

## <a name="identity_providers"></a> Identity Providers Supported
* Facebook
* Twitter
* Fitbit
* Google

## Resource Requests Supported
* FacebookFeed
* FacebookEvent
* FacebookFriend
* FacebookPageLike
* FacebookUser
* FatsecretMeal
* FitbitIntradayHeartRate
* FitbitIntradayHeartRateBulk
* FitbitIntradaySteps
* FitbitIntradayStepsBulk
* FitbitProfile
* FitbitSleep
* FoursquareCheckin
* FoursquareFriend
* FoursquareTip
* GoogleGmail
* GoogleGmailMetadata
* GoogleProfile
* LinkedinPersonal
* LinkedinUpdate
* RescuetimeAnalyticData
* RunkeeperFitnessActivity
* SpotifySavedTrack
* TwentyThreeAndMeGenome
* TwentyThreeAndMeUser
* TwitterFavorite
* TwitterFollower
* TwitterFollowing
* TwitterMention
* TwitterReceivedDirectMessage
* TwitterSentDirectMessage
* TwitterRetweetOfMe
* TwitterTimeline
* TwitterTweet
* WithingsWeighin
* InstagramLikes
* PinterestLikes
* TumblrLikes
* AmazonProfile
* [Create a Request](#advanced_request)

## Provider Specific Notes
### <a name="rescuetime"></a> Rescuetime
Since rescuetime requires an HTTPS endpoint and the current HttpServer implementation does not handle HTTPS an error occurs when the Rescuetime callback request is hit when using a desktop workflow. The current workaround is for the user to manually update the url in the browser window, changing HTTPS into HTTP and then hitting 'return'.

### <a name="pinterest"></a> Pinterest
Similar to Rescuetime above Pinterest requires an HTTPS endpoint and requires manually editing the url that appears in the desktop browser, changing the HTTPS to HTTP.

### <a name="google"></a> Google
When creating credentials for a dedicated browser create a "OAuth client Id" for the "iOS" app type. In the "bundle name" field enter the scheme you have set for your callback. When instantiating the `OAuth2App` class your callback uri should only contain one / after the scheme, not two. For example if you put `myapp` as your bundle name in the credential configuration, then your callback uri should look like `myapp:/something/`.
If using Google Analytics with a service account, the service account Id (an email of the form *.gserviceaccount.com) must be added to the Google Analytics profile permissions at the property level before any requests can be made (see [this Stack Overflow post](http://stackoverflow.com/questions/12837748/analytics-google-api-error-403-user-does-not-have-any-google-analytics-account))