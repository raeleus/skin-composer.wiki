The days of expecting your user base to have Java installed on their computers is long over. Even in its heyday, it was never known if your client has the latest JRE or even if they knew how to configure it correctly. It is now expected to deliver your apps with the targeted JDK bundled with an executable. Thankfully, the Java people have created JPackage (formerly JavaPackager and JPackager) to meet this need. This is a modern alternative for Packr available since JDK 14. The resulting package will be minimized in size, ready for distribution on the web. This guide will show you how to install JPackage and integrate it into your libGDX game via Gradle.

## Download OpenJDK 14 or later

This technique requires JDK 14 or later as jpackage is a recent java feature. Your project does not need to have a source level of 14, however.

* Download OpenJDK and install: https://adoptopenjdk.net/
* _Alternative_: Install OpenJDK via IntelliJ Idea

## Add Badass Runtime to your project

Badass Runtime is a Gradle plugin that automatically configures and implements JPackage. It makes packaging your app very convenient from the IDE and the command line. However, it will require some modifications to your build.gradle.

* Upgrade Gradle to 6.3
* Add plugins line at the top
`
plugins {
    id 'org.beryx.runtime' version '1.8.4'
}
`
* change main class line
* add os name line
* change run name
* destination directory in dist
* add jpackage depends line
* add runtime configuration block
* run jpackageimage task

##
