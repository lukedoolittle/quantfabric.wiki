To create a new OAuth1 provider inherit from `OAuth1ResourceProvider` and fill in the appropriate fields

    public class SampleOAuth1ResourceProvider : OAuth1ResourceProvider
    {
        public override Uri RequestUrl => new Uri("SOME_REQUEST_URL");
        public override Uri AuthorizationUrl => new Uri("SOME_AUTHORIZATION_URL");
        public override Uri TokenUrl => new Uri("SOME_TOKEN_URL");
    }

To create a new OAuth2 provider inherit from `OAuth2ResourceProvider` and fill in the appropriate fields. If the provider allows a "token" type flow add `ResponseTypeEnum.Token` to the `Flows` list. If the provider allows for a refresh token, add `GrantTypeEnum.RefreshToken` to the `GrantType` list.

    public class SampleOAuth2ResourceProvider : OAuth2ResourceProvider
    {
        public override Uri AuthorizationUrl => new Uri("SOME_REQUEST_URL");
        public override Uri TokenUrl => new Uri("SOME_TOKEN_URL");
        public override List<string> AvailableScopes => new List<string> { "SOME_SCOPE" };
        public override List<ResponseTypeEnum> Flows => new List<ResponseTypeEnum> { ResponseTypeEnum.Code };
        public override List<GrantTypeEnum> GrantTypes => new List<GrantTypeEnum> { GrantTypeEnum.AuthCode };
    }

To create a new OAuth request for a protected resource inherit from `OAuthRequest` and fill in the appropriate fields.
 
* Add any scopes that are required to complete the request to the `RequiredScopes` property
* To add an additional parameter to the request, add a property and decorate with the `Name` attribute, specifying the key for the parameter, and `ParameterType` specifying where the parameter should appear in the request (querystring, path of the url, header)


    public class SampleOAuthRequest : OAuthRequest
    {
        public override string Host => "SOME_HOST_URL";
        public override string Path => "SOME_PATH";
        public override string HttpMethod => "GET";
        public override List<String> RequiredScopes => new List<String> { "SOME_SCOPE" };
        [Name("since")]
        [ParameterType(RequestParameterTypeEnum.Query)]
        public string Since { get; set; }
    }