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
    │   │   │               │       ├── SqlAccount.java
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
                                    └── SqlAccountTest.java

```

## Detailed Service Implementation
#### api.yml
This file is the OpenAPI definition for all the API needed, and all the API implementation should strictly follow the definition in this file. 
#### pom.xml
pom.xml is the file that tells maven the dependency related to the project. When you need to install some packages or require some specific version of a package, you could write dependencies in the pom file. It also told maven how to build the project and provide some configuration. 

### src folder 
Source folder contains the information that we need to write our Java code, and implement different services. The following would explain how this function and the roles of a different layer of services. The main folder contains the main code, and the test code is used for the automatic test, we used JMockit to do the test automation. 
Java folder holds all the java code.  

Resources folder holds all API definition resources, the mapper from java object and functions to the SQL data source and database operations. And also some XML configuration files about database configuration and so on.

The identity folder contains all the identity-related services such as create an account, how to deal with key and session, how to prevent unlimited trying for the password. Also, this contains the implementation of interact with the database. 

The identity class is the object which holds the user identity, which contains a variety of different service associated with this object, we could do the account operation by calling the account service, we could store the data to the database by calling the store service and we could maintain the session to the clients by using session service. 

Also, the other class `IdentityError` and `IdentityExcepion` is about the error handling class associated with the Identity class. 

#### Account 
The account service is defined as an interface here since the account information should not be exposed directly to the upper-level service, so the account service implementation is laid on the storage layer which directly connects to the database to ensure the security.
#### Challenge
The `Challenge` Class is used for password challenge when you want to change some critical information such as your email address and your password. This is to ensure the safety of some critical information. 
#### Credential
The credential service is used to do things to generate credentials to maintain the session status. It could generate a secret key by using the JWT package. The credential method also holds the valid period for a certain credential object. The credential service could also validate this credential is valid or not.
#### Key
The key service is called by credential service; it would store and read the key from the server's file system. When having a new key, it would store the key locally as a key file. The key service is mainly about dealing with the key file. 
#### Session
The `SessionService`, the `CredentialService`, and the key service are coherent to each other; the session needs a credential to maintain the login status such as the start time, expire time and its token, and credential service to generate a secret key to encrypt essential information. The session object contains a user name, the password and the credential linked to this account. It also contains methods to get, set its value, and generate new credential information. 
#### Storage
The storage service is the connection between the Java runtime and the database system. We used MyBatis as ORM layer, which persists temporary data from memory to the SQLite database. The class in the SQL folder is translating the operation about the account to the database operation. And the account-mapper.xml file in the resource folder also did the mapping between the account object parameters and the account table in the database. 
Also, password abuse detection is implemented in the storage service, if the password is wrong, we will record the maximum trial times in the database, and if the trial times is larger than 5, the account would be locked. And the session service would return an error message which told the client that the account was locked. 

#### System 
#### Token
Token is needed to prevent CSRF detect when we are doing some critical operation, we need to call the token service to get the CSRF token. Then, both cookie and token is needed to change some important information such as password and user email. The `TokenAPIServiceImp` could handle the get token request and generate a get token service to generate a new token. 

### org.openapitools.api folder
#### Factories
Those classes generate objects to implement the openapi and create a new service. 
#### Impl
The class in this folder contains the implementation of methods to handle the request in the API definition. Such as the class AccountsApiServiceImpl implements the API of getting the accounting method, which handles the request of getting information by the account id. The logic in each method is defined by ourselves. We could call the relevant service defined before to implement the logic.  

### Target Folder
The target folder contains the files which were generated after compilation. So there is no need to care about those files.