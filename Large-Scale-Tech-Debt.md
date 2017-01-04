# Serialization
The default Json serializer packaged in the PCL is extremely inflexible which leads to some convoluted looking serializable objects (look at `OAuth2Credentials` for example). Consider adding Newtonsoft as a dependency OR consuming a simple serializer into the project.

# Code Generation and Swagger
The CodeGen project which creates the ProtectedResource and OAuthRequest classes from the swagger files is very fragile. Consider refactoring it or attempting to replace it with something like [Swashbuckle](https://github.com/domaindrivendev/Swashbuckle) that is already designed to do this. Also consider breaking the swagger files out into their own repository, creating a discovery document, and then fetching them remotely for code generation.

# Automated Tests + Code Coverage
The Quantfabric.Test.Windows has a set of tests that use a mock OAuth server to attempt to validate some of the workflow in an automated fashion. Currently those tests only cover OAuth1, OAuth2 Code and OAuth2 Token workflows. Consider expanding those tests to cover the remainder of OAuth2 workflows. After creating automated tests create test groupings and perform code coverage runs. Consider adding unit/integration tests to increase coverage, if necessary.