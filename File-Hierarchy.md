### File Architecture

```
├── README.md
├── pom.xml
└── src
    ├── main
    │   ├── java
    │   │   ├── com
    │   │   │   └── yahoo
    │   │   │       └── identity
    │   │   │           ├── DefaultIdentityFactory.java
    │   │   │           ├── Identity.java
    │   │   │           ├── IdentityError.java
    │   │   │           ├── IdentityException.java
    │   │   │           ├── IdentityFactory.java
    │   │   │           └── services
    │   │   │               ├── account
    │   │   │               │   ├── Account.java
    │   │   │               │   ├── AccountCreate.java
    │   │   │               │   ├── AccountService.java
    │   │   │               │   └── AccountUpdate.java
    │   │   │               ├── challenge
    │   │   │               │   ├── ChallengeRedeem.java
    │   │   │               │   ├── ChallengeService.java
    │   │   │               │   └── ChallengeSubmit.java
    │   │   │               ├── credential
    │   │   │               │   ├── Credential.java
    │   │   │               │   ├── CredentialImpl.java
    │   │   │               │   ├── CredentialService.java
    │   │   │               │   └── CredentialServiceImpl.java
    │   │   │               ├── key
    │   │   │               │   ├── KeyService.java
    │   │   │               │   └── KeyServiceImpl.java
    │   │   │               ├── session
    │   │   │               │   ├── Session.java
    │   │   │               │   ├── SessionCreate.java
    │   │   │               │   ├── SessionCreateImpl.java
    │   │   │               │   ├── SessionImpl.java
    │   │   │               │   ├── SessionService.java
    │   │   │               │   └── SessionServiceImpl.java
    │   │   │               ├── storage
    │   │   │               │   ├── AccountImpl.java
    │   │   │               │   ├── Storage.java
    │   │   │               │   ├── StorageConfig.java
    │   │   │               │   ├── StorageFactory.java
    │   │   │               │   └── sql
    │   │   │               │       ├── AccountMapper.java
    │   │   │               │       ├── AccountModel.java
    │   │   │               │       ├── SqlAccountCreate.java
    │   │   │               │       ├── SqlAccountService.java
    │   │   │               │       ├── SqlAccountUpdate.java
    │   │   │               │       └── SqlStorage.java
    │   │   │               ├── system
    │   │   │               │   └── SystemService.java
    │   │   │               └── token
    │   │   │                   ├── Token.java
    │   │   │                   ├── TokenCreate.java
    │   │   │                   ├── TokenCreateImpl.java
    │   │   │                   ├── TokenImpl.java
    │   │   │                   ├── TokenService.java
    │   │   │                   ├── TokenServiceImpl.java
    │   │   │                   └── TokenType.java
    │   │   └── org
    │   │       └── openapitools
    │   │           └── api
    │   │               ├── Bootstrap.java
    │   │               ├── JacksonJsonProvider.java
    │   │               ├── factories
    │   │               │   ├── AccountsApiServiceFactory.java
    │   │               │   ├── SessionsApiServiceFactory.java
    │   │               │   ├── SingletonIdentityFactory.java
    │   │               │   ├── TokensApiServiceFactory.java
    │   │               │   └── VerificationsApiServiceFactory.java
    │   │               └── impl
    │   │                   ├── AccountsApiServiceImpl.java
    │   │                   ├── SessionsApiServiceImpl.java
    │   │                   ├── TokensApiServiceImpl.java
    │   │                   └── VerificationsApiServiceImpl.java
    │   ├── resources
    │   │   ├── api.yaml
    │   │   ├── mybatis-config.xml
    │   │   └── mybatis-mappers
    │   │       └── account-mapper.xml
    │   └── webapp
    │       └── WEB-INF
    │           └── web.xml
    └── test
        └── java
            └── com
                └── yahoo
                    └── identity
                        └── services
                            └── storage
                                └── sql
```

## Detailed Service Implementation
#### `api.yaml`
This file is the OpenAPI document that defines or describes all the APIs needed, and can be used by code generation tools to generate server/client side API. All the API implementation strictly follows the definition in this file. 
#### `pom.xml`
A Project Object Model or POM is the fundamental unit of work in Maven. It is an XML file that contains information about the project and configuration details used by Maven to build the project. It contains default values for most projects. Examples for this is the build directory, which is `target`; the source directory, which is `src/main/java`; the test source directory, which is `src/test/java`; and so on. 

### `__src__`
This project tries to conform to the standard directory layout of a Maven project as much as possible, as shown in the following:

Directory | Content
--- | --- | ---
`src/main/java`| Application/Library sources 
`src/main/resources`| Application/Library resources
`src/main/webapp`| Web application sources
`src/test/java` | Test sources
	
#### `src/main/java/com/yahoo/identity` 
The identity directory contains everything relative to the identity class, from instantiating, error handling to all the relevant services including account management, session maintanence, etc.

#### `src/main/resources`
This directory holds the MyBatis configurations and  mappers that maps java classes and functions to the DB tables and SQL operations. It also contains the openapi document.

#### `src/main/webapp` 
This directory contains the web.xml that entails servlet definitions. In our project we use Jersey Servlet container.

#### `identity/services/account`
Contains only interfaces here since all the class definitions contains SQL operations and thus are put under `identity/services/storage/sql`.
#### `identity/services/challenge`
Contains services that are used for setting up challenges when you want to change sensitive information such as your email address or password.
#### `identity/services/credential`
Contains the credential class that represents a login cookie that contains a JWT token. It helps maintain session status. Credential services include creating JWT token as well as validating one. 
#### `identity/services/key`
Contains secret key related services. A key service is called by a credential service. It reads a secret key from the server's file system for HMAC to generate JWT tokens.
#### `identity/services/session`
Contains session services that manage user sessions. A session needs either a credential or a username/password combination to maintain the login status. Session service also handles cookie(Credential) generation upon registration as well as operations allowed upon login.
#### `identity/services/storage`
Contains storage services which connects Java runtime with the database. The classes under `storage/sql` define account related interactions with the database and map them to the SQLite queries via MyBatis as the ORM layer. Mappings are specified in `src/main/resource/account-mapper.xml`.
In addition, password abuse detection is implemented in the storage service. Once incorrect password trials exceeds 5 the account would be blocked. The user will be notified by the session service with an error message.

#### `identity/services/system`
The system service provides IO utilities such as reading file as stream.
#### `identity/services/token`
Contains the token class that represents CSRF tokens. 
### `src/main/java/org/openapitools/api`
#### `api/factories`
Contains essential factory design pattern implentations for multiple classes.
#### `api/impl`
Contains the implementation of API handlers.