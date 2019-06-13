### Project Architecture and Data Flow

## Frontend Design
We used bootstrap and HTML to write the static pages and used Go to render the pages and interact with backend api through http request.

## Backend architecture tree
```
├── README.md
├── identity.sqlite
├── pom.xml
└── src
    └── main
        ├── java
        │   ├── com
        │   │   └── yahoo
        │   │       └── identity
        │   │           ├── DefaultIdentityFactory.java
        │   │           ├── Identity.java
        │   │           ├── IdentityError.java
        │   │           ├── IdentityException.java
        │   │           ├── IdentityFactory.java
        │   │           └── services
        │   │               ├── account
        │   │               │   ├── Account.java
        │   │               │   ├── AccountCreate.java
        │   │               │   ├── AccountService.java
        │   │               │   └── AccountUpdate.java
        │   │               ├── challenge
        │   │               │   ├── ChallengeRedeem.java
        │   │               │   ├── ChallengeService.java
        │   │               │   └── ChallengeSubmit.java
        │   │               ├── credential
        │   │               │   ├── Credential.java
        │   │               │   └── CredentialService.java
        │   │               ├── key
        │   │               │   └── KeyService.java
        │   │               ├── session
        │   │               │   ├── Session.java
        │   │               │   ├── SessionCreate.java
        │   │               │   └── SessionService.java
        │   │               ├── storage
        │   │               │   ├── AccountImpl.java
        │   │               │   ├── Storage.java
        │   │               │   ├── StorageConfig.java
        │   │               │   ├── StorageFactory.java
        │   │               │   └── sql
        │   │               │       ├── AccountMapper.java
        │   │               │       ├── AccountModel.java
        │   │               │       ├── SqlAccount.java
        │   │               │       ├── SqlAccountCreate.java
        │   │               │       ├── SqlAccountService.java
        │   │               │       ├── SqlAccountUpdate.java
        │   │               │       └── SqlStorage.java
        │   │               ├── system
        │   │               │   └── SystemService.java
        │   │               └── token
        │   │                   ├── Token.java
        │   │                   ├── TokenCreate.java
        │   │                   ├── TokenService.java
        │   │                   └── TokenType.java
        │   └── org
        │       └── openapitools
        │           └── api
        │               ├── Bootstrap.java
        │               ├── JacksonJsonProvider.java
        │               ├── factories
        │               │   ├── AccountsApiServiceFactory.java
        │               │   ├── SessionsApiServiceFactory.java
        │               │   ├── SingletonIdentityFactory.java
        │               │   ├── TokensApiServiceFactory.java
        │               │   └── VerificationsApiServiceFactory.java
        │               └── impl
        │                   ├── AccountsApiServiceImpl.java
        │                   ├── SessionsApiServiceImpl.java
        │                   ├── TokensApiServiceImpl.java
        │                   └── VerificationsApiServiceImpl.java
        ├── resources
        │   ├── api.yaml
        │   ├── mybatis-config.xml
        │   └── mybatis-mappers
        │       └── account-mapper.xml
        └── webapp
            └── WEB-INF
                └── web.xml
```

