Welcome to the identity-backend wiki!
Hi every one, this is the steps you need to follow to set up the environment and run the project.

# Environment setup 
## Install Go environment
### Install Go on Mac
1. Download the package from the golang website and run the package and follow the directions.
https://golang.org/dl/
2. You could also install it in the command line in Linux and follow the instructions on the golang official website.
https://golang.org/doc/install
## Install java environment
The default java download source in Java official website is JDK 12 which may cause some problems when run our environment. You need to install JDK 8 and switch the JDK version to JDK 8 to run our project.
To get JDK 8, the source is https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

You may need to register an Oracle account to download older version of JDK, this is not complex and please register an oracle account. 

If you have installed another JDK before, you need to switch to JDK 8 to ensure that our project could run properly. 

### Direction of checking and switching JDK version

1. type 
```
java --version 
```
to check the current version of Java.

## Install jetty and sqlite



