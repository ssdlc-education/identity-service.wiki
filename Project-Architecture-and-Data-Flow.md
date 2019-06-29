## High-Level Operation Flow

### Create Account
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQ3JlYXRlIEFjY291bnQKClVzZXItPitGcm9udGVuZDoAGQhhABoHABEIIC0-ICtCYWNrABEUbm90ZSBvdmVyIAAZCUdlbmVyAD4LIElECgA4ByAtPiBEYXRhYmFzZTogSW5zZXJ0IHJlY29yZAAbCC0-LQCBCApTdWNjZXNzAFIUU2VuZCBlbWFpbCB3aXRoIE9UUACBKQktPi1Vc2VyADcJIHBhZ2UAIQZjb29raWUK&s=modern-blue" alt="diagramCreateAccount" style="width:800px;"/>
</p>

- The HTML template `register.html` wraps up the user's information as a JSON, and send it through HTML form submission to the frontend Go handler.
- The handler function `registerHandler` at frontend parses the form as payload through an HTTP request, which will be the parameter input of the `accountsPost` at Java backend.
- The function to handle this is `accountsPost` method in AccountsApiServiceImpl Class. In the handler, it would first create an Account object and store the data to the database. 
- This function would call the session service to do the login and create a token for the frontend to set a cookie. 
- The backend would generate a token on the Token Service class. Then, the backend would attach it to the header respond to the frontend.

### Login
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgTG9naW4KClVzZXItPitGcm9udGVuZDoAEQcACAggLT4gK0JhY2sAFwVDcmVhdGUgc2Vzc2lvbgoAEQcgLT4gRGF0YWJhc2U6IEdldCB1c2VyIHJlY29yZApub3RlIG92ZXIgAD4JVmVyaWZ5IHBhc3N3b3JkCmFsdCBJcyBhY3RpdmUATggtPi0AgQsKU3VjY2VzcyB3aXRoIGNvb2tpZQCBGgktPi1Vc2VyOiBQcm9maWxlIHBhZ2UAHQ1lbHNlIE5vdCBoYXZpbmcgdmVyaWZpZWQgZW1haWwAZwoAgXsKSGVyZSdzAGMHLCBidXQgbmUAKQgAOgZ5AHYLAHoGRQATCmljYXRpb24AgQYFCmVuZAo&s=modern-blue" style="width:800px;"/>
</p>

- A user inputs the `username` and `password` and sends it to the backend.
- The Java backend would create a session by calling the `SessionApiServiceImpl` class and create a session by using `SessionService`.
- By using the cookie to access, it would have access to the backend database and retrieve the user information. 
- The service would return a cookie if the login was successful and the frontend handler would direct to the private profile page, if not successful, the Java backend service would record the trial times to prevent password trial abuse. 

### View Private Profile:
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVmlldyBQcm9maWxlIFBhZ2UKClVzZXItPitGcm9udGVuZDogR2V0IHAAHAdwYWdlCgATCCAtPiArQmFjawAXEApub3RlIG92ZXIgABYJQ2hlY2sgY29va2llCgAuByAtPiBEYXRhYmFzZQBiBnJlY29yZAAYCC0-LQB9CgCBHwcAdQktPi1Vc2VyAA8K&s=modern-blue" style="width:800px;"/>
</p>

- A user calls the frontend API, and the frontend Go handler would access the Java backend API with a cookie retrieve from the browser.
- With the right cookie, the backend service could call the accountsmeGet function in the AccountApiService successfully. The `LoggedInSession` object would call the getAccount method to get the Account object so that the information of an account could be retrieved from the database and returned to the frontend.
- The frontend page would use the data to render the HTML template.

### Edit Profile
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgRWRpdCBQcm9maWxlCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCBlZGl0IHAAHQYgcGFnZQoAGAgtPitCYWNrACEJYWNjb3VudAoADgctPi0AQApBABUHADIKAC4Nc3RhbmRhcmQgdG9rZW4AOAoAgQEKVAAUBQBxCi1Vc2VyOgCBOwYAgRIMIHdpdGggQ1NSRgBFBwCBRBFTdWJtaQCBUgYAgTYVAEcMCm5vdGUgb3ZlciAAgWIJVmFsaWRhdGUgY29va2llIGFuZABkDACBdQlEYXRhYmFzZTogVXAAKwUATAgAggwUU3VjY2VzcwCBTxIAgxYHAIJ0Bg&s=modern-blue" style="width:800px;"/>
</p>

- Front end user send a request to the backend API and received the information about the user; frontend uses the information to preload the information to be edited. 
- After editing the token, the frontend Go handler sends the response with the token gets from the web browser to send the request. After successfully editing the user information, it redirects to the private profile to get the new information. 

### Update Password
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVmlldyBQcm9maWxlIFBhZ2UKClVzZXItPitGcm9udGVuZDogR2V0IHAAHAdwYWdlCgATCCAtPiArQmFjawAXEApub3RlIG92ZXIgABYJQ2hlY2sgY29va2llCgAuByAtPiBEYXRhYmFzZQBiBnJlY29yZAAYCC0-LQB9CgCBHwcAdQktPi1Vc2VyAA8K&s=modern-blue" style="width:800px;"/>
</p>

### Verify Email
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVmVyaWZ5IEVtYWlsCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCBlbWFpbCB2ACMGcGFnZQoAGAgtPkJhY2sAIAljcml0aWNhbCB0b2tlbgoAFQctPgBFClQAFAUAKBdhY2NvdW50AFMLLVVzZXI6AIEXBgB1DCB3aXRoIENTUkYAZAcAgScRU3VibWl0IE9UUACBIgsrAIElCQCBbwcAgVUFCm5vdGUgb3ZlciAAFgphbGlkYXRlIGNvb2tpZSBhbmQAgUUQRGF0YWJhc2UAgh4GcmVjb3JkAC4dT1RQACoUVXAAZAUAOgcAgisJLQCBQAxjY2VzcwCCBhJQcm9maWxlAIMOBg&s=modern-blue" style="width:800px;"/>
</p>

### Forget Password
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgRm9yZ2V0IFBhc3N3b3JkCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCBmACAGcAAfByBwYWdlCgAbCC0-LVVzZXI6AEQIABgOAD8RU3VibWl0IGVtYWlsADISRW1haWwgdmVyaWZpY2F0aW9uADAXVgAXDGNvZACBBAwrQmFjawAcCnkAZgcADwctPitEYXRhYmFzZQCBWAZhY2NvdW50IHJlY29yZAoAFQgtPi0APwlSABUGbm90ZSBvdmVyIABYCmFsaWRhdGUAgSYOAIEMBQBnCQBlClVwACcFAGMHAIEICS0AghMMY2Nlc3Mgd2l0aCBjb29raQCBRBZHZXQgY3JpdGljYWwgdG9rZW4AOhVUABUFAIMaEQCDaAggdQCBCwZwYWdlAG0GAEUGAIN1EU5ldwCDdQoAHgsAgmEUAIFeBwCEJggAghkdAIErDwCCGREAPAkAghEbAIR4EgARCA&s=modern-blue" style="width:800px;"/>
</p>

## File Architecture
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

## Detailed Service Implementation
#### api.yml
This file used openapi regulation to define the API in detail, and all the API implementation should strictly follow the definition in this file. 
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
#### Credential
The credential service is used to do things to generate credentials to maintain the session status. It could generate a secret key by using the JWT package. The credential method also holds the valid period for a certain credential object. The credential service could also validate this credential is valid or not.
#### Key
The key service is called by credential service; it would store and read the key from the server's file system. When having a new key, it would store the key locally as a key file. The key service is mainly about dealing with the key file. 
#### Session
The session service, the credential service, and the key service are coherent to each other; the session needs a credential to maintain such as the start time, expire time and its token, and credential service to generate a secret key to encrypt essential information. The session object contains a user name and the password and the credential linked to this account. It also contains methods to get, set its value, and generates new credential information. 
#### Storage
The storage service is the connection between the Java run time and the database system. We used MyBatis to do the ORM, which persists temporary data to the SQLite database. The class in the SQL folder is translating the operation about the account to the database operation. And the account-mapper.xml file in the resource folder also did the mapping between the account object parameters and the account table in the database. 
Also, password abuse detection is implemented in the storage service, if the password is wrong, we will record the maximum trial times in the database, and if the trial times is larger than 5, the account would be locked. And the session service would return an error message which told the client that the account was locked. 

#### System 
#### Token
We need to send a token to the client to set the cookie in the client's browser, so the token service would generate the token by using the secret key. The token data structure also contains the valid period of the token, the string of token to be given to the client. The toString() method would use the private key and other relevant information to generate an encrypted token. It also contains a method to validate whether the token is currently valid.  

### org.openapitools.api folder
#### Factories
Those classes generate objects to implement the openapi and create a new service. 
#### Impl
The class in this folder contains the implementation of methods to handle the request in the API definition. Such as the class AccountsApiServiceImpl implements the API of getting the accounting method, which handles the request of getting information by the account id. The logic in each method is defined by ourselves. We could call the relevant service defined before to implement the logic.  

### Target Folder
The target folder contains the files which were generated after compilation. So there is no need to care about those files.