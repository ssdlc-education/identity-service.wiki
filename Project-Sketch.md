### Project Design Sketch
We split the identity management service into four parts:  
* **User**: the HTML page that is directly viewed by and interacts with user.   
* **Frontend**: a frontend server is written in Go that is in charge of rendering the HTML pages to user, parse data sent from user, and pass the data to the backend server.   
* **Backend**: a backend server is written in Java that is in charge of validating and manipulating the data sent from frontend, and interacts with a database.  
* **Database** an SQLite database that stores the user record, with read/write access grant to the backend.

### Communication API
To ease the communication between the frontend and backend server, here we use OpenAPI to define the data structure for such communication. You can define the openapi by editing the swagger config file `identity-backend/src/main/resources/api.yaml`. For instance: 
   
```
/accounts:
    post:
      summary: Create an account.
      description: |
        Create an account, and issue cookie credential.
        Initially, the account is in inactive state, user need to email verification to activate it.
        The issued cookie will be returned with "Set-Cookie" header.
      requestBody:
        content:
          'application/json':
            schema:
              $ref: '#/components/schemas/AccountApi'
      responses:
        '201':
          description: The account is created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AccountApi'
        '400':
          description: Invalid request.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        ...
```
defines the handler of the POST request sent from the frontend server with url ending with `/accounts`. The requestBody can be a customized data structure, such as `AccountApi` defined later in the `api.yaml` config file:    

```
AccountApi:
      type: "object"
      properties:
        username:
          type: "string"
          pattern: '^[A-Za-z0-9_-]{1,30}$'
        firstName:
          type: "string"
          pattern: '^[A-Za-z]{1,20}$'
        lastName:
          type: "string"
          pattern: '^[A-Za-z]{1,20}$'
        ...
```

which parses the JSON data sent from frontend into an instance of `AccountApi`. OpenApi can automatically generate the getter, setter, and other methods like to string to our customized class `AccountApi`, which can be viewed in the `identity-backend/target/generated-sources/openapi/src/gen/java/main/org/openapitools/model/AccountApi.java` after executing `mvn package`.

