# OpenId Connect Authentication
OpenId Connect can be used to obtain an identity token analogous to OAuth2 Authorization. The identity token is a signed Json Web Token from one of the [OpenId resource providers](https://github.com/lukedoolittle/quantfabric/wiki/Providers#openid_providers). Note that the `GetWebTokenAsync` method will throw a `SecurityException` if any of the following conditions is not met:

* The signature of the JWT is valid (not applicable for HS256, HS384 and HS512 signed tokens)
* The algorithm used to sign the JWT has been whitelisted by your application (can be set by altering the `AuthenticationConfiguration.WhitelistedAlgorithms` list)
* The JWTs `ExpiresAt` property has not passed
* The JWTs `Audience` property matches the ClientId of the application
* The JWTs `Issuer` property matches one of the issuers allowed by the resource provider
* The JWTs `NONCE` property matches the nonce passed to the authorization endpoint initially in the OAuth2 exchange

## Mobile / Desktop

    JsonWebToken idToken = await new OpenIdApp<Google>(
            "YOUR CLIENT ID",
            "HTTP://YOURCALLBACKURI")
        .GetWebTokenAsync()
        .ConfigureAwait(false);

## Web

Redirect to the Authorization page...

    [HttpGet]
    public async Task<ActionResult> GoogleRedirect()
    {
        //Or get the userId from your application
        string userId = Guid.NewGuid().ToString();

        HttpCookie cookie = new HttpCookie("userId");
        cookie.Values["userId"] = userId;
        ControllerContext.HttpContext.Response.Cookies.Add(cookie);

        Uri authorizationUri = await new OpenIdWeb<Google>(
                "YOUR CLIENT ID",
                "YOUR CLIENT SECRET",
                "HTTP://YOURCALLBACKURI")
            .GetAuthorizationUriAsync(userId)
            .ConfigureAwait(false);

        return Redirect(authorizationUri.ToString());
    }

Handle the OAuth2 redirect back to the site...

    // GET: openid/google
    [HttpGet]
    public async Task<ActionResult> Google()
    {
        JsonWebToken token = await new OpenIdWeb<Google>(
                "YOUR CLIENT ID",
                "YOUR CLIENT SECRET",
                "HTTP://YOURCALLBACKURI")
            .GetWebTokenAsync(
                ControllerContext.HttpContext.Request.Url,
                Request.Cookies["userId"]?.Values["userId"])
            .ConfigureAwait(false);

        return RedirectToAction("SOMEREDIRECTPAGE"); ;
    }

# OAuth Authentication
For resource providers that do not offer an OpenId connect workflow to obtain an identity token, `OAuth1Credentials` or `OAuth2Credentials` can be exchanged server side for a Json Web Token.

## Mobile / Desktop Authorization w/ Server-Side Authentication
On the mobile / desktop application, authorize the user

    OAuth2Credentials credentials = new OAuth2App<Facebook>(
            "YOUR CLIENT ID", 
            "http://localhost:33533/facebook")
        .GetCredentialsAsync()
        .ConfigureAwait(false);

Send the `OAuth2Credentials` object over to the server and trade for a Json Web Token.

    OAuth2Credentials credentials;    //credentials received from app
    CryptoKey privateKey;             //private key stored on server used to sign token
    JsonWebTokenAlgorithm algorithm;  //algorithm to use for token signing

    JsonWebToken token = await new AuthenticationGenerator(
            privateKey,
            "RECIPIENT NAME",
            "APPLICATION NAME")
        .ConvertToJsonWebToken<FacebookIdentity>(
            credentials,
            algorithm)
        .ConfigureAwait(false);
    
Note: the algorithm specified in the call to `ConvertToJsonWebToken` must be in the list of whitelisted algorithms for the application. This can be altered by adding to the `AuthenticationConfiguration.WhitelistedAlgorithms` list.

Given an OpenId Connect compatible discovery endpoint the generated token can be validated from any app.

    JsonWebToken token;    //token the app received

    IJsonWebTokenAuthenticationValidator validator = 
        new CompositeJsonWebTokenAuthenticationValidator()
            .AddValidator(
                new DiscoveryJsonWebTokenSignatureValidator(new Uri("DISCOVERY ENDPOINT")))
            .AddValidator(
                new JsonWebTokenExpirationValidator());

    bool isValid = validator.IsTokenValid(token);

        