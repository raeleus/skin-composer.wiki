The days of expecting your user base to have Java installed on their computers is long over. Even in its heyday, it was never known if your client has the latest JRE or even if they knew how to configure it correctly. It is now expected to deliver your apps with the targeted JDK bundled with an executable. Thankfully, the Java people have created [JPackage](https://jdk.java.net/jpackage/) (formerly JavaPackager and JPackager) to meet this need. This is a modern replacement for [Packr](https://github.com/libgdx/packr) that is compatible with the latest versions of OpenJDK. This guide will show you how to install JPackage and integrate it into your libGDX game via Gradle. These steps are subject to change as JPackage is an early access tool.

# Download JPackage

* Download JPackage from [java.net](https://jdk.java.net/jpackage/) for your OS.
* Unzip the files. For convenience, place the files in your game's desktop project: `<project name>/desktop/jpackage/`

# Add the Gradle Commands

* jpackageStart initiates the command to build your desktop game and run JPackage. Notice the optional commands to add a splash screen to your game and to run LWJGL3 on Mac. Modify as necessary:
```java
// creates application bundle (executable + runtime)
task jpackageStart(type: Exec, dependsOn: dist) {
    workingDir project.projectDir
    def commands = [
        "${project.projectDir}/jpackage/bin/jpackage",
        'create-image',
        '--output', "${buildDir}/distribution",
        '--input', "${buildDir}/libs",
        '--name', project.appName,
        '--main-class', project.mainClassName,
        '--main-jar', "${project.appName}.jar",
        '--overwrite'
    ]
    
    if (osName.contains('windows')) {
        commands << '--icon'
        commands << "${project.projectDir}/logo.ico"
        commands << '--jvm-args'
        commands << "-splash:splash.png"
    } else if (osName.contains('linux')) {
        commands << '--icon'
        commands << "${project.projectDir}/logo.png"
        commands << '--jvm-args'
        commands << "-splash:splash.png"
    } else if (osName.contains('mac')) {
        commands << '--icon'
        commands << "${project.projectDir}/logo.icns"
        commands << '--jvm-args'
        commands << "-XstartOnFirstThread"
    }
    
    commandLine = commands
}
```

* jpackageStart would usually be all you need to pack your app. However, the full JDK is humongous and needs to be minimized. jpackageCleanRuntime erases the bloated JDK:

```java
// removes bloated runtime created by jpackage
task jpackageCleanRuntime(dependsOn: jpackageStart) {
    doLast() {
        File runtimeFile = new File("${buildDir}/distribution/${project.appName}/runtime")
        if (osName.contains('mac')) {
            runtimeFile = new File("${buildDir}/distribution/${project.appName}.app/contents/plugins/Java.runtime/Contents/Home")
        }
        runtimeFile.deleteDir()
        delete {
            delete fileTree("${buildDir}/distribution/${project.appName}").matching {
                include "api*.dll"
            }
        }
        System.out.println("deleting bloated runtime in " + runtimeFile)
    }
}
```

# Distributing Your App