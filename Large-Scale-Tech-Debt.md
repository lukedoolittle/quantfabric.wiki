# Code Generation and Swagger
The CodeGen project which creates the ProtectedResource and OAuthRequest classes from the swagger files is very fragile. Consider refactoring it or attempting to replace it with something like [Swashbuckle](https://github.com/domaindrivendev/Swashbuckle) that is already designed to do this. Also consider breaking the swagger files out into their own repository, creating a discovery document, and then fetching them remotely for code generation.

# Code Analysis
All projects have code analysis turned on except for Material.iOS and Material(Portable). Turn code analysis on for these two projects and fix issues.

# Automated Tests
The Quantfabric.Test.Windows has a set of tests that use a mock OAuth server to attempt to validate some of the workflow in an automated fashion. Currently those tests only cover OAuth2 Code and OAuth2 Token workflows. Consider expanding those tests to cover the remainder of OAuth2 workflows as well as OAuth1 workflows.

# Code Coverage
After creating automated tests (above) create test groupings and perform code coverage runs. Consider adding unit/integration tests to increase coverage, if necessary.