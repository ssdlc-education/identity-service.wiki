The following are the steps you need to follow to set up the environment and run the project.

### Install Go
1. Download [Golang](https://golang.org/dl/) package from official release and install following the directions.
2. As an alternative, Golang can be installed by command line instructions:

```Shell
brew install go # MacOS Homebrew
sudo apt-get install go # Ubuntu
```
If you dont have Homebrew, install it by running the following command.

```Shell
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Remember to check whether `$PATH` is correctly set. 

Run the following command to check if Golang package has been successfully installed.

```Shell
go env
```

Instructions for various platforms are documented at the [Golang Official Website](https://golang.org/doc/install). 

### Install JDK
The default java download source in Java official website is JDK 12, which may have some compatibility issues. You need to install JDK 8 and switch the JDK version to JDK 8 to build the project.

Download and install [JDK 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). Run

Note that you may need to register for an Oracle account to download the older version of JDK.

### Check JDK Version

Run the following command to check your current Java version.

```Shell
java -version 
```

If the output is `1.8.X_XXX`, the default JDK version is correct. Otherwise, you need to change default JDK to JDK 8. 

List all the JDKs installed on your local machine.

```Shell
/usr/libexec/java_home -V
```

If JDK 1.8 exists, you could continue to configure the default JDK. 

Add `JAVA_HOME` to bash profile.

```Shell
echo 'export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)' >> ~/.bash_profile
source ~/.bash_profile
```

Run ```java -version``` again to check whether the default JDK has been setup correctly. 

### Install Maven and OpenAPI
Install the maven and OpenAPI by running the following command.

```Shell
brew install maven
brew install openapi-generator
```

We use OpenAPI as the interface to set up the communication standard between the frontend and backend. To get a taste about how it works, see this [tutorial](https://app.swaggerhub.com/help/tutorials/openapi-3-tutorial) about OpenAPI 3.0.

### Install SQLite
```Shell
brew install sqlite3
```
You may run `sqlite3 newname.db` to create a new database to play around. A brief SQLite tutorial can be found [Here](https://www.tutorialspoint.com/sqlite/).