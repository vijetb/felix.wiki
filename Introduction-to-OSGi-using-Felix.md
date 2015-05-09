# Introduction

This write-up introduces the concepts the OSGi using Felix container. Writing has been a hobby, and at a same time its the way I can remember the things and help the fellow developers. Lets dig in...

# What is OSGi ?
* OSGi stands for Open Source Gateway initiative
* OSGi is a specification that describes a modular system and a software service platform by implementing a Dynamic Component Model, by allowing the services to plug and play fashion without restarting the JVM.
* Its implemented for Java Platform
* Eclipse is a best example, the different services can be applied to the eclipse IDE (plugins) without restarting the IDE
* More about OSGi can be found [here](http://www.osgi.org/Main/HomePage)

# Why OSGi ?
* Modularisation of code
* Plug and Play of services
* Reduced Complexity
More info [here](http://www.osgi.org/Technology/WhyOSGi)
Some interesting conversation on [Stack-Overflow](http://stackoverflow.com/questions/106222/what-does-osgi-solve)

# Whats is Felix ?
* As told above, OSGi is a specification. Felix is implementation of this specification.
* Felix is a basic building block, all the other flavours of OSGi are build on Felix
* Felix is a container. All the services are deployed onto the container which in turn run them
* Its an Open Source software
* Other flavours of OSGi are [Apache Aries](http://aries.apache.org/),[Apache ACE](http://en.wikipedia.org/wiki/Apache_ACE), [Knopflerfish](https://www.knopflerfish.org/), [Equinox](https://eclipse.org/equinox/), [Apache Karaf](http://karaf.apache.org/)

## Working with Felix

### Setting up the development Environment
As the development is based on the Java platform, we can use Eclipse IDE to build the services. The Osgi components can be built manually using eclipse or using the build tools like Maven, Gradle etc.

Eclipse IDE
<TODO>
Integrating Maven with Eclipse
<TODO>
Integrating Gradle with Eclipse
<TODO>

Coming soon
### Bundle
* Bundles are the integral part of the OSGi framework
* Bundles are nothing but normal java jar files. The only difference is that, they have some additional information about the jar, that the OSGi containers will understand. The JVM just ignore these parameters.
* Every jar/ bundle has a description file called MANIFEST.MF under the jar that contains description about the jar/bundle. This MANIFEST.MF file contains the description in terms of KEY,VALUE pairs. The keys are usually referred as *** "BUNDLE-HEADERS" ***.
#For Example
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
# As we can see, the MANIFEST.MF file in the jar contains some additional information that will be understood by the container and reacts to it.
# Once we deploy the bundle on to the container, the container unpacks the bundle, reads the MANIFEST.MF file and try to understand it by looking for some of the predefined tags that are understood by the container. If the container finds those tags it will identify it as a Bundle and process it. If the container didn't find the tags that its looking for, it will just ignore this Bundle.

### Description of the Bundle-Headers
A list of headers can be found at this link.

1. Bundle-SymbolicName
This name refers to the id of the bundle. Inside the container the Bundle-SymbolicName needs to be unique. Its a *** MANDATORY *** header for a Bundle. Its a normal String that defines the bundle.

``` txt
Bundle-SymbolicName: Felix-HelloWorld-Sample
..

```

2. Bundle-Version
This header defines the version of the bundle. Its a String parameter that defines the Version. Its required as the different services can be depending on different versions of the Bundles. Ideally its of the form <<MAJOR>>.<<MINOR>>.<<PATCH>>. Its also a mandatory Field for a jar to be identified as a Bundle in OSGi environment.

``` txt
...
Bundle-Version: 1.0.0
...

```

*** NOTE: *** 
* These are the only two mandatory headers for a jar to be identified as Bundle.
* Its the combination of *Bundle-SymbolicName and Bundle-Version* that uniquely identifies a Bundle