The days of expecting your user base to have Java installed on their computers is long over. Even in its heyday, it was never known if your client has the latest JRE or even if they knew how to configure it correctly. It is now expected to deliver your apps with the targeted JDK bundled with an executable. Thankfully, the Java people have created JPackage (formerly JavaPackager and JPackager) to meet this need. This is a modern alternative for Packr available since JDK 14. The resulting package will be minimized in size, ready for distribution to your users. This guide will show you how to integrate JPackage into your libGDX game via Gradle.

## Download OpenJDK 14 or later

This technique requires JDK 14 or later as jpackage is a recent java feature. Your project does not need to have a source level of 14, however.

* Download OpenJDK and install: https://adoptopenjdk.net/
* _Alternative_: Install OpenJDK via IntelliJ Idea

## Add Badass Runtime to your project

Badass Runtime is a Gradle plugin that automatically configures and implements JPackage. It makes packaging your app very convenient from the IDE and the command line. However, it will require some modifications to your build.gradle.

* Upgrade Gradle to 6.4
    * In your root project, open gradle/wrapper/gradle-wrapper.properties
    * Change the distributionUrl line to `distributionUrl=https\://services.gradle.org/distributions/gradle-6.4-bin.zip`
* Modify the desktop build.gradle
    * open desktop/build.gradle
    * To enable Badass Runtime, add the plugins line at the top: `plugins { id 'org.beryx.runtime' version '1.8.4' }`
* Badass expects there to be a mainClassName to be defined. Simply modify `project.ext.mainClassName = "com.mygdx.game.desktop.DesktopLauncher"` to `mainClassName = "com.mygdx.game.desktop.DesktopLauncher"`
* To add OS specific instructions, we need to determine the OS of the system. Add the following after the main class line: `def osName = System.getProperty('os.name').toLowerCase(Locale.ROOT)`
* Badass depends on the application plugin, causing a name conflict with the "run" task. Rename your run task to something cheeky like "runGame" instead.
* Badass expects the distributable jar to be exported to "lib" instead of "libs". Inside of the "dist" task, add the following line: `destinationDirectory = file("$buildDir/lib")`
* To make the packaging process more convenient, add the following line after the dist task to make jpackage update your game's build first: jpackageImage.dependsOn dist
* The runtime block configures jpackage for minimization and various other options. Add the following at the end of the build.gradle:
> runtime {  
&nbsp;&nbsp;&nbsp;&nbsp;options = ['--strip-debug',  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'--compress', '2',  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'--no-header-files',  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'--no-man-pages',  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'--strip-native-commands',  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'--vm', 'server']  
&nbsp;&nbsp;&nbsp;&nbsp;modules = ['java.base' ,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'java.desktop',  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'jdk.unsupported']  
&nbsp;&nbsp;&nbsp;&nbsp;distDir = file(buildDir)  
&nbsp;&nbsp;&nbsp;&nbsp;jpackage {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mainJar = dist.archiveFileName.get()  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (osName.contains('windows')) {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;imageOptions = ["--icon", file("../icons/icon.ico")]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;} else if (osName.contains('linux')) {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;imageOptions = ["--icon", file("../icons/icon.png")]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;} else if (osName.contains('mac')) {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;imageOptions = ["--icon", file("../icons/icon.icns")]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
&nbsp;&nbsp;&nbsp;&nbsp;}  
}  
* In your project root, create a new folder called "icons". Save your application icons here: icon.ico (Windows), icon.png (Linux), icon.icns (Mac)
* Run the jpackageimage task. You have created a native distribution matching your host OS. Repeat this task in each OS you want to support.

##
