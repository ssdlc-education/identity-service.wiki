This service has many intentionally injected vulnerabilities.  
By default, the vulnerable code is used.  
To switch to the fixed version, please follow the steps below:
- Rename `backend/src/main/resources/mybatis-mappers/account-mapper-fixed.xml` to `backend/src/main/resources/mybatis-mappers/account-mapper.xml`
- Follow the comments in `backend/src/main/java/org/openapitools/api/factories/SingletonIdentityFactory.java` to update the code to switch the different implementations.
