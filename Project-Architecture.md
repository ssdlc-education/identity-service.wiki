# Project Architecture and Data Flow

## Frontend Design
We used bootstrap and HTML to write the static pages and used Go to render the pages and interact with backend API through HTTP requests.

## Flowchart and Explanation
![Create Account ](http://www.websequencediagrams.com/?lz=dGl0bGUgQ3JlYXRlIEFjY291bnQKClVzZXItPitGcm9udGVuZDoAGQhhABoHABEIIC0-ICtCYWNrABEUbm90ZSBvdmVyIAAZCUdlbmVyAD4LIElECgA4ByAtPiBEYXRhYmFzZTogSW5zZXJ0IHJlY29yZAAbCC0-LQCBCApTdWNjZXNzAFIUU2VuZCBlbWFpbCB3aXRoIE9UUACBKQktPi1Vc2VyADcJIHBhZ2UAIQZjb29raWUK&s=modern-blue)
The process of creating an account:
- Wrapup the user's information as a JSON, and sent it through HTML form submission to the frontend go handler
- go handler parse it as payload through HTTP request, and call the API of Java backend
- The function to handle this is accountsPost method in AccountsApiServiceImpl Class. In the handler, it would first create an Account object and store the data to the database. 
- This function would call the session service to do the login and create a token for the frontend to set a cookie. 
- The backend would generate a token on the Token Service class. Then, the backend would attach it to the header respond to the frontend.

The process of Login:
- User inputs the username and password and sends it to the backend.
- The Java backend would create a session by calling the SessionApiServiceImpl class, and create a session by using SessionService.
- By using the cookie to access, it would have access to the backend database and retrieve the user information. 
- The service would return a cookie if the login was successful and the frontend handler would direct to the private profile page, if not successful, the Java backend service would record the trial times to prevent password trial abuse. 

The process of View Profile:
- User calls the frontend API and the frontend Go handler would access the Java backend API with a cookie retrieve from the browser.
- With the right cookie, the backend service could call the accountsmeGet function in the AccountApiService successfully. The loginSession object would call the getAccount method to get the Account object so that the information of an account could be retrieved from the database and returned 
to the frontend.
- The frontend page would use the data to render the HTML template.

The Process of Edit Profile
- Front end user sends a request to the backend API and received the information about the user, frontend use the information to preload the information to be edited. 
- After editing the token, the frontend Go handler sends the response with the token gets from the web browser to send the request. After successfully editing the user information, it redirects to the private profile to get the new information. 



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
#### api.yml
This file used openapi regulation to define the api in detail and all the api implementation should strictly follow the definition in this file. 
#### Pom.xml
pom.xml is the file that tells maven the dependency related to the project. When you need to install some packages or require some specific version of a package, you could write dependencies in the pom file. It also told maven how to build the project and provide some configuration. 

### src folder 
source folder contains the information that we need to write our Java code, and implement different services. The following would explain how this function and the roles of a different layer of services. The main folder contains the main code and the test code is used for the automatic test, we used JMockit to do the test automation. 
Java folder holds all the java code.  

resources folder holds all API definition resources, the mapper from java object and functions to the SQL data source and database operations. And also some XML configuration files about database configuration and so on.

The identity folder contains all the identity-related services such as create an account, how to deal with key and session, how to prevent unlimited trying for the password. Also, this contains the implementation of interact with the database. 

The identity class is the object which holds the user identity, which contains a variety of different service associated with this object, we could do the account operation by calling the account service, we could store the data to the database by calling the store service and we could maintain the session to the clients by using session service. 

Also, the other class IdentityError and IdentityExcepion is about the error handling class associated with the Identity class. 

#### Account 
The account service is defined as an interface here since the account information should not be exposed directly to the upper-level service so the account service implementation is laid on the storage layer which directly connects to the database to ensure the security.
#### Challenge
#### Credential
The credential service is used to do things to generate credentials to maintain the session status. it could generate a secret key by using JWT package. The credential method also holds the valid time period for a certain credential object. The credential service could also validate this credential is valid or not.
#### Key
The key service is called by credential service, it would store and read the key from the server's file system. When having a new key, it would store the key locally as a key file. The key service is mainly about dealing with the key file. 
#### Session
The session service, the credential service, and the key service are coherent to each other, the session needs a credential to maintain such as the start time, expire time and its token, and credential service to generate a secret key to encrypt essential information. The session object contains a user name and the password and the credential linked to this account. It also contains methods to get, set its value and generates new credential information. 
#### Storage
The storage service is the connection between the Java run time and the database system. We used MyBatis to do the ORM which persists temporary data to the SQLite database. The class in the SQL folder is translating the operation about the account to the database operation. And the account-mapper.xml file in the resource folder also did the mapping between the account object parameters and the account table in the database. 
Also, password abuse detection is implemented in the storage service, if the password is wrong we would record the maximum trial times in the database, and if the trial times is larger than 5, the account would be locked. And the session service would return an error message which told the client that the account was locked. 

#### System 
#### Token
We need to send a token to the client to set the cookie in the client's browser, so the token service would generate the token by using the secret key. The token data structure also contains the valid period of the token, the string of token to be given to the client. The toString() method would use the private key and other relevant information to generate an encrypted token. It also contains a method to validate whether the token is currently valid.  

### org.openapitools.api folder
#### Factories
Those classes generate objects to implement the openapi and create a new service. 
#### Impl
The class in this folder contains the implementation of methods to handle the request in the API definition. Such as the class AccountsApiServiceImpl implements the API of getting the accountIdGet method which handles the request of getting information by the account id. The logic in each method is defined by ourselves. We could call the relevant service defined before to implement the logic.  

### target folder
The target folder contains the files which were generated after compilation. So there is no need to care about those files.
### 


