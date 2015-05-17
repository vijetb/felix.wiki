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

### Creating Bundle using Eclipse IDE

Link to setup the eclipse is given here.

1. Create a Java-Project 
2. Create a folder called 'libs' and add the copy the felix.jar into the libs folder. ( felix.jar is found inside the bin folder of the felix distribution zip)
3. Add the felix.jar library to the classpath
* To do so, select the project on the project explorer
* Right click on the project and select Build-Path --> Configure build path --> Add jar --> naviagate to the felix.jar --> select OK
4. Create a package and add write the helloWorld Program

```java
package com.vijet.osgisample.helloworld;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;

/**
 * The Sample Class to illustrates OSGi Bundle.
 * @author Vijet 
 */
public class OSGiHelloWorldActivator implements BundleActivator {

	@Override
	public void start(BundleContext bundleContext) throws Exception {
		System.out.println("**** HELLO-WORLD ****");
	}

	@Override
	public void stop(BundleContext bundleContext) throws Exception {
		
	}

}

```
NOTE Step 5 and Step 6 are optional. But this is the usual way and best practice when we are trying to build the bundle using the default Eclipse IDE. The important part is the MANIFEST.MF file. This file can be placed any where and while exporting the jar we can give the path to that file.
5. Create a folder "META-INF" folder under the project
6. Create a file "MANIFEST.MF" file inside the META-INF folder. Update the MANIFEST.MF file that is under the META-INF folder.

```txt
Manifest-Version: 1
Bundle-Description: A sample bundle to illustrate the HelloWorld program from IDE manually
Bundle-ManifestVersion: 2
Bundle-Name: OSGi-Helloworld-sample
Bundle-SymbolicName: com.vijet.osgisample.Helloworld
Bundle-Activator: com.vijet.osgisample.helloworld.OSGiHelloWorldActivator
Import-Package: org.osgi.framework
Bundle-Vendor: Vijet (bvijet@gmail.com)
Bundle-Version: 0.0.1
                            // Please provide an extra line at the end of the file when using this approach, otherwise, the IDE will not include the last header into the MANIFEST.MF file of the bundle.
```

7. Right click on the project. Select Export as jar file.
8. Un check all the files. 
* Just select the libs folder and the src files. (Dont include the .classpath , .project files, and MANIFEST.MF files ). 
* Select the Export Destination and give the path to the location where this jar will be exported.
* Select "NEXT"
9. Giving the description of the file is optional. Skip this. Select "NEXT"
10. Select the second option. "Use existing manifest from the workspace". Give the path to the file that is created in the step 7.
11. Hit finish

Voila, Bundle is ready!!! Test the bundle here.

TESTING THE BUNDLE

1. Unzip the .jar file and check if the MANIFEST.MF file contains all the bundle information that you had given there.
2. Start the OSGi Felix container
```txt
C:\Felix_Tutorials\felix-framework-5.0.0> java -jar bin\felix.jar
```
After entering the command you should see the gogo shell

```txt
___________________________
Welcome to Apache Felix Gogo
g! 
```

3. install the jar into the container

```txt
___________________________
Welcome to Apache Felix Gogo
g! install file://<path to your jar>
```

Example
```txt
g! install file://C:\>felixtutorials//Osgi-Sample-HelloWorld.jar
Bundle ID: 26  //  <-- Note this bundle Id
```
You will get a bundle Id(An integer)

4. start the bundle 
```txt

g! start bundleId
```
Example
```txt

g! start 26
**** HELLO-WORLD ****
```
You should see HelloWorld

Congrats! Your bundle is correct and is working!!

