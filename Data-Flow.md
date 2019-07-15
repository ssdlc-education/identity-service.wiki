![http://www.websequencediagrams.com/?lz=dGl0bGUgQ3JlYXRlIEFjY291bnQKClVzZXItPitGcm9udGVuZDoAGQhhABoHABEIIC0-ICtCYWNrABEUABEHIC0-IERhdGFiYXNlOiBJbnNlcnQgcmVjb3JkABsILT4tAGEKU3VjY2Vzcwpub3RlIG92ZXIgAFgJU2VuZCBlbWFpbCB3aXRoIE9UUACBAgktPi1Vc2VyADcJIHBhZ2UAIQZjb29raWUK&s=modern-blue](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQ3JlYXRlIEFjY291bnQKClVzZXItPitGcm9udGVuZDoAGQhhABoHABEIIC0-ICtCYWNrABEUABEHIC0-IERhdGFiYXNlOiBJbnNlcnQgcmVjb3JkABsILT4tAGEKU3VjY2Vzcwpub3RlIG92ZXIgAFgJU2VuZCBlbWFpbCB3aXRoIE9UUACBAgktPi1Vc2VyADcJIHBhZ2UAIQZjb29raWUK&s=modern-blue)

1. User submits a request to the frontend from browser to create an account.
1. Front end forward the request to the backend.
1. Backend creates the account at the database, and return success to the fronend
1. In the background, backend sends a verification email to the user. **(Not yet implemented)**

![http://www.websequencediagrams.com/?lz=dGl0bGUgTG9naW4KClVzZXItPitGcm9udGVuZDoAEQcACAggLT4gK0JhY2sAFwVDcmVhdGUgc2Vzc2lvbgoAEQcgLT4gRGF0YWJhc2U6IEdldCB1c2VyIHJlY29yZApub3RlIG92ZXIgAD4JVmVyaWZ5IHBhc3N3b3JkCmFsdCBJcyBhY3RpdmUATggtPi0AgQsKU3VjY2VzcyB3aXRoIGNvb2tpZQCBGgktPi1Vc2VyOiBQcm9maWxlIHBhZ2UAHQ1lbHNlIE5vdCBoYXZpbmcgdmVyaWZpZWQgZW1haWwAZwoAgXsKSGVyZSdzAGMHLCBidXQgbmUAKQgAOgZ5AHYLAHoGRQATCmljYXRpb24AgQYFCmVuZAo&s=modern-blue](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgTG9naW4KClVzZXItPitGcm9udGVuZDoAEQcACAggLT4gK0JhY2sAFwVDcmVhdGUgc2Vzc2lvbgoAEQcgLT4gRGF0YWJhc2U6IEdldCB1c2VyIHJlY29yZApub3RlIG92ZXIgAD4JVmVyaWZ5IHBhc3N3b3JkCmFsdCBJcyBhY3RpdmUATggtPi0AgQsKU3VjY2VzcyB3aXRoIGNvb2tpZQCBGgktPi1Vc2VyOiBQcm9maWxlIHBhZ2UAHQ1lbHNlIE5vdCBoYXZpbmcgdmVyaWZpZWQgZW1haWwAZwoAgXsKSGVyZSdzAGMHLCBidXQgbmUAKQgAOgZ5AHYLAHoGRQATCmljYXRpb24AgQYFCmVuZAo&s=modern-blue)

1. User submit a request to the frontend with username and password.
1. Frontend forwards the request to the backend to create a session.
1. Backend gets the account data from database using the username, and verify the password.
1. Once password is verified, backend server would create a session, and initiate cookie for the user.
1. The cookie will be returned to the frontend via `Set-Cookie` header in the HTTP request.
1. The frontend stores the cookie in browser cookie store in case next time of usage. 

**The check of email verification hasn't been implemented.**

![http://www.websequencediagrams.com/?lz=dGl0bGUgVmlldyBQcm9maWxlIFBhZ2UKClVzZXItPitGcm9udGVuZDogR2V0IHAAHAdwYWdlCgATCCAtPiArQmFjawAXEApub3RlIG92ZXIgABYJQ2hlY2sgY29va2llCgAuByAtPiBEYXRhYmFzZQBiBnJlY29yZAAYCC0-LQB9CgCBHwcAdQktPi1Vc2VyAA8K&s=modern-blue](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVmlldyBQcm9maWxlIFBhZ2UKClVzZXItPitGcm9udGVuZDogR2V0IHAAHAdwYWdlCgATCCAtPiArQmFjawAXEApub3RlIG92ZXIgABYJQ2hlY2sgY29va2llCgAuByAtPiBEYXRhYmFzZQBiBnJlY29yZAAYCC0-LQB9CgCBHwcAdQktPi1Vc2VyAA8K&s=modern-blue)

1. Browser sends a request to get the profile page.
1. The frontend sends an HTTP request to the backend server with cookie credential being encoded in `Cookie` header. 
1. Backend server verify the cookie, and get the database record.
1. Backend returns the account data to the frontend
1. Frontend returns the rendered profile page.


![http://www.websequencediagrams.com/?lz=dGl0bGUgRWRpdCBQcm9maWxlCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCBlZGl0IHAAHQYgcGFnZQoAGAgtPitCYWNrACEJYWNjb3VudAoADgctPi0AQApBABUHADIKAC4NdG9rZW4ALwoAeApUABQFAGgKLVVzZXI6AIEyBgCBCQwgd2l0aCBDU1JGAEUHAIE7EVN1Ym1pAIFJBgCBLRUARwwKbm90ZSBvdmVyIACBWQlWYWxpZGF0ZSBjb29raWUgYW5kAGQMAIFsCURhdGFiYXNlOiBVcAArBQBMCACCAxRTdWNjZXNzAIFPEgCDDQcAgmsG&s=modern-blue](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgRWRpdCBQcm9maWxlCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCBlZGl0IHAAHQYgcGFnZQoAGAgtPitCYWNrACEJYWNjb3VudAoADgctPi0AQApBABUHADIKAC4NdG9rZW4ALwoAeApUABQFAGgKLVVzZXI6AIEyBgCBCQwgd2l0aCBDU1JGAEUHAIE7EVN1Ym1pAIFJBgCBLRUARwwKbm90ZSBvdmVyIACBWQlWYWxpZGF0ZSBjb29raWUgYW5kAGQMAIFsCURhdGFiYXNlOiBVcAArBQBMCACCAxRTdWNjZXNzAIFPEgCDDQcAgmsG&s=modern-blue)

1. Browser submits a request to get the page for editing profile page with `Cookie` header.
1. Frontend sends a request to the backend to get the account information with the `Cookie` header.
1. Frontend sends a request to the backend to the backend to get CSRF token.
1. Frontend inserts the new CSRF token as a hidden field in HTML page.
1. The user submits the info needed to be changed and click `save`. 
1. Frontend parses the edited information to the backend, with cookie carried in the request header and CSRF token carried as url query.
1. Backend validates both cookie and token. 
1. Once token and cookie are validated, backend makes modifications in the database to update the user info.
1. Once update operation in DB is finished, the backend returns success. 

![http://www.websequencediagrams.com/?lz=dGl0bGUgVXBkYXRlIHBhc3N3b3JkCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCB1ABgOIHBhZ2UKABsILT5CYWNrACMJY3JpdGljYWwgdG9rZW4KABUHLT4ASApUABQFADUKLVVzZXI6IFBhcwBYBwBmCWdlIHdpdGggQ1NSRgBJBwCBDxFTdWJtaQCBGwgAgQoLKwCBDQkAgV0HYWNjb3VudApub3RlIG92ZXIgAIEvCVZhbGkAggMFY29va2llIGFuZACBLxBEYXRhYmFzZQBGCQCCBAloYXNoAIFdCi0AgQ4MY2Nlc3MAgVcTcm9maWwAgVsGCg&s=modern-blue](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVXBkYXRlIHBhc3N3b3JkCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCB1ABgOIHBhZ2UKABsILT5CYWNrACMJY3JpdGljYWwgdG9rZW4KABUHLT4ASApUABQFADUKLVVzZXI6IFBhcwBYBwBmCWdlIHdpdGggQ1NSRgBJBwCBDxFTdWJtaQCBGwgAgQoLKwCBDQkAgV0HYWNjb3VudApub3RlIG92ZXIgAIEvCVZhbGkAggMFY29va2llIGFuZACBLxBEYXRhYmFzZQBGCQCCBAloYXNoAIFdCi0AgQ4MY2Nlc3MAgVcTcm9maWwAgVsGCg&s=modern-blue)

1. Browser submits a request to get the password update page.
1. The frontend sends a request to get a CSRF token with type `CRITICAL` from the backend. 
1. Because the requested token is marked as `CRITICAL`, backend checks if the account is logged in with 5 minutes, if 
not, return failure. Otherwise, it returns the token  
1. Frontend inserts the new CSRF token as a hidden field in HTML template.
1. The user submits the new password and click `save`. 
1. Frontend passes the new password to the backend, with cookie carried in the request header and CSRF token carried as url query.
1. Backend validates both cookie and token, and check if the account is logged in within 5 minutes.
1. Backend stores the new password to the database, and returns success. 

**This is not yet implemented.**

![http://www.websequencediagrams.com/?lz=dGl0bGUgVmVyaWZ5IEVtYWlsCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCBlbWFpbCB2ACMGcGFnZQoAGAgtPkJhY2sAIAljcml0aWNhbCB0b2tlbgoAFQctPgBFClQAFAUAKBdhY2NvdW50AFMLLVVzZXI6AIEXBgB1DCB3aXRoIENTUkYAZAcAgScRU3VibWl0IE9UUACBIgsrAIElCQCBbwcAgVUFCm5vdGUgb3ZlciAAFgphbGlkYXRlIGNvb2tpZSBhbmQAgUUQRGF0YWJhc2UAgh4GcmVjb3JkAC4dT1RQACoUVXAAZAUAOgcAgisJLQCBQAxjY2VzcwCCBhJQcm9maWxlAIMOBg&s=modern-blue](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgVmVyaWZ5IEVtYWlsCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCBlbWFpbCB2ACMGcGFnZQoAGAgtPkJhY2sAIAljcml0aWNhbCB0b2tlbgoAFQctPgBFClQAFAUAKBdhY2NvdW50AFMLLVVzZXI6AIEXBgB1DCB3aXRoIENTUkYAZAcAgScRU3VibWl0IE9UUACBIgsrAIElCQCBbwcAgVUFCm5vdGUgb3ZlciAAFgphbGlkYXRlIGNvb2tpZSBhbmQAgUUQRGF0YWJhc2UAgh4GcmVjb3JkAC4dT1RQACoUVXAAZAUAOgcAgisJLQCBQAxjY2VzcwCCBhJQcm9maWxlAIMOBg&s=modern-blue)

1. User accesses email verification page. 
1. The backend would return a token. 
1. The frontend sends a request to get a CSRF token with type `CRITICAL` from the backend. 
1. Because the requested token is marked as `CRITICAL`, backend checks if the account is logged in with 5 minutes, if 
not, return failure. Otherwise, it returns the token  
1. Frontend inserts the new CSRF token as a hidden field in HTML template.
1. User enters the email OTP, and click `submit`. 
1. Backend would validate the cookie and token, and update the db record.

**This is not yet implemented.**

![http://www.websequencediagrams.com/?lz=dGl0bGUgRm9yZ2V0IFBhc3N3b3JkCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCBmACAGcAAfByBwYWdlCgAbCC0-LVVzZXI6AEQIABgOAD8RU3VibWl0IGVtYWlsADISRW1haWwgdmVyaWZpY2F0aW9uADAXVgAXDGNvZACBBAwrQmFjawAcCnkAZgcADwctPitEYXRhYmFzZQCBWAZhY2NvdW50IHJlY29yZAoAFQgtPi0APwlSABUGbm90ZSBvdmVyIABYCmFsaWRhdGUAgSYOAIEMBQBnCQBlClVwACcFAGMHAIEICS0AghMMY2Nlc3Mgd2l0aCBjb29raQCBRBZHZXQgY3JpdGljYWwgdG9rZW4AOhVUABUFAIMaEQCDaAggdQCBCwZwYWdlAG0GAEUGAIN1EU5ldwCDdQoAHgsAgmEUAIFeBwCEJggAghkdAIErDwCCGREAPAkAghEbAIR4EgARCA&s=modern-blue](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgRm9yZ2V0IFBhc3N3b3JkCgpVc2VyLT4rRnJvbnRlbmQ6IEdldCBmACAGcAAfByBwYWdlCgAbCC0-LVVzZXI6AEQIABgOAD8RU3VibWl0IGVtYWlsADISRW1haWwgdmVyaWZpY2F0aW9uADAXVgAXDGNvZACBBAwrQmFjawAcCnkAZgcADwctPitEYXRhYmFzZQCBWAZhY2NvdW50IHJlY29yZAoAFQgtPi0APwlSABUGbm90ZSBvdmVyIABYCmFsaWRhdGUAgSYOAIEMBQBnCQBlClVwACcFAGMHAIEICS0AghMMY2Nlc3Mgd2l0aCBjb29raQCBRBZHZXQgY3JpdGljYWwgdG9rZW4AOhVUABUFAIMaEQCDaAggdQCBCwZwYWdlAG0GAEUGAIN1EU5ldwCDdQoAHgsAgmEUAIFeBwCEJggAghkdAIErDwCCGREAPAkAghEbAIR4EgARCA&s=modern-blue)

- If the user forgets the password, we would send an email to verify the user's identity and allow the user to reset
his password.

**This is not yet implemented.** 
