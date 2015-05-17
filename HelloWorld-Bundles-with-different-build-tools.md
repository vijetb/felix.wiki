# Bundles
* As described, bundles are the building blocks of OSGi framework.
* Bundles, are nothing but the .jar files with some additional information declared in there config file
* Every Bundle is a jar but not the vice versa
* Every jar is associated with a description file called MANIFEST.MF. This file contains the information about the jar. Incase of Bundle, this MANIFEST.MF file contains some additional information that is understood by only OSGi-container, the JVM just ignore these information.
* How are we going to generate the bundles is completely left to us. Bundles can be created using the different tools
i. Eclipse - The bundles can be created using the eclipse without using any plugins. This is a bit tedious process but its possible.
ii. Maven -  Maven has a custom bnd plugin which allows us to create the bundle
iii. Gradle - Gradle makes use of BND plugin (same as Maven) to create a bundle



### Wh