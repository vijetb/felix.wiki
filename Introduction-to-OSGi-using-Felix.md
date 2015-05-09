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
* Every jar/ bundle has a description file called MANIFEST.MF under the jar that contains description about the jar/bundle. This MANIFEST.MF file contains the description in terms of KEY,VALUE pairs.

For Example
When I built a jar from the eclipse it had some MANIFEST.MF file looks like this

``` txt
 Manifest-Version: 1.0
 Built-By: Vijet
 Build-Jdk: 1.7.0_45
 Created-By: Apache Maven 3.2.1
 Archiver-Version: Plexus Archiver
```

