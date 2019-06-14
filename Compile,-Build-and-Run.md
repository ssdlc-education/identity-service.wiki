# Compile, Build, Run.
The following are the steps for setting up the environment and run the project.

### Get the code

```Shell
git clone https://github.com/verizon-media-2019-ais3/identity-backend.git
cd identity-backend
```

### Compile and Build
Clean the generated files created by the previous build.

```Shell
mvn clean
```

Rebuild the package.

```Shell
mvn package
```

The generated files will be store at the `target/` directory. 

### Run the Service
```mvn jetty:run``` 

To simply, you can run in one command:

```Shell
mvn clean package jetty:run
``` 

We recommend using IDEA IntelliJ to run our project. Open the auto-import option so that the IDE could import all the settings from maven dependencies automatically.

