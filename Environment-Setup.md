The following are the steps you need to follow to set up the environment and run the project.

# Install Dependencies

It's suggested you try to install the dependencies directly.  
But if you meet some problems, we also provide a VM appliance to lower the configuration overhead. Related details can be found [here](./Virtual-Machine).

## Git
We need git to clone the project. Alternatively, you can directly down the zip archive from the github repository.  
Please follow the steps [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to install git.  
Check if git command line is working.  
```Shell
git --version
```

## Docker and Docker Compose
Go to [Docker CE](https://docs.docker.com/install/) website.  
Follow the steps to install docker for your operating system.  
Then, install [docker compose](https://docs.docker.com/compose/install/).  
Notice that for Windows versions older than 10, you may need to install docker toolbox instead, which will install Docker inside a virtual box VM. Using docker toolbox is also an option if you want to use VT-x, since directly installing Docker on Windows will turn on Hyper-V, and will prevent you from using VT-x. (see [here](https://www.reddit.com/r/Windows10/comments/52diie/why_does_enabling_hyperv_disable_vtx_and/))    

> The above should be all the dependencies you need to install.  
> The followings are optional but suggested dependencies.  

## Golang
We will build the golang code inside a docker, so it's not needed to install golang directly.  
But if you want your IDE to have the correct code-complete function, you may follow the steps below to install golang.   
1. Download [Golang](https://golang.org/dl/) package from official release and install following the directions.
2. As an alternative, Golang can be installed by command line instructions:

```Shell
brew install go # MacOS Homebrew
sudo apt-get install golang-go # Ubuntu
```
If you meet problems on Ubuntu, check [this page](https://github.com/golang/go/wiki/Ubuntu).  
If you are using Mac, and don't have Homebrew, see the instructions [here](https://brew.sh/).  

Remember to check whether `$PATH` is correctly set. 

Run the following command to check if Golang package has been successfully installed.

```Shell
go env
```

Instructions for various platforms are documented at the [Golang Official Website](https://golang.org/doc/install). 

## JDK
The java code will be built inside a docker, so you don't need to install JDK directly.  
But to enable code completion in your IDE, you may still need to install JDK.  
It's suggested to use JDK 8. Newer versions may have compatibility issues.
Download and install [JDK 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).      
Note that you may need to register for an Oracle account to download the older version of JDK.  
On Windows, you may need to manually update your `Path` environment variable.  
See [here](https://www.javatpoint.com/how-to-set-path-in-java).  

### Check JDK Version

Run the following command to check your current Java version.

```Shell
java -version 
```

If the output is `1.8.X_XXX`, the default JDK version is correct. Otherwise, you need to change default JDK to JDK 8.  

On Windows, update your `Path` environment variable to use the directory of the correct JDK.  
For Mac or Linux, follow the steps below:  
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

Run ```java -version``` again to check whether the default JDK has been set up correctly.   

## IntelliJ
IntelliJ is an IDE for Java and other languages.  
Download IntelliJ [here](https://www.jetbrains.com/idea/download/). Choose community edition.  
After installing the IDE, you can download the [Golang plugin](https://plugins.jetbrains.com/plugin/9568-go) so that it can understand Golang. (Please choose the correct one for your IDE version)     
Open IntelliJ. Go to `Preferences`.  
![InstalliJ Plugin](./images/intellij_plugin.png)  
You can use IntelliJ to open the projects. (Use "Open" instead of "Import") . 
Please open the subdirectories instead of the repository of the root. E.g. "backend", "frontend".

# Get the Code

```Shell
git clone https://github.com/verizon-media-2019-ais3/identity-service.git
cd identity-service
```
Or, you can download the zip archive of the [repository](https://github.com/verizon-media-2019-ais3/identity-service.git) directly.

It uses dockers to run the services.  
Change your working directory to the downloaded repository, and build the services.  
```
docker-compose build
```
If it fails with an error message like 
```
INSTALL FAILED: Insufficient free disk space
```
, it may be because the docker overlay occupies the space.  
Try to stop the services and prune the unused containers:
```
docker-compose down
docker container prune
```
If it fails with a message like
```
ERROR: Couldn't connect to Docker daemon at http+docker://localhost - is it running?
```
See [here](https://techoverflow.net/2019/03/16/how-to-fix-error-couldnt-connect-to-docker-daemon-at-httpdocker-localhost-is-it-running/).  
If it fails with an error message like:
```
WARNING: The HOME variable is not set. Defaulting to a blank string.
```
It means you haven't set the `HOME` environment variable, which is used in the `Dockerfile`.  
You may follow the steps below to set the environment variable or update the `Dockerfile` to remove the usage of the variable.  
The usage is optional. It's just to speed up your maven build when you re-build your docker image.    
On Unix or Mac,
```
export HOME=~
```
On Windows, 
```
setx HOME %UserProfile%
```
, open a new command prompt, and type
```
echo %HOME%
```
You should see the path to your home directory.
# Run the Services
```
docker-compose up -d
```
Run the backend service:
```
docker-compose exec identity-backend mvn clean jetty:run
```
The server will listen on port 8080.  
Optionally, in another terminal, you can get the mysql shell of the backend database service.
```
docker-compose exec identity-db mysql -uidentity -pinsecure_password --database=identity
```
In yet another terminal, you can build and run the frontend service:
```
docker-compose exec identity-frontend go run .
```
It will listen on port 5000, and connect to backend via `identity-backend:8080`  
It's the same as running it with  
```
docker-compose exec identity-frontend go run . --port 5000 --backend identity-backend:8080
```
Then you can use your browser to open http://localhost:5000, and you should see the page of the identity system.  
When you are done, stop the container.
```
docker-compose down
```
