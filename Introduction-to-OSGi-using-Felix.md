# Introduction

This write-up introduces the different concepts of OSGi using Felix container using hello world examples that can be extended based on the software needs. 

# What is OSGi ?
* OSGi stands for Open Source Gateway initiative
* OSGi is a specification that describes a modular system and a software service platform by implementing a Dynamic Component Model, by allowing the services to plug and play fashion without restarting the JVM.
* Its implemented for Java Platform
* Eclipse is a best example, the different plugins(aka services) can be applied to the eclipse IDE without restarting the IDE
* More about OSGi can be found [here](http://www.osgi.org/Main/HomePage)

# Why OSGi ?
* Modularization of code
* Plug and Play of services
* Reduced Complexity
* CLASSPATH Resolution
More info [here](http://www.osgi.org/Technology/WhyOSGi)
* Some interesting conversation on [Stack-Overflow](http://stackoverflow.com/questions/106222/what-does-osgi-solve)

# Whats is Felix ?
* As mentioned, OSGi is a specification. Felix is *implementation* of this specification.
* Felix is a basic building block, all the other flavors of OSGi are build on Felix
* Felix is a container. All the services are deployed onto the container which in turn run them
* Its an Open Source software
* Other flavours of OSGi are [Apache Aries](http://aries.apache.org/),[Apache ACE](http://en.wikipedia.org/wiki/Apache_ACE), [Knopflerfish] (https://www.knopflerfish.org/), [Equinox]  (https://eclipse.org/equinox/), [Apache Karaf] (http://karaf.apache.org/)

## Modularization of code
* Through OSGi its possible to modularize the software function by exposing only those functions that are needed by the other components and hiding the others.
* It provides Data Abstraction to a very high degree
* More on this can be seen on Bundles

## Plug and Play of services
* Through OSGi its possible to start and stop the bundle at runtime and the system can automatically decide.
* Its possible to even update the bundle on the fly!

## Reduced complexity
* By breaking the whole software into chunks and with the modularization feature, the complexity can be reduced drastically and can be made simple by exposing the functions that are only needed by the other services.
* Maintenance cost can be lower as the service can be independently deployed.

## Classpath Resolution
One of the most important features of the OSGi is the *Classpath Resolution*. Lets dig deep into it!

Consider a simple HelloWorld Program.
``` java
package com.vijet.osgisample.helloworld;

/**
* Sample Hello World Program
*/
public class HelloWorld {

	public static void main(String[] args) {
		System.out.println("Hello World");
	}

}
```

When we compile the code, the JVM compiler compiles the code and converts the .java file to .class files that contains the ByteCode. We can run this file from the console by typing java HelloWorld (Assuming we have set the JAVA_HOME path variable). What happens internally ?

When we type java HelloWorld, the JVM first resolves the class path. Classpath contains all the files that are needed for the JVM to compile the program. For this purpose it asks the class loader to load the relevant files (By default, the java uses the BOOTSTRAP CLASS LOADER to load the files. This class loader is the default class loader and developers can extend this class loader to there needs). The class loader first checks if the class is already loaded into the JVM. There can be only one class loaded into the JVM.

By default, the general form for running the program is 

```txt
// Assuming JAVA_HOME is set
<Foleder>> java <classpath> HelloWorld
```

The JVM looks for the classes in the rt.jar (This jar is pre shipped with JRE and it contains most of the java classes such as System, java.lang.Object etc..). So when we type the java HelloWorld, the jvm checks if System class is been already loaded by some other program. If its loaded then the same instance is used, if not then it will load it freshly. If the class loader is not able to load the file from the rt.jar then it looks for other folders that are attached to the class path. If it finds the corresponding classes that its looking for then it stops the forward scan and loads the class. If the Class loader is not able to locate the file after searching all the folders on the class path, it will throw the ClassNotFoundException and exit.

```txt
C:\> java lib1.jar lib2.jar MyProgram.class // Assume it has a class called MyClass.java
``` 

Consider a above example. When we run the program, the class loader try to locate the <myPackageName>.MyClass file in all the packages of rt.jar. As it does not find the class there. It will try to locate the file in lib1.jar as it comes first in the list of class path. If the MyClass is present in the lib1.jar it will load the class and skip further resolution. If the class is not found in the lib1.jar, it will scan lib2.jar for the file and continues the process. After trying to locate the file in all the folders of the class path if it does not finds the class, it will throw the famous ClassNotFoundException. 

So under JVM, its only the bootstrap class loader that loads the files. So all the classes that are loaded into the JVM, will be identified uniquely based on the <packageName><Classname><ClassLoader>. This triplet is a Unique identifier for any class.

If one class is loaded from one Class loader and other class is loaded from another Class loader then if we try to cast one class to another then it will throw the class cast exception.

Example:


```java
package com.vijet.osgisample.helloworld;

public interface IHelloWorld {
	public void sayHello();
}

```

```java
package com.vijet.osgisample.helloworld;

public class HelloWorld implements IHelloWorld {

	public void sayHello() {
		System.out.println("Hello World");
	}

}


```

Lets assume we have made a jar (HelloWorld.jar) of these two files and shipped.

```java
package com.vijet.osgisample;

import com.vijet.osgisample.helloworld.HelloWorld;
import com.vijet.osgisample.helloworld.IHelloWorld;

public class HelloWorldStartUpWithBootStrapClassLoader {
	public static void main(String[] args) {
		IHelloWorld helloWorld = new HelloWorld();
		helloWorld.sayHello();
	}
}
```

```java
package com.vijet.osgisample;

import com.vijet.osgisample.helloworld.HelloWorld;
import com.vijet.osgisample.helloworld.IHelloWorld;

public class HelloWorldStartUpWithCustomClassLoader {
	public static void main(String[] args) {
		IHelloWorld helloWorld = new HelloWorld();
		helloWorld.sayHello();
	}
}
```

When we run the first file java -jar HelloWorld.jar HelloWorldStartUpWithBootStrapClassLoader.class,the JVM looks the file com.vijet.osgisample.helloworld.HelloWorld in the JVM if its already loaded. As its not loaded the bootstrap class loader scans the rt.jar to look for class com.vijet.osgisample.helloworld.HelloWorld. It does not find any class so it scans the class path under HelloWorld.jar. It finds the class so it loads that class into the JVM. So the class that is loaded in the JVM and it will have the id (com.vijet.osgisample.helloworld.HelloWorld.BootStrapLoader), and the program finishes successfully.

Now if we write a custom class loader and configure the program to use the custom class loader, then when we type java -jar HelloWorld.jar HelloWorldStartUpWithCustomClassLoader.class, then the JVM looks for the file com.vijet.osgisample.helloworld.HelloWorld in the JVM if its already loaded. As the File is already loaded, it will load the same class that is been loaded by the Bootstrap class loader, the reference of that class is given to this program. When the program tries to create a object, it will throw "ClasscastException" as the class loader are different even though the class is same!

So to summarise, this problem might arise commonly in OSGi. 

> _In OSGi, each bundle is associated with the different Class loader._


## Working with Felix

### Setting up the development Environment
As the development is based on the Java platform, we can use Eclipse IDE to build the services. The Osgi components can be built manually using eclipse or using the build tools like Maven, Gradle etc.

This information is documented [here](https://github.com/vijetb/felix/wiki/Development-Environment-Setup).

### Bundle
* Bundles are the integral part of the OSGi framework
* Bundles are nothing but normal java jar files. The only difference is that, they have some additional information about the jar, that the OSGi containers will understand. The JVM just ignore these parameters.
* Every jar/ bundle has a description file called MANIFEST.MF under the jar that contains description about the jar/bundle. This MANIFEST.MF file contains the description in terms of KEY,VALUE pairs. The keys are usually referred as _"BUNDLE-HEADERS"_.

For Example
When I built a jar from the eclipse it had some MANIFEST.MF file looks like this

``` txt
 Manifest-Version: 1.0
 Built-By: Vijet
 Build-Jdk: 1.7.0_45
 Created-By: Apache Maven 3.2.1
 Archiver-Version: Plexus Archiver
```

When we build a bundle the information in the MANIFEST.MF looks like this

``` txt
Manifest-Version: 1.0
Export-Package: com.bosch.logging;version="1.0.0";uses:="org.osgi.framework"
Implementation-Title: Felix-HelloWorld-Sample
Bundle-Classpath: .,org.osgi.core-1.4.0.jar,org.osgi.compendium-5.0.0.jar,logback-classic-1.1.2.jar,logback-core-1.1.2.jar,slf4j-api-1.7.6.jar
Implementation-Version: 1.0.0
Tool: Bnd-2.1.0.20130426-122213
Bundle-Name: FelixHelloWorld
Created-By: 1.7.0_45 (Oracle Corporation)
Bundle-Version: 1.0.0
Bnd-LastModified: 1421909485000
Embed-Transitive: true
Bundle-ManifestVersion: 2
Bundle-Activator: com.vijet.osgisample.HelloWorldActivator
Bundle-SymbolicName: Felix-HelloWorld-Sample
Import-Package: org.osgi.framework;version="[1.5,2)", javax.naming, org.xml.sax, javax.xml.parsers, org.xml.sax.helpers, org.xml.sax.ext

```
* As we can see, the MANIFEST.MF file in the jar contains some additional information that will be understood by the container and reacts to it.
* Once we deploy the bundle on to the container, the container unpacks the bundle, reads the MANIFEST.MF file and try to understand it by looking for some of the predefined tags that are understood by the container. If the container finds those tags it will identify it as a Bundle and process it. If the container didn't find the tags that its looking for, it will just ignore this Bundle.

> All bundles are jar, but all jars are not bundles!!!

### Description of the Bundle-Headers
A list of headers can be found at this [link](http://wiki.osgi.org/wiki/Category:Manifest_Header). There are two kinds of Headers:
* Mandatory Headers - 
These headers are required by the container to recognize the jar as the bundle. If these headers are not present then bundle is considered as a jar.
* Optional Headers - 
These headers are not mandatory. These may be given for the developers to understand some information about the bundle or some version information.

1. Bundle-SymbolicName
This name refers to the id of the bundle. Inside the container the Bundle-SymbolicName needs to be unique. Its a _MANDATORY_ header for a Bundle. Its a normal String that defines the bundle.

``` txt
Bundle-SymbolicName: Felix-HelloWorld-Sample
..

```

2. Bundle-Version
This header defines the version of the bundle. Its a String parameter that defines the Version. Its required as the different services can be depending on different versions of the Bundles. Ideally its of the form << MAJOR >>.<< MINOR >>.<< PATCH >>. Its also a mandatory Field for a jar to be identified as a Bundle in OSGi environment.

``` txt
...
Bundle-Version: 1.0.0
...

```

_NOTE:_
* These are the only two mandatory headers for a jar to be identified as Bundle.
* Its the combination of *Bundle-SymbolicName and Bundle-Version* that uniquely identifies a Bundle

3. Bundle-Activator
This header defines the starting point for the bundle. Its like the describing the Class that contains the main method. The fully qualified name should be mentioned. If the container is not able to locate the class it throws the exception. Only one class can be given as the Activator.
There are different ways of starting the Bundle, using Bundle-Activator is one of the ways.
``` txt
...
Bundle-Activator: com.vijet.osgisample.helloworld.HelloWorldActivator
...

```

4. Bundle-ActivationPolicy
This header defines how the bundles should be started. The possible values for this are currently only one "lazy", which means the bundle will be activated only when it receives a request. If we don't specify this header it will activated as soon as its started.
``` txt
...
Bundle-ActivationPolicy: lazy
...
```

5. Bundle-Category
This header defines the category of the Bundles for Human Consumption. Not that much useful for the container.
``` txt
...
Bundle-Category: under Development| Buggy 
...
```
6. Bundle-ClassPath
This header instructs the Container to look for the classes at the path specified by the Bundle-Classpath to locate the classes to load. By default it value is . (root). More info have a look at Bundle classpath Resolution section.
``` txt
...
Bundle-ClassPath: .,abc.jar,mycustomjar.jar
...
```

7. Bundle-ContactAddress
Human Readable description of the Bundle that describes the developer of the Bundle or the organisation.
Not that much use for the container.
``` txt
...
Bundle-ContactAddress: bvijet@gmail.com
...
```

8. Bundle-Copyright
Human Readable Description of the Bundle. Not that much use for the container.
``` txt
...
Bundle-Copyright: Copyright  information..
...
```

9. Bundle-Description
This header gives the Description of the Bundle for Human Consumption. Not that much use for the container.
``` txt
...
Bundle-Description: Bundle Logging the persistence framework
...
```

10. Bundle-DocURL
This header gives the Description of the Document URL. Not that much use to the container.
``` txt
...
Bundle-DocURL: https://github.com/vijetb/felix/wiki/
...
```

11. DynamicImport-Package
This header instructs the container to look for the packages that are specified to locate dynamically during runtime rather than compile time. This header is under confusion and I believe it will be removed. Try not to use this header
``` txt
...
DynamicImport-Package: com.sql.*
...
```
What its instructing to the Container is that, when the container is looking for the class, it checks from each of the bundles who are exporting this classes. If any of the components are able to resolve it then it resolves this bundle. There is a chance of getting MethodNotFoundException if the bundle under resolution gets some other reference due to dynamic import if something its not expecting. 
Example: here are are instructing the container that, the bundle does know who is providing me a SQL connection, i dont mind mySQL, Oracle or any other connection. I will be able to use it. If there are some methods that are there in mySQL and are not there in Oracle and if the resolving bundle refers to MySql instead of Oracle, then the bundle under resolution can not find some of the methods and can fail.

12. Export-Package
This header instructs the container what all packages are going to be exposed from the current bundle. This is optional header. The bundle can also specify how to expose a particular class rather than the whole package. More infomation regarding exposing the bundle can be found here.

(Also read Import-Package tag)
``` txt
...
Export-Package: com.vijet.osgisample.helloworld
...
```
This header instructs the container that all the classes that are present under the package _com.vijet.osgisample.helloworld_ will be exposed to other bundles.

13. Fragment-Host
Its possible for a single bundle to combine its child bundles into one and expose all the functionality once (although its against the advantages of OSGi, the option is still there). During such case, its possible for the child bundles to define there parent as the host bundle and this is possible using this tag. 

Try not to use this tag unless its absolutely necessary as it can cause some confusion.

``` txt
...
Fragment-Host: com.vijet.osgisample.helloworld
...
```

14. Bundle-Icon
This header instructs the container to provide the icon for the bundle. This is optional and not usually used.

``` txt
...
Bundle-Icon: http://www.example.com/sampleIcon.png
...
```

15. Import-Package
This is an important Header which is usually observed in all the OSGi bundles. This header instructs the container to check if there are any services deployed in the container who are providing these packages. This is necessary when the bundles are depending on some of the classes that needs to be imported by other packages. Multiple packages can be specified by separating the list by ','.

More information on this can be found here(Link will go here).

``` txt
...
Import-Package: com.vijet.osgisample.helloworld
...
```

16. Import-Service
This header is used to refer to a service bundle statically. I think this header is now deprecated and should not be used further.

17. Bundle-License
This header specifies the License under which this bundle can be used. Human readable description, not much useful for the container.

``` txt
...
Bundle-License: Apache-license
...
```

18. Bundle-Localization
This bundle header can inform the container to pick up the respective the properties file depending on the locale. Not used usually.

``` txt
...
Bundle-Localization: path/to/localfile
...
```

19. Main-Class
This header is not a OSGi specification. This is not read by the OSGi Container.

20. Bundle-ManifestVersion
This header is optional and just indicates the which specification is being used. By default its value is 2.

``` txt
...
Bundle-ManifestVersion: 2
...
```

21. Bundle-Name
This header gives the Name to the bundle. In earlier versions of the OSGi this header was used as the identifier of the bundles. Current versions use Bundle-SymbolicName as a identifier.

``` txt
...
Bundle-Name: HelloWorld - An OSGi service that exposes a HelloWorld Service.
...
```

22. Bundle-NativeCode
This header is for human consumption and it has nothing to do with the OSGi container. It just specifies which are the native code or libraries that are being used by the bundle. OSGi container just ignores this header.


23. Provide-Capability
This bundle header is some what similar to Export-Packages. This header gives the information about the bundle as a whole. The data of this header will be consumed by the Require-Capability. Not used usually. 
``` txt
...
Provide-Capability: language=english,speed=220
...
```

24. Require-Bundle
This header can be used to specify the dependency based on the bundle symbolic name directly rather than specifying using packages. Not frequently used.
 
``` txt
...
Require-Bundle: com.vijet.osgisample.helloworld.IHelloWorld
...
```

25. Require-Capability
This header is used to consume the details that are exposed by the bundles that are declared Provide-Capability header.
``` txt
...
Require-Capability: language=english,speed=220
...
```

26. Bundle-RequiredExecutionEnvironment
This header presents a list of Execution Environments that must be present for this bundle to install.

``` txt
...
Bundle-RequiredExecutionEnvironment: Java-SE-1.7, Windows-7
...
```

27. Service-Component
This header is used when bundles are built using declarative services. When using declarative services, a config file has to be provided and this header provides the path for that.

28. Bundle-UpdateLocation
This header specifies the location where the updates to the Bundle will be placed. This Bundle that is waiting to be updated will invoke Bundle.Update() method. If any bundle has specified this header, then the container will look for the file under that path and if there are any files then it will update the bundle.
``` txt
...
Bundle-UpdateLocation: ./vijet/helloworld
...
```
29. Bundle-Vendor
This header is for human consumption and it has nothing to do with the OSGi container. It just specifies who is the vendor of the Bundle.

``` txt
...
Bundle-Vendor: XYZ Company..
...
```

## Bundle Life-cycle

An OSGi Bundle can be in one of these states
* INSTALLED
* RESOLVE
* STARTING
* ACTIVE
* STOPPING
* UNINSTALLED

![](https://cloud.githubusercontent.com/assets/6482380/7570682/9afd2016-f82f-11e4-8bc5-aa90122ecaf5.png)

INSTALLED -  A bundle is said to be in INSTALLED state when the OSGi container identifies that the jar is a OSGi bundle. Also, if all the dependencies are not able to be solved then its said to be in INSTALLED state.

RESOLVE -  A bundle is said to be in Resolved state when the OSGi container is able to meet the requirements of the Bundle in terms of all the Import-Packages, Export-Packages etc.

STARTING - A bundle is said to be in STARTING STATE if the OSGi container is about to start its execution. This is very transient state

ACTIVE - A bundle is said to be in ACTIVE STATE when it has resolved all the dependencies and is able detected by the container. It executes the BundleActivator or starts the service using Blueprint depending on the type of Bundle.

STOPPING -  A bundle is said to be in STOPPING STATE when it has to revoke its service offering to the container. Its a transient state and the bundle does not stay for a long time here in this state.

UNINSTALL - A bundle is said to be in UNINSTALL STATE when the bundle is said to be removed from the container. 

Nice explanation can even be found [here](https://developer.atlassian.com/docs/atlassian-platform-common-components/plugin-framework/behind-the-scenes-in-the-plugin-framework/lifecycle-of-a-bundle).

## What is Felix ?
As specified earlier, OSGi is a specification. Apache Felix is a implementation of the OSGi specification. Its basically is a container that hosts the bundles and also communicates between them.

* It's not possible to communicate with the felix container directly. So we make use of GOGO shell to communicate to the Felix. So, GOGO shell acts as a mediator between we and the Felix container.

![](https://cloud.githubusercontent.com/assets/6482380/7571305/660423a0-f834-11e4-97a4-d3054ae66dcc.png)

* The framework can be downloaded from [here](http://felix.apache.org/downloads.cgi).
* Extract the framework on the local machine, and the container can be stated below, you should be able to see the gogo shell.

```txt
home\vijet\felix-framework-5.0.0> java -jar bin\felix.jar
```
_NOTE:_ Make sure you start the felix jar from the HOME directory of the unzipped Felix framework container, not from within the bin folder.

![](https://cloud.githubusercontent.com/assets/6482380/9707368/2e970b42-54d4-11e5-88a5-1d317301b29d.png)

* some important gogo shell commands

1. Help - This command list all the commands that are present in the gogo shell,

```cmd
g! help                // lists all the commands
g! help lb             // describes the function of the lb command
```
Image coming soon!

2. lb(List Bundles) - This command list all the bundles and there current states inside the container

```cmd
g! lb                  // describes the function of the lb command
```
Image coming soon!

3. install file - This command is used to install the bundle into the container. When the bundle is installed the container assigns a Bundle-Id to the bundle.
```cmd
g! install file://c://vijet//osgi//sampleapp.jar        
```
Image coming soon!

4. resolve - This command is used to resolve the dependencies of the bundle.
 ```cmd
g! resolve 7        // 7 is the bundle id
```
Image coming soon!

5. start - This command is used to start the bundle. If the bundle is installed it will be resolved and then started.
 ```cmd
g! start 7        // 7 is the bundle id
```
Image coming soon!

6. stop - This command is used to stop the bundle that is active. If the bundle is active then it will move from the ACTIVE state to the RESOLVED STATE.
 ```cmd
g! stop 7        // 7 is the bundle id
```
Image coming soon!


7. uninstall - this command uninstall the bundle from the container. 
 ```cmd
g! uninstall 7        // 7 is the bundle id
```
Image coming soon!

8. headers - this command shows all the headers associated with the bundle. Its very useful when we are debugging as we know what are the options that are there in the manifest file when we generated it

 ```cmd
g! headers 7        // 7 is the bundle id
```
Image coming soon!

9. which -  this command shows all the dependencies that are associated with the bundle. This is one of the very important command that can prove to be handy during resolution of the bundles. It clearly tells which is the bundle from which the current bundle is importing the classes.
 ```cmd
g! which 7        // 7 is the bundle id
```
Image coming soon!

10. refresh - this command refreshes the container for all the bundles. The container needs to be refreshed when we uninstall a bundles as the container is going to cache certain information of the bundles.
 ```cmd
g! refresh 
```
Image coming soon!

11. update -  this command is used to update the bundle. The container checks the default path and updates the bundle.
 ```cmd
g! update 7        // 7 is the bundle id
```
Image coming soon!

## Import Headers and Export Headers

It's worth to learn a bit more about these two headers as most of the time, during the bundle resolution process most of the errors may arise from these parts.

### Exporting packages
* This header is specified if the bundle wants to expose some of the packages to the other bundles
* This header is used when we know that there is some other bundle which are is/ are importing these packages
* If we don't specify this header in the build instruction of the bundle creation, then the build tool will expose all the packages of the bundle to the other bundle (check)
* If we want to specify only one package of our bundle then it can be exposed like this
```cmd
Export-Package: com.vijet.osgisample.helloworld    
```
This header will make all the classes that are present in this bundle to be exposed to the container so that any other bundle can import this package and use it.
* If we want to specify a list of packages to be exposed then we can use a comma delimiter for the list of packages
```cmd
Export-Package: com.vijet.osgisample.helloworld, com.vijet.osgisample.mypackage,com.vijet.osgisample.mypackage1    
```
* If we want to give some additional information of the package 
TODO


## Bundle Resolution Process

This is a most important part in OSGi, it describes how the Bundle is resolved during the course of its execution.

When we build a bundle, and deploy it on the container, the container will try to resolve the bundle by looking for all the classes that the bundle depends on. Every bundle is associated with the class loader and it is this class loader that helps to resolve the bundle by getting all the classes that it depends upon for execution.

Here is the algorithm:

Step #1: 
If the bundle uses the classes from java.* or javax.* packages then it invokes the BootStrapLoader to load those clasess. If the classes are found then the resolution process continues to step #2 otherwise, it resolution fails with an expception.

Step #2:
If the bundle uses some custom classes that are imported from the packages ( Ex com.vijet.osgisample.helloworld.IHelloWorld) then, the class loader checks the manifest file to check if  there is an import package entry in the MANIFEST.MF file. If the Import package entry then the algorithm proceeds to Step #2.1 else goes to Step 3
	Step #2.1:	If there is an import statement for that package, then the class loader asks the container to get the bundles that are exporting that packages. If there are bundles that are exposing the packages and the classes are found in that package, then the current bundle is resolved. Otherwise (if there are no bundles that are exposing that package or there are bundles that are exposing the package, but there are no corresponding class in that package) then the resolution ends with exception.

Step #3:
It checks if there is an entry called Required-Bundle in the MANIFEST.MF. If there is an entry then it goes to step 3.1 otherwise Step #4.
	Step #3.1: If there is an Required-Bundle entry in the MANIFEST, it checks the container if there is any bundle with that Bundle-SymbolicName that is exposing that package. If there is Bundle with that name that is exposing the packages and the corresponding class is found then the bundle is resolved, otherwise (if the bundle is not present or the bundle is present and the packages are exposed, but there is no required class exposed by the bundle)the resolution ends with exception.

Step #4:
It checks if there is an entry of Bundle-Classpath in the Manifest.MF. If the entry is there then it goes to Step 4.1 otherwise Step 5
	Step #3.1: It reads the classpath and iterates across all the folders of the classpath to check if it finds that package. If it finds the package and the corresponding class is found then current bundle is resolved, if not (there are no )then the resolution ends with an exception.
	
Step #5: 
It checks if the current bundle is a Fragment. If its a fragment, then it checks through Step #5.1 otherwise it goes to Step 6.
	Step #5.1: If the bundle is a fragment, it checks who is host bundle and if he is exposing the packages. If the host bundles is exposing the required package along with the classes then the bundle is resolved, otherwise (if host bundle is not found or the packages are not exposed by the host bundle)resolution ends with exception.
	
Step #6: It checks if there is an entry called "Dynamic-Import" in the MANIFEST.MF file. If there is an entry in the MANIFEST.MF then it goes to Step#6.1 else to Step #7.
	Step #6.1: If the bundle contains the Dynaimc-Import entry, it checks the container if there are any bundles that are matching this import. If there are any bundles exposing the packages and contains the classes that are matching this dynamic-Import statement, then the current bundle is resolved. Otherwise (if there are no bundles that are matching the dynamic-Import entry) then the resolution ends with an Exception.
	
Step #7: The package is not found, the resolution process ends with an exception.