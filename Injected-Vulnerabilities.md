This service has many intentionally injected vulnerabilities.  
By default, the vulnerable code is used.  
The fixed code will only be released after the course.  
To switch to the fixed version, please follow the steps below:
- Rename `backend/src/main/resources/mybatis-mappers/account-mapper-fixed.xml` to `backend/src/main/resources/mybatis-mappers/account-mapper.xml`
- Follow the comments in `backend/src/main/java/org/openapitools/api/factories/SingletonIdentityFactory.java` to update the code to switch the different implementations.
- Rename `frontend/template.go.fixed` to `frontend/template.go`.
- Rename `frontend/cookie.go.fixed` to `frontend/cookie.go.fixed`.

*After switching the version, you need to delete the old accounts manually from database because different hash function will be used, and old accounts won't be able to login.*
