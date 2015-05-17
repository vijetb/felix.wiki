# Bundles
* As described, bundles are the building blocks of OSGi framework.
* Bundles, are nothing but the .jar files with some additional information declared in there config file
* Every Bundle is a jar but not the vice versa
* Every jar is associated with a description file called MANIFEST.MF. This file contains the information about the jar. Incase of Bundle, this MANIFEST.MF file contains some additional information that is understood by only OSGi-container, the JVM just ignore these information.
* How are we going to generate the bundles is completely left to us. Bundles can be created using the different tools
i. Eclipse - The bundles can be created using the eclipse without using any plugins. This is a bit tedious process but its possible.
ii. Maven -  Maven has a custom bnd plugin which allows us to create the bundle
iii. Gradle - Gradle makes use of BND plugin (same as Maven) to create a bundle

### What makes a jar a bundle ?

As described earlier, all the jars and bundle are same. These are some additional tags that are there that needs to be specified in the MANIFEST.MF file that makes the OSGi containers to identify this jar as a bundle and react accordingly.

Sample MANIFEST.MF file for a Bundle looks like this
```txt
Manifest-Version: 1.0
Export-Package: com.bosch.logging;version="1.0.0";uses:="org.osgi.framework"
Implementation-Title: Felix-HelloWorld-Sample
Bundle-Classpath: .,org.osgi.core-1.4.0.jar,org.osgi.compendium-5.0.0.jar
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
Import-Package: org.osgi.framework;version="[1.5,2)"
```

So our main goal should be to generate this MANIFEST so that the container should be able to understand the bundle.

On, eclipse we need to create this MANIFEST.MF file and add the MANIFEST HEADERS manually. While build tools like maven, gradle has plugins where we have to give instructions and the plugins will generate the MANIFEST for us.

The following diagram will illustrate the process

![Bundle Creation Diagram](https://cloud.githubusercontent.com/assets/6482380/7669608/6c3ec5c6-fc9a-11e4-9690-aad25040f166.png)