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
After download the package, follow the instruction to continue install until complete. 
Type "java" in the terminal to ensure that java is installed correctly.
You may need to register an Oracle account to download older version of JDK, this is not complex and please register an oracle account. 

If you have installed another JDK before, you need to switch to JDK 8 to ensure that our project could run properly. 


### Direction of checking and switching JDK version

1. type 
```
java -version 
```
to check the current version of Java.

If the out put is
```
java version "1.8.0_211"
Java(TM) SE Runtime Environment (build 1.8.0_211-b12)
```
The version is correct.

Otherwise you need to configure default JDK version. 
The steps are as follows.
1. check the JDK environment which already installed in your computer.
```
/usr/libexec/java_home -V
```
If  JDK 1.8 exists, we could continue to configure the default JDK.

1. Add environment variable in the bash file. 
open the ```~/.bash_profile``` and add the following command.
```
export JAVA_HOME=`/usr/libexec/java_home -v 1.8`
```


## Install jetty and sqlite



