## High-Level Operation Flow

### Create Account
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQ3JlYXRlIEFjY291bnQKClVzZXItPitGcm9udGVuZDogU3RlcCAxACAIYQAhBwAYCCAtPiArQmFja2VuZDoAJgUyABsQbm90ZSBvdmVyIAAgCABOBjMgR2VuZXIASwsgSUQKAEUHIC0-IERhdGFiYXNlAFIGNCBJbnNlcnQgcmVjb3JkACEILT4tAIEdDzUgU3VjY2VzcwBnEwCBSAU2IFNlbmQgZW1haWwgd2l0aCBPVFAAgUkJLT4tVXNlcgCBcgc3AEUIIHBhZ2UAKAZjb29raWUK&s=modern-blue" style="width:800px;"/>
</p>

1. The HTML template `register.html` wraps the user's information as a JSON, and send it through HTML form submission to the frontend Go handler.
2. The handler function `registerHandler` at frontend parses the form as payload through an HTTP request.
3. The function to handle this is `accountsPost` method in `AccountsApiServiceImpl` Class. 
4. The function would create a new `newAnonymousSession` for the newly created user.
5. This function would call the `SessionService` to do the login and create a token for the frontend to set a cookie. 
6. To store the user information to the database, it would parse the `openApi` object to the `account` object so that the information could be stored in the database. 
7. The backend would generate a token on the `TokenService` class. Then, the backend would set it on the response header so that the token could be sent back to the frontend.

### Login
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgTG9naW4KClVzZXItPitGcm9udGVuZDogU3RlcDEAFwcADgggLT4gK0JhY2tlbmQ6U3RlcDIgQ3JlYXRlIHNlc3Npb24KABYHIC0-IERhdGFiYXNlACQFMyBHZXQgdXNlciByZWNvcmQKbm90ZSBvdmVyIABFDDQgVmVyaWZ5IHBhc3N3b3JkCmFsdCBJcyBhY3RpdmUAWAgtPi0AgSEJU3RlcDUgU3VjY2VzcyB3aXRoIGNvb2tpZQCBLgktPi1Vc2VyAIEtBTYgUHJvZmlsZSBwYWdlACINZWxzZSBOb3QgaGF2aW5nIHZlcmlmaWVkIGVtYWlsAHEKAIIaCkhlcmUncwBoBywgYnV0IG5lACkIADoGeQB7CwCBAAUgRQATCmljYXRpb24AgQYFCmVuZAo&s=modern-blue" style="width:800px;"/>
</p>

1. A user inputs the `username` and `password` and sends it to the backend.
2. The Java backend would create a session by calling the `SessionApiServiceImpl` class and create a session by using `SessionService`, and `SessionService` interface is implemented by `SessionServiceImpl`.
3. The backend would retrieve data from the database and verify the password.
4. If verified successfully, backend service would return a token to the frontend. 
5. By using the cookie to access, it would have access to the backend database and retrieve the user's private information and edit some information. 
6. The go handler would use the information to render the web template.
- The service would return a cookie if the login was successful and the frontend handler would direct to the `privateProfile` page. If not login successfully, the frontend would display an error message, also the Java backend service would record the trial times to prevent password trial abuse. 
- Java Backend Implements password abuse detection by storing the trial times in the database. If the trial time exceeds a certain number, it would freeze the account. 

### View Private Profile:
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVmlldyBQcm9maWxlIFBhZ2UKClVzZXItPitGcm9udGVuZDogU3RlcCAxIEdldCBwACMHcGFnZSAKABsIIC0-ICtCYWNrACUKMgAjDApub3RlIG92ZXIgAB4IAE8FMyBDaGVjayBjb29raWUKADsHIC0-IERhdGFiYXNlACIGNAB3BXJlY29yZAAeCC0-LQCBGQkAgRwFNQCBPwgAgQ4JLT4tVXNlcgBmBjYAFgk&s=modern-blue" style="width:800px;"/>
</p>

Only after login, could private profile be exposed to the user, simply using cookie is enough, since the user could not change critical information in this page

1. Users access the private profile URL on the browser and frontend go handler would process it. 
2. Go handler would append local cookie and send an HTTP request to Java backend with this cookie. 
3. Backend Java would create a `SessionService` to validate the cookie and linked the cookie to a certain account.
4. The account object would get the record in the database and return the required personal profile information.
5. The OpenAPI would wrap up the information and return to the frontend. 
6. Frontend go handler would render the template with the information received from the backend. 


### Edit Profile
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgRWRpdCBQcm9maWxlCgpVc2VyLT4rRnJvbnRlbmQ6IFN0ZXAgMSBHZXQgZWRpdCBwACQGIHBhZ2UKAB8ILT4rQmFjawAnCjIALAVhY2NvdW50CgAVBy0-LQBJDzMgQQAcBwBACgBBCAB0BTQAdAVzdGFuZGFyZCB0b2tlbgBFCgCBHQkAgSAFNSBUABoFAIELCi1Vc2VyAIE8BzYAgWMGAIEzDCB3aXRoIENTUkYAUgcAgWcWNyBTdWJtaQCBegYAgV8UAIIeBTgAUw0Kbm90ZSBvdmVyIACCCw45IFZhbGlkYXRlIGNvb2tpZSBhbmQAeAwAgiMJRGF0YWJhc2UAggMGMTAgVXAAMgUAWggAgkITAIMmBjEgU3VjY2VzcwCBcxcxMgCDZwgAgz8G&s=modern-blue" style="width:800px;"/>
</p>

Edit profile would change some critical information, so simply use cookie to do the identification is not enough. The graph illustrates the process of identification and operation. 

1. Preload the current information with cookie stored in the browser.
2. Frontend go program would send a request to get the account.
3. Java backend returns the account information and frontend would render current information page with returned information. 
4. Frontend go handler would send a request to get the token to prevent CSRF attack. 
5. Backend `TokenApiService` would generate a token.
6. Edit critical information in the client. 
7. The client would submit the information from the browser. 
8. The frontend handler would submit the edited information to the Java backend.
9. Java backend would validate the cookie and token.
10. If token and cookie are validated, Java backend could make modifications on the database so the information is changed successfully.
11. Return the success response.
12. Render user profile again to show the changed data. 

### Update Password
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVXBkYXRlIHBhc3N3b3JkCgpVc2VyLT4rRnJvbnRlbmQ6U3RlcCAxIEdldCB1AB4OIHBhZ2UKACEILT5CYWNrACkJMgAtBWNyaXRpY2FsIHRva2VuCgAbBy0-AFAOMyBUABoFAEEKLVVzZXI6IAB3BTQgUGFzAGsHAHkJZ2Ugd2l0aCBDU1JGAFYHAIEpEAA4BjUgU3VibWkAgTUIAIEkCysAgSgIAGEGNgCCAwhhY2NvdW50Cm5vdGUgb3ZlciAAGw43IFZhbGkAgjEFY29va2llIGFuZACBURBEYXRhYmFzZQCCOQY4AIJXECBoYXNoAIIFCi0AgmAOOSBTdWNjZXNzAIF7FzEwIFByb2ZpbACCBAYK&s=modern-blue" style="width:800px;"/>
</p>

1. When client wants to change the password, first access the change password page, he needs to input the current password, new password and confirm password. 
2. Get the critical token from the backend. 
3. Java backend would return a critical token. 
4. The client could change the password with the critical token to prevent CSRF attack. 
5. Client submits the changed information. 
6. The frontend handler would submit the information to the Java backend. 
7. Java backend would check the cookie and the token to confirm that operation was submitted by the user. 
8. Change the password in the database. 
9. If changed successfully, it would return a successful response.
10. Frontend would redirect to the private profile page again.

### Verify Email
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVmVyaWZ5IEVtYWlsCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCBlbWFpbCB2ACMGcGFnZQoAGAgtPkJhY2sAIAljcml0aWNhbCB0b2tlbgoAFQctPgBFClQAFAUAKBdhY2NvdW50AFMLLVVzZXI6AIEXBgB1DCB3aXRoIENTUkYAZAcAgScRU3VibWl0IE9UUACBIgsrAIElCQCBbwcAgVUFCm5vdGUgb3ZlciAAFgphbGlkYXRlIGNvb2tpZSBhbmQAgUUQRGF0YWJhc2UAgh4GcmVjb3JkAC4dT1RQACoUVXAAZAUAOgcAgisJLQCBQAxjY2VzcwCCBhJQcm9maWxlAIMOBg&s=modern-blue" style="width:800px;"/>
</p>

1. User access email verification page. 
2. The frontend handler would also send a request to the `TokenService` of the Java backend to request for a critical token.
3. The backend would return a token. 
4. The frontend would send a request contains the user account. 
5. The client would receive a page with CSRF token. 
6. The user would submit OTP to verify the user's identification. 
7. Sent the user input to the backend.
8. Backend would validate the cookie and token, 
9. The backend could get the record from the database. 
10. Validate the OTP, if successful, the user could update the password in the database. 
11. If updated successfully, return a successful result. 
12. Return to the personal profile page again. 

 

### Forget Password
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVmVyaWZ5IEVtYWlsCgpVc2VyLT4rRnJvbnRlbmQ6IFN0ZXAgMSBHZXQgZW1haWwgdgAqBnBhZ2UKAB8ILT5CYWNrACYKMgArBWNyaXRpY2FsIHRva2VuCgAcBy0-AE4PMyBUABsFADUYNAB4BWFjY291bnQAaAstVXNlcgCBGgc1AIE6BgCBEQwgd2l0aCBDU1JGAHkHAIFFFjYgU3VibWl0IE9UUACBRQsrAIFJCACBewU3AIIeCACBfgUKbm90ZSBvdmVyIAAZDTggVmFsaWRhdGUgY29va2llIGFuZACBbRBEYXRhYmFzZQBTBjkAglQFcmVjb3JkAD8YMTAATgpPVFAAMxgxMSBVcAB4BQBIBwCCZwktAINFCQCDRwYyIFN1Y2Nlc3MAgjYXMTMgUHJvZmlsZQCDYAY&s=modern-blue" style="width:800px;"/>
</p>

- If the user forgets the password, we would send an email to verify the user's identity and allow the user to reset his password.



## File Architecture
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