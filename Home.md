Welcome to the wiki page of the **Identity Management System**!   
# Introduction
This service is designed for practicing secure coding.  
It provides simple account management, and has intentionally been injected with several vulnerabilities.  
Please do not use this system for production usage!  

# Architecture
![Architecture](./images/architecture.jpg)  
The system is deployed in 3 dockers.  
One for frontend, one for backend, and one for database.    
The frontend docker contains a web server written in Golang. By default, it will listen on port 5000.  
The backend docker contains a RESTful API server written in Java, and a [Hashicorp Vault](https://www.vaultproject.io/)
instance used for storing secrets, such as cookie signing key.     
The last docker contains a MySQL instance.    

For simplicity, the backend server talks to Hashicorp vault using command line, and the Vault instance is run in 
development mode. Please do not use such configuration in real production environment.       

# Before you start
* [Environment Setup](../Environment-Setup)

# Overview
* [Project Sketch](../Project-Sketch)
* [File Hierarchy](../File-Hierarchy)
* [Data Flow](../Data-Flow)

# Hands on the project
* [Compile, Build and Run](../Compile,-Build-and-Run)

If you have any questions, feel free to throw an issue [here](../../issues).
