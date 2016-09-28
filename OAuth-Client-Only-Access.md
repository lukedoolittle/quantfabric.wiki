# OAuth Authorization with Client Credentials
To obtain an access token when the owner of the application is also the owner of the protected resource

    string clientId = "YOUR CONSUMER KEY";
    string clientSecret = "YOUR CONSUMER SECRET";

    OAuth2Client<Omniture> token = await new OAuth2Client<Omniture>(
            clientId, 
            clientSecret)
        .GetCredentialsAsync()
        .ConfigureAwait(false);

# OAuth Authorization with Json Web Token
To obtain an access token when the owner of the application is also the owner of the protected resource

    string privateKey = "PRIVATE_KEY";
    string clientEmail = "CLIENTEMAIL@SOMEHOST.COM";

    OAuth2JsonWebToken<GoogleAnalytics> token = await new OAuth2JsonWebToken<GoogleAnalytics>(
            privateKey, 
            clientEmail)
        .AddScope<GoogleAnalyticsReports>()
        .GetCredentialsAsync()
        .ConfigureAwait(false);

Note that the private key is passed in as a string. A .p12 file can be converted into a private key file using the following command on a linux system, or Windows 10 bash prompt

    openssl pkcs12 -in NAME_OF_P12_FILE.p12 -nodes -nocerts -out privateKey.pem

The `privateKey.pem` file will then contain a `-----BEGIN PRIVATE KEY-----` block which you can insert as your private key.