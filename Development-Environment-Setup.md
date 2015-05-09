# Introduction
This document describes how to setup the Development environment! It may take a bit of time but its one time setup.

## Download the JDK 
Download the JDK on to the system from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html). The version I am referring is JDK 1.7. Any version should be fine.

## Setup the JAVA_HOME path variable

### On Windows

### On Mac

Just go to the terminal and type java you should be able to see some information if the path is setup correctly.

## Download the Eclipse
Download the Eclipse IDE from [here](http://eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/lunar) The version I use is LUNA version. Any version should be fine.

## Setup the Proxy for eclipse (Optional)
Navigate to File -> Preferences -> General -> Network Connections on MAC
Navigate to Help -> Preferences -> General -> Network Connections on Windows

![NETWORK_CONNECTIONS](https://cloud.githubusercontent.com/assets/6482380/7551633/3591e6f8-f6ae-11e4-862c-1b3c71be3419.png)

Select Manual and setup the username, password, proxy URL and port
![ECLIPSE_NETWORK_SETUP](https://cloud.githubusercontent.com/assets/6482380/7551632/3587ec52-f6ae-11e4-846d-65f3a53f3fbb.png)

> This setup is enough to get start with the Java Development.


## Integrating Maven with Eclipse

Step #1: Download the MAVEN REPO from [here](https://maven.apache.org/download.cgi). The current version I am using is 3.3.3. I prefer downloading the .zip version as we can directly export the path.

Step #2: Setup the MAVEN_HOME path variable

Step #3: (Optional) Check if the path is set correctly.
```txt
> maven --version
```
if it shows the current version, then its success :)

Step #4: Download the m2e plugin for eclipse
Navigate to Help -> Eclipse Market Place -> Type  -> Click Nodeclipse Maven and search. install Nodeclipse Maven plugin

![](https://cloud.githubusercontent.com/assets/6482380/7551705/10221fe8-f6b1-11e4-905f-ba34fc83e12a.png)

Step #5: (Optional) Just create a sample Maven Java Project and check 

## Integrating Gradle Plugin

Step #1: Download Gradle from [here](https://gradle.org/downloads/)

Step #2: Setup GRADLE_HOME path

Step #3: Adding the gradle plugin to eclipse
Navigate to Help -> Install new Software and type the following address  http://dist.springsource.com/release/TOOLS/update/e4.2
![](https://cloud.githubusercontent.com/assets/6482380/7551804/cbe8e250-f6b3-11e4-8662-74aa7732bf0e.png)

Step #4: Select the following plugins and click next and install!
![](https://cloud.githubusercontent.com/assets/6482380/7551813/0834f208-f6b4-11e4-8c3e-3074ee303478.png)

Step #5: (Optional)You should be able to see the option to create a Gradle Project in New Project option
![](https://cloud.githubusercontent.com/assets/6482380/7551814/0e689382-f6b4-11e4-84da-61201e6cac53.png)

Step #6: If there is no wrapper to the gradle then configure the eclipse to the Gradle that is installed in Step #1
