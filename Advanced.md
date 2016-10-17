## Advanced Topics
### <a name="advanced_dedicated_browser"></a> Using a dedicated (system) browser on a mobile device (Android, iOS, UWP)

In some mobile device situations a dedicated browser (Chrome on Android, Safari on iOS, Edge on Windows) may be desired for the workflow. If that is the case an optional parameter can be passed to indicate the browser type. <b>At current this method is only known to work with Google and Fitbit. It requires particular setup steps in the configurations of the iOS, Android, or UWP project to properly receive the protocol based callback. Please read both the below section for your platform and read the above Provider Specific Notes for your service</b>:

		OAuth1App<Twitter> oauth1 = new OAuth1App<Twitter>(
			consumerKey, 
			consumerSecret, 
			callbackUri,
            AuthenticationInterfaceEnum.Dedicated);

		OAuth2App<Facebook> oauth2 = new OAuth2App<Facebook>(
			clientId, 
			callbackUri,
            AuthenticationInterfaceEnum.Dedicated);

<b><i>UWP</i></b>
* Add a Protocol (Custom Scheme) to your Package.appxmanifest through the GUI in Visual Studio or by editing the Package.appxmanifest file directly

		<uap:Extension Category="windows.protocol">
			<uap:Protocol Name="CALLBACK_SCHEME_HERE">
			</uap:Protocol>
		</uap:Extension>
    
* Add a call to `Material.Framework.Platform.Current.Protocol(uri)` in the `OnActivated()` method of your `Application` class

		protected override void OnActivated(IActivatedEventArgs args)
		{
			if (args.Kind == ActivationKind.Protocol)
			{
                ProtocolActivatedEventArgs protocolArgs = (ProtocolActivatedEventArgs)args;
                Uri uri = protocolArgs.Uri;

                Material.Framework.Platform.Current.Protocol(uri);

                var frame = Window.Current.Content as Frame;
                if (frame == null)
                frame = new Frame();

                frame.Navigate(typeof(MainPage), uri);
                Window.Current.Content = frame;
                Window.Current.Activate();
			}
		}
        
<b><i>Android</i></b>
* Specify an intent filter by either adding to the AndroidManifest.xml OR adding metadata to your callback activity

		<activity android:label="MAIN_ACTIVITY_LABEL_HERE">
			<intent-filter>
				<action android:name="android.intent.action.VIEW" />
				<category android:name="android.intent.category.DEFAULT" />
				<category android:name="android.intent.category.BROWSABLE" />
				<data android:scheme="CALLBACK_SCHEME_HERE"/>
			</intent-filter>
		</activity>

      [IntentFilter(new[] { Android.Content.Intent.ActionView },
      Categories = new[] { Android.Content.Intent.CategoryDefault, Android.Content.Intent.CategoryBrowsable },
      DataScheme = "CALLBACK_SCHEME_HERE")]
      
* Add a call to `Material.Framework.Platform.Current.Protocol(uri)` in the `OnActivityCreated()` method of your `MainApplication` class

      public void OnActivityCreated(Activity activity, Bundle savedInstanceState)
      {
          Material.Framework.Platform.Current.Context = activity;

          var data = activity.Intent?.Data;
          if (data != null)
          {
              Material.Framework.Platform.Current.Protocol(
              new Uri(data.ToString()));
          }
      }

<b><i>iOS</i></b>

* Specify a URL scheme in the Info.plist

      <key>CFBundleURLTypes</key>
      <array>
          <dict>
              <key>CFBundleURLName</key>
              <string>SOME_NAME</string>
              <key>CFBundleURLSchemes</key>
              <array>
                  <string>CALLBACK_SCHEME_HERE</string>
              </array>
          </dict>
      </array>

* Add a call to `Material.Framework.Platform.Current.Protocol(uri)` in the `OpenUrl()` method of your `AppDelegate` class 

      public override bool OpenUrl(UIApplication app, NSUrl url, NSDictionary options)
      {
          Material.Framework.Platform.Current.Protocol(url);
          return true;
      }
        
### <a name="advanced_security"></a> Creating your own security parameter repository
During an oauth workflow a `InMemoryCryptographicParameterRepository` object is used to store parameters exchanged with the resource provider for security reasons (the "state" parameter for OAuth2, and "oauth_token" and "oauth_secret" for OAuth1). This implementation stores the generated parameters in a static variable in the current app domain. This is problematic in a multi-server scenario without sticky sessions. To remedy this create an implementation of `ICryptographicParameterRepository` that utilizes some other mechanism of storing the parameters (database session cache, cookies, etc). For example:

    public class CookieCryptographicParameterRepository : 
        ICryptographicParameterRepository
    {
        private readonly HttpCookieCollection _cookies;

        public CookieCryptographicParameterRepository(
            HttpCookieCollection cookies)
        {
            _cookies = cookies;
        }

        public void SetCryptographicParameterValue(
            string userId, 
            string parameterName, 
            string parameterValue, 
            DateTimeOffset timestamp)
        {
            var cookie = new HttpCookie(userId + parameterName);
            cookie.Values["value"] = parameterValue;
            cookie.Values["timestamp"] = timestamp.ToString();

            _cookies.Add(cookie);
        }

        public Tuple<string, DateTimeOffset> GetCryptographicParameterValue(
            string userId,
            string parameterName)
        {
            var cookie = _cookies[userId + parameterName];

            if (cookie == null)
            {
                return default(Tuple<string, DateTimeOffset>);
            }
            else
            {
                return new Tuple<string, DateTimeOffset>(
                    cookie["value"], 
                    DateTimeOffset.Parse("timestamp"));
            }
        }

        public void DeleteCryptographicParameterValue(
            string userId, 
            string parameterName)
        {
            _cookies.Remove(userId + parameterName);
        }
    }

When creating an instance of `OAuth1Web` or `OAuth2Web`, pass an instance of the repository to `OAuthSecurityStrategy` and then into the facade:

	string clientId = "YOUR CLIENT ID";
	string callbackUri = "HTTP://YOURCALLBACKURI";
	OAuthSecurityStrategy strategy = new OAuthSecurityStrategy(
                        new CookieCryptographicParameterRepository(
	                        HttpContext.Response.Cookies), 
                        TimeSpan.FromMinutes(2)))
	
	OAuth2Web<Facebook> oauth2 = new OAuth2Web<Facebook>(
		clientId, 
		callbackUri,
		strategy); 


	string consumerKey = "YOUR CONSUMER KEY";
	string consumerSecret = "YOUR CONSUMER SECRET";
	string callbackUri = "HTTP://YOURCALLBACKURI";
	OAuthSecurityStrategy strategy = new OAuthSecurityStrategy(
                        new CookieCryptographicParameterRepository(
	                        HttpContext.Response.Cookies), 
                        TimeSpan.FromMinutes(2)))
	
	OAuth1Web<Twitter> oauth1 = new OAuth1Web<Twitter>(
		consumerKey, 
		consumerSecret,
		callbackUri,
		strategy); 