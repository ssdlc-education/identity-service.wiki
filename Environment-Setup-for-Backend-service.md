Welcome to the identity-backend wiki!
Hi every one, this is the steps you need to follow to set up the environment and run the project.

# Environment setup 
## Install Go environment
### Install Go on Mac
1. Download the [Go Package](https://golang.org/dl/) from the golang website and run the package and follow the directions.
2. You could also install it in the command line in Linux and follow the instructions on the [Golang Official Website](https://golang.org/doc/install).
## Install java environment
The default java download source in Java official website is JDK 12 which may cause some problems when run our environment. You need to install JDK 8 and switch the JDK version to JDK 8 to run our project.
To get [JDK 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html),  
After download the package, follow the instruction to continue install until complete. 
Type "java" in the terminal to ensure that java is installed correctly.
You may need to register an Oracle account to download older version of JDK, this is not complex and please register an oracle account. 

If you have installed another JDK before, you need to switch to JDK 8 to ensure that our project could run properly. 


### Direction of checking and switching JDK version

1. type 
```Shell
java -version 
```
to check the current version of Java.

If the out put is
```Shell
java version "1.8.0_211"
Java(TM) SE Runtime Environment (build 1.8.0_211-b12)
```
The version is correct.

Otherwise you need to configure default JDK version. 
The steps are as follows.
1. check the JDK environment which already installed in your computer.
```Shell
/usr/libexec/java_home -V
```
If  JDK 1.8 exists, we could continue to configure the default JDK.

1. Add environment variable in the bash file. 
open the ```~/.bash_profile``` and add the following command.
```Shell
export JAVA_HOME=`/usr/libexec/java_home -v 1.8`
```

And then execute the following command in the terminal to save the changes.

```Shell
source .bash_profile
```

Run ```Shell java -version``` command again to check whether the JDK has been setup correctly. 

## Install homebrew, maven, and wget incase that you did not install them.
Install homebrew by executing the following command. 

```Shell
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

And then install the maven and wget
```Shell
brew install maven wget
```

Install the openapi tools
```Shell
brew install openapi-generator
```
More information about openapi are as follows: https://openapi-generator.tech/

## Install jetty and sqlite
1. Use homebrew to install the sqlite
```Shell
brew install sqlite
```
2. jetty could be installed and configured by maven automatically.

# Run the project.
## Use your IDE to open our project
We recommend to use IDEA IntelliJ to run our project, unzip our project and open with it with IntelliJ. 
Open the auto import option so that the IDE could import all the settings from maven dependencies automatically.

## Use maven command to run the project
First run ```Shell 
mvn package``` command in the terminal to see if there is anything run when building this project. 
If nothing error happened in the log. Continue to run ```Shell mvn jetty:run``` to start run the project. 



