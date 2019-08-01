Welcome to the wiki page of the **Extremely Simple Identity Service**!   
# Introduction
This service, Extremely Simple Identity Service (ESIS), is created for the Secure Software Development Lifecycle (SDLC) class to demonstrate how to build security in the Software Development Lifecycle. It provides simple account management service. Vulnerabilities were injected into the code for the course. Please do not use this system for production usage!

Before the class (8/1/2019 9am-12pm), AIS3 students *MUST* complete the following exercises:  
1. Build and trace the code  
1. Identify and correct vulnerabilities in the code

We will discuss some of these vulnerabilities during the class. However, due to the time constraint, there won’t be time to complete these prerequisites in the class. Please make sure that you complete them before the class. 

If you have any questions, please raise them [here](../issues).  
If you want to get more information about security related career, please contact Ty Lee
- tylee@verizonmedia.com
- Line ID: tairjilee

# Architecture
![Architecture](./images/architecture.jpg)  
The system is deployed in 3 dockers.  
One for frontend, one for backend, and one for database.    
The frontend docker contains a web server written in Golang. By default, it will listen on port 5000.  
The backend docker contains a RESTful API server written in Java, and a [Hashicorp Vault](https://www.vaultproject.io/)
instance used for storing secrets, such as cookie signing key.     
The last docker contains a MySQL instance.    

For simplicity, the backend server talks to Hashicorp vault using the command line, and the Vault instance is run in development mode. Please do not use such configuration in a real production environment.       

# Getting Started
* [Environment Setup](./Environment-Setup)

# Overview
* [Backend Design](./Backend-Design)
* [Data Flow](./Data-Flow)
* [Injected Vulnerabilities](./Injected-Vulnerabilities)

