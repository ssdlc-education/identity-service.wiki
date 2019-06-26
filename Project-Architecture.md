# Project Architecture and Data Flow

## Frontend Design
We used bootstrap and HTML to write the static pages and used Go to render the pages and interact with backend API through HTTP request.

## Backend architecture tree
```
├── README.md
├── pom.xml
└── src
    ├── main
    │   ├── java
    │   │   ├── com
    │   │   │   └── yahoo
    │   │   │       └── identity
    │   │   │           ├── DefaultIdentityFactory.java
    │   │   │           ├── Identity.java
    │   │   │           ├── IdentityError.java
    │   │   │           ├── IdentityException.java
    │   │   │           ├── IdentityFactory.java
    │   │   │           └── services
    │   │   │               ├── account
    │   │   │               │   ├── Account.java
    │   │   │               │   ├── AccountCreate.java
    │   │   │               │   ├── AccountService.java
    │   │   │               │   └── AccountUpdate.java
    │   │   │               ├── challenge
    │   │   │               │   ├── ChallengeRedeem.java
    │   │   │               │   ├── ChallengeService.java
    │   │   │               │   └── ChallengeSubmit.java
    │   │   │               ├── credential
    │   │   │               │   ├── Credential.java
    │   │   │               │   ├── CredentialImpl.java
    │   │   │               │   ├── CredentialService.java
    │   │   │               │   └── CredentialServiceImpl.java
    │   │   │               ├── key
    │   │   │               │   ├── KeyService.java
    │   │   │               │   └── KeyServiceImpl.java
    │   │   │               ├── session
    │   │   │               │   ├── Session.java
    │   │   │               │   ├── SessionCreate.java
    │   │   │               │   ├── SessionCreateImpl.java
    │   │   │               │   ├── SessionImpl.java
    │   │   │               │   ├── SessionService.java
    │   │   │               │   └── SessionServiceImpl.java
    │   │   │               ├── storage
    │   │   │               │   ├── AccountImpl.java
    │   │   │               │   ├── Storage.java
    │   │   │               │   ├── StorageConfig.java
    │   │   │               │   ├── StorageFactory.java
    │   │   │               │   └── sql
    │   │   │               │       ├── AccountMapper.java
    │   │   │               │       ├── AccountModel.java
    │   │   │               │       ├── SqlAccount.java
    │   │   │               │       ├── SqlAccountCreate.java
    │   │   │               │       ├── SqlAccountService.java
    │   │   │               │       ├── SqlAccountUpdate.java
    │   │   │               │       └── SqlStorage.java
    │   │   │               ├── system
    │   │   │               │   └── SystemService.java
    │   │   │               └── token
    │   │   │                   ├── Token.java
    │   │   │                   ├── TokenCreate.java
    │   │   │                   ├── TokenCreateImpl.java
    │   │   │                   ├── TokenImpl.java
    │   │   │                   ├── TokenService.java
    │   │   │                   ├── TokenServiceImpl.java
    │   │   │                   └── TokenType.java
    │   │   └── org
    │   │       └── openapitools
    │   │           └── api
    │   │               ├── Bootstrap.java
    │   │               ├── JacksonJsonProvider.java
    │   │               ├── factories
    │   │               │   ├── AccountsApiServiceFactory.java
    │   │               │   ├── SessionsApiServiceFactory.java
    │   │               │   ├── SingletonIdentityFactory.java
    │   │               │   ├── TokensApiServiceFactory.java
    │   │               │   └── VerificationsApiServiceFactory.java
    │   │               └── impl
    │   │                   ├── AccountsApiServiceImpl.java
    │   │                   ├── SessionsApiServiceImpl.java
    │   │                   ├── TokensApiServiceImpl.java
    │   │                   └── VerificationsApiServiceImpl.java
    │   ├── resources
    │   │   ├── api.yaml
    │   │   ├── mybatis-config.xml
    │   │   └── mybatis-mappers
    │   │       └── account-mapper.xml
    │   └── webapp
    │       └── WEB-INF
    │           └── web.xml
    └── test
        └── java
            └── com
                └── yahoo
                    └── identity
                        └── services
                            └── storage
                                └── sql
                                    └── SqlAccountTest.java

```

## Detail Explanation the Services
### identity.sqlite
This is the database file, all the data stored in this database and java interact with this database.
### Pom.xml
pom.xml is the file that tells maven the dependency related to the project. When you need to install some packages or require some specific version of a package, you could write dependencies in the pom file. It also told maven how to build the project and provide some configuration. 

### src folder 
source folder contains the information that we need to write our java code, and implement different services. The following would explain how this function and the roles of a different layer of services. 
java folder holds all the java code.  

resources folder holds all API definition resources, the mapper from java object and functions to the SQL data source and database operations. And also some xml configuration files about database configuration and so on.

The identity folder contains all the identity-related services such as create an account, how to deal with key and session, how to prevent unlimited trying for the password. Also, this contains the implementation of interact with the database. 

#### Account folder
#### Challenge
#### Credential
#### Key
#### Session
#### Storage
#### System
#### Token


The 
### target folder
The target folder contains the files which were generated after compilation. So there is no need to care about those files.
### 


