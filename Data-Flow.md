### Create Account
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQ3JlYXRlIEFjY291bnQKClVzZXItPitGcm9udGVuZDogU3RlcCAxACAIYQAhBwAYCCAtPiArQmFja2VuZDoAJgUyABsQbm90ZSBvdmVyIAAgCABOBjMgR2VuZXIASwsgSUQKAEUHIC0-IERhdGFiYXNlAFIGNCBJbnNlcnQgcmVjb3JkACEILT4tAIEdDzUgU3VjY2VzcwBnEwCBSAU2IFNlbmQgZW1haWwgd2l0aCBPVFAAgUkJLT4tVXNlcgCBcgc3AEUIIHBhZ2UAKAZjb29raWUK&s=modern-blue" style="width:500px;"/>
</p>

1. The template `register.html` wraps the user's information in JSON format, and sends it as form submission to the frontend server.
2. The from submission triggers `registerHandler` at frontend, which parses the form data as payload, and sends an HTTP request carrying the payload to the backend server.
3. The HTTP request triggers the backend method `accountsPost` of `AccountsApiServiceImpl` class. The method creates a new `newAnonymousSession` for the newly created user.
4. The method calls low-level methods to insert the record into DB.
5. Once the record is successfully inserted, the `accountsPost` method sends a success message to the frontend.
6. In the meanwhile, the backend sends an one time password(OTP) to the email address which is used during registration.
7. Once the OTP has been verified, the backend initiate a cookie, which will be sent with HTTP header `Set-Cookie` to the frontend.

### Login
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgTG9naW4KClVzZXItPitGcm9udGVuZDogU3RlcDEAFwcADgggLT4gK0JhY2tlbmQ6U3RlcDIgQ3JlYXRlIHNlc3Npb24KABYHIC0-IERhdGFiYXNlACQFMyBHZXQgdXNlciByZWNvcmQKbm90ZSBvdmVyIABFDDQgVmVyaWZ5IHBhc3N3b3JkCmFsdCBJcyBhY3RpdmUAWAgtPi0AgSEJU3RlcDUgU3VjY2VzcyB3aXRoIGNvb2tpZQCBLgktPi1Vc2VyAIEtBTYgUHJvZmlsZSBwYWdlACINZWxzZSBOb3QgaGF2aW5nIHZlcmlmaWVkIGVtYWlsAHEKAIIaCkhlcmUncwBoBywgYnV0IG5lACkIADoGeQB7CwCBAAUgRQATCmljYXRpb24AgQYFCmVuZAo&s=modern-blue" style="width:500px;"/>
</p>

1. The template `login.html` allows user to input the `username` and `password`, which will be sent through form submission to frontend and triggers the `loginHandler` of the frontend.
2. The backend server would create a session by calling the `NewSessionWithPassword` method from `SessionApiServiceImpl` class.
3. The backend server retrieves data from the database and verify the password.
4. Once password is verified, backend server would create a session as well as initiate cookie for the user.
5. The cookie will be returned to the frontend via `Set-Cookie` header in the HTTP request.
6. The frontend stores the cookie in browser cache in case next time of usage. With the user record sent from the backend, the frontend renders the private page and displays it to the user.

### View Private Profile:
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVmlldyBQcm9maWxlIFBhZ2UKClVzZXItPitGcm9udGVuZDogU3RlcCAxIEdldCBwACMHcGFnZSAKABsIIC0-ICtCYWNrACUKMgAjDApub3RlIG92ZXIgAB4IAE8FMyBDaGVjayBjb29raWUKADsHIC0-IERhdGFiYXNlACIGNAB3BXJlY29yZAAeCC0-LQCBGQkAgRwFNQCBPwgAgQ4JLT4tVXNlcgBmBjYAFgk&s=modern-blue" style="width:500px;"/>
</p>

1. User accesses the private profile, and browser sends a request to trigger the `privateHandler` at frontend. If a user has not been logged in, the frontend server will redirect the user to `login.html`.
2. The frontend sends an HTTP request to the backend server with cookie credential being encoded in header named `Cookie`. 
3. Backend server creates a `SessionService`, which validates the cookie and decodes the username from the `subject` field in cookie.
4. Once the cookie is validated, the backend initiates low-level calls to retrieve the private data of the user from DB.
5. The backend wraps up the retrieved info via predefined `OpenAPI` standard, which is returned as an `Account` object in JSON form to the frontend. 
6. Frontend server renders the template `profile.html` with the info received from the backend and displays the private profile page to user.

### Edit Profile:
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgRWRpdCBQcm9maWxlCgpVc2VyLT4rRnJvbnRlbmQ6IFN0ZXAgMSBHZXQgZWRpdCBwACQGIHBhZ2UKAB8ILT4rQmFjawAnCjIALAVhY2NvdW50CgAVBy0-LQBJDzMgQQAcBwBACgBBCAB0BTQAdAVzdGFuZGFyZCB0b2tlbgBFCgCBHQkAgSAFNSBUABoFAIELCi1Vc2VyAIE8BzYAgWMGAIEzDCB3aXRoIENTUkYAUgcAgWcWNyBTdWJtaQCBegYAgV8UAIIeBTgAUw0Kbm90ZSBvdmVyIACCCw45IFZhbGlkYXRlIGNvb2tpZSBhbmQAeAwAgiMJRGF0YWJhc2UAggMGMTAgVXAAMgUAWggAgkITAIMmBjEgU3VjY2VzcwCBcxcxMgCDZwgAgz8G&s=modern-blue" style="width:500px;"/>
</p>

1. User clicks the `edit` button in `profile.html`, which triggers the `editHandler` in frontend server.
2. The frontend sends a request to get the user account for field pre-filling. Cookie credential is carried to the private field.
3. Backend returns the account info to the frontend, which pre-fills the fields to be edited in `edit.html`.
4. The frontend sends a request to get a CSRF token from the backend. 
5. Backend `TokenApiService` would generate a CSRF token and returns to the frontend.
6. Frontend inserts the new CSRF token as a hidden field in HTML template.
7. The user submits the info needed to be changed and click `save`. 
8. Frontend parses the edited information to the backend, with cookie carried in the request header and CSRF token carried as url query.
9. Backend validates both cookie and token. 
10. Once token and cookie are validated, backend makes modifications in the database to update the user info.
11. Once update operation in DB is finished, the backend returns the `Account` info with success response to the frontend.
12. The frontend renders the user's private profile again, but with the updated user info. 

### Update Password:
<p align="center">
<img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVXBkYXRlIHBhc3N3b3JkCgpVc2VyLT4rRnJvbnRlbmQ6U3RlcCAxIEdldCB1AB4OIHBhZ2UKACEILT5CYWNrACkJMgAtBWNyaXRpY2FsIHRva2VuCgAbBy0-AFAOMyBUABoFAEEKLVVzZXI6IAB3BTQgUGFzAGsHAHkJZ2Ugd2l0aCBDU1JGAFYHAIEpEAA4BjUgU3VibWkAgTUIAIEkCysAgSgIAGEGNgCCAwhhY2NvdW50Cm5vdGUgb3ZlciAAGw43IFZhbGkAgjEFY29va2llIGFuZACBURBEYXRhYmFzZQCCOQY4AIJXECBoYXNoAIIFCi0AgmAOOSBTdWNjZXNzAIF7FzEwIFByb2ZpbACCBAYK&s=modern-blue" style="width:500px;"/>
</p>

1. User clicks `Update Password` button in `profile.html`, which triggers the `passwordUpadteHandler` in frontend server.
2. The frontend sends a request to get a CSRF token from the backend. 
3. Backend `TokenApiService` would generate a CSRF token and returns to the frontend. The token is marked as `CRITICAL` and only has 5 minutes life cycle.
4. Frontend inserts the new CSRF token as a hidden field in HTML template.
5. The user submits the new password and click `save`. 
6. Frontend parses the new password to the backend, with cookie carried in the request header and CSRF token carried as url query.
7. Backend validates both cookie and token. 
8. Once token and cookie are validated, backend first hashes the password with a random salt, and they makes update in the database.
9. Once update operation in DB is finished, the backend returns the `Account` info with success response to the frontend.
10. The frontend renders the user's private profile again, but with the updated user info. 

### Verify Email:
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