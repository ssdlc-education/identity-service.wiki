### Create Account
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQ3JlYXRlIEFjY291bnQKClVzZXItPitGcm9udGVuZDogU3RlcCAxACAIYQAhBwAYCCAtPiArQmFja2VuZDoAJgUyABsQbm90ZSBvdmVyIAAgCABOBjMgR2VuZXIASwsgSUQKAEUHIC0-IERhdGFiYXNlAFIGNCBJbnNlcnQgcmVjb3JkACEILT4tAIEdDzUgU3VjY2VzcwBnEwCBSAU2IFNlbmQgZW1haWwgd2l0aCBPVFAAgUkJLT4tVXNlcgCBcgc3AEUIIHBhZ2UAKAZjb29raWUK&s=modern-blue" style="width:500px;"/>
</p>

1. The HTML template `register.html` wraps the user's information in JSON format, and sends it through form submission to the frontend handler.
2. The handler function `registerHandler` at frontend parses the form as payload   and sends an HTTP request carrying the payload to the backend server.
3. The function to handle this is `accountsPost` method in `AccountsApiServiceImpl` Class. 
4. The function would create a new `newAnonymousSession` for the newly created user.
5. This function would call the `SessionService` to do the login and create a token for the frontend to set a cookie. 
6. To store the user information to the database, it would parse the `openApi` object to the `account` object so that the information could be stored in the database. 
7. The backend would generate a token on the `TokenService` class. Then, the backend would set it on the response header so that the token could be sent back to the frontend.

### Login
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgTG9naW4KClVzZXItPitGcm9udGVuZDogU3RlcDEAFwcADgggLT4gK0JhY2tlbmQ6U3RlcDIgQ3JlYXRlIHNlc3Npb24KABYHIC0-IERhdGFiYXNlACQFMyBHZXQgdXNlciByZWNvcmQKbm90ZSBvdmVyIABFDDQgVmVyaWZ5IHBhc3N3b3JkCmFsdCBJcyBhY3RpdmUAWAgtPi0AgSEJU3RlcDUgU3VjY2VzcyB3aXRoIGNvb2tpZQCBLgktPi1Vc2VyAIEtBTYgUHJvZmlsZSBwYWdlACINZWxzZSBOb3QgaGF2aW5nIHZlcmlmaWVkIGVtYWlsAHEKAIIaCkhlcmUncwBoBywgYnV0IG5lACkIADoGeQB7CwCBAAUgRQATCmljYXRpb24AgQYFCmVuZAo&s=modern-blue" style="width:500px;"/>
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
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVmlldyBQcm9maWxlIFBhZ2UKClVzZXItPitGcm9udGVuZDogU3RlcCAxIEdldCBwACMHcGFnZSAKABsIIC0-ICtCYWNrACUKMgAjDApub3RlIG92ZXIgAB4IAE8FMyBDaGVjayBjb29raWUKADsHIC0-IERhdGFiYXNlACIGNAB3BXJlY29yZAAeCC0-LQCBGQkAgRwFNQCBPwgAgQ4JLT4tVXNlcgBmBjYAFgk&s=modern-blue" style="width:500px;"/>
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
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgRWRpdCBQcm9maWxlCgpVc2VyLT4rRnJvbnRlbmQ6IFN0ZXAgMSBHZXQgZWRpdCBwACQGIHBhZ2UKAB8ILT4rQmFjawAnCjIALAVhY2NvdW50CgAVBy0-LQBJDzMgQQAcBwBACgBBCAB0BTQAdAVzdGFuZGFyZCB0b2tlbgBFCgCBHQkAgSAFNSBUABoFAIELCi1Vc2VyAIE8BzYAgWMGAIEzDCB3aXRoIENTUkYAUgcAgWcWNyBTdWJtaQCBegYAgV8UAIIeBTgAUw0Kbm90ZSBvdmVyIACCCw45IFZhbGlkYXRlIGNvb2tpZSBhbmQAeAwAgiMJRGF0YWJhc2UAggMGMTAgVXAAMgUAWggAgkITAIMmBjEgU3VjY2VzcwCBcxcxMgCDZwgAgz8G&s=modern-blue" style="width:500px;"/>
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
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVXBkYXRlIHBhc3N3b3JkCgpVc2VyLT4rRnJvbnRlbmQ6U3RlcCAxIEdldCB1AB4OIHBhZ2UKACEILT5CYWNrACkJMgAtBWNyaXRpY2FsIHRva2VuCgAbBy0-AFAOMyBUABoFAEEKLVVzZXI6IAB3BTQgUGFzAGsHAHkJZ2Ugd2l0aCBDU1JGAFYHAIEpEAA4BjUgU3VibWkAgTUIAIEkCysAgSgIAGEGNgCCAwhhY2NvdW50Cm5vdGUgb3ZlciAAGw43IFZhbGkAgjEFY29va2llIGFuZACBURBEYXRhYmFzZQCCOQY4AIJXECBoYXNoAIIFCi0AgmAOOSBTdWNjZXNzAIF7FzEwIFByb2ZpbACCBAYK&s=modern-blue" style="width:500px;"/>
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
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVmVyaWZ5IEVtYWlsCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCBlbWFpbCB2ACMGcGFnZQoAGAgtPkJhY2sAIAljcml0aWNhbCB0b2tlbgoAFQctPgBFClQAFAUAKBdhY2NvdW50AFMLLVVzZXI6AIEXBgB1DCB3aXRoIENTUkYAZAcAgScRU3VibWl0IE9UUACBIgsrAIElCQCBbwcAgVUFCm5vdGUgb3ZlciAAFgphbGlkYXRlIGNvb2tpZSBhbmQAgUUQRGF0YWJhc2UAgh4GcmVjb3JkAC4dT1RQACoUVXAAZAUAOgcAgisJLQCBQAxjY2VzcwCCBhJQcm9maWxlAIMOBg&s=modern-blue" style="width:500px;"/>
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
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVmVyaWZ5IEVtYWlsCgpVc2VyLT4rRnJvbnRlbmQ6IFN0ZXAgMSBHZXQgZW1haWwgdgAqBnBhZ2UKAB8ILT5CYWNrACYKMgArBWNyaXRpY2FsIHRva2VuCgAcBy0-AE4PMyBUABsFADUYNAB4BWFjY291bnQAaAstVXNlcgCBGgc1AIE6BgCBEQwgd2l0aCBDU1JGAHkHAIFFFjYgU3VibWl0IE9UUACBRQsrAIFJCACBewU3AIIeCACBfgUKbm90ZSBvdmVyIAAZDTggVmFsaWRhdGUgY29va2llIGFuZACBbRBEYXRhYmFzZQBTBjkAglQFcmVjb3JkAD8YMTAATgpPVFAAMxgxMSBVcAB4BQBIBwCCZwktAINFCQCDRwYyIFN1Y2Nlc3MAgjYXMTMgUHJvZmlsZQCDYAY&s=modern-blue" style="width:500px;"/>
</p>

- If the user forgets the password, we would send an email to verify the user's identity and allow the user to reset his password.


