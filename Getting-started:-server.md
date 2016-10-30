# Contents
* [Preparations](#preparations)
    * [Maven](#maven)
    * [Eclipse](#eclipse)
    * [Setup DB](#setup-db)
* [Import projects](#import-projects)
* [Install Lombok](#install-lombok)
* [(Optional) Install m2e-apt](#optional-install-m2e-apt)
* [Start the DB server](#start-the-db-server)
* [Run test application](#run-test-application)

***

## Preparations

_If you haven't yet installed JDK 8, please do it before executing the following steps. It is also assumed that you checked out project's Git repo._ 

### Maven
[Download](https://maven.apache.org/download.cgi) and [install](https://maven.apache.org/install.html) latest version of Maven.

### Eclipse 
Download latest version of Eclipse IDE for Java EE Developers ([Neon](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/neon1a)) and unpack it to the folder of your choice (f.e. C:\eclipse).

Run eclipse.exe (located inside C:\eclipse) and point to the new workspace location (f.e. C:\smartsafe-rest\wks-trunk). Check "Use this as the default and do not ask again". Press OK.

Close the Welcome screen.

From the upper menu select Help - Eclipse Marketplace... Search for Spring Tool Suite plug-in. Install Spring Tool Suite (STS) for Eclipse 3.8.2.RELEASE. On the Confirm Selected Features screen leave all the options selected. Accept the agreement and wait until installation completion. Restart the Eclipse. Close the STS welcome screen.

### Setup DB

See instructions [here](https://github.com/marinan87/smartsafe/wiki/Getting-started:-server:-database).

## Import projects

In the Project Explorer (left sidebar) right-click anywhere and choose Import - Import...

![](https://cloud.githubusercontent.com/assets/22557661/19594683/df1fb3c6-978e-11e6-8468-5373673eacbd.png)

Choose Maven -> Existing Maven Projects

![](https://cloud.githubusercontent.com/assets/22557661/19595592/4d06c0f6-9793-11e6-88e6-2bd9b6bc5d73.png)

Press Browse... and navigate to the server folder inside local project's Git repo. You should see something similar:

![mavenprojects2](https://cloud.githubusercontent.com/assets/22557661/19595689/bcc7d8da-9793-11e6-9f8c-55f96b2b17d1.png)

Uncheck the root `pom.xml`, but leave all other `pom.xml`-s selected:

![mavenprojects3](https://cloud.githubusercontent.com/assets/22557661/19595837/6dbab2b6-9794-11e6-9b76-2fed978825cd.png)

Press Finish and wait until import completion. In the right lower corner you may observe the progress of Building workspace operation.

Add Problems view to the current perspective: Window - Show View - Other... - Problems. Make sure that projects have been compiled without errors.

## Install Lombok

Expand Maven dependencies under module `smartsafe-rest-api` and select `lombok-1.16.10.jar`:

![lombok](https://cloud.githubusercontent.com/assets/22557661/19831715/8586d984-9e19-11e6-8b78-741b49b1e262.png)

Right-click on the jar and select Run As... - Java Application. In the opened window, follow the instructions in order to install the plugin for Eclipse. After that you'll need to restart Eclipse.

## (Optional) Install m2e-apt

_This step can be skipped if you don't plan to use MapStruct for annotation processing-based resource generation. See classes `SmartsafeUserMapper` and generated `SmartsafeUserMapperImpl` to understand why it is useful._

From Eclipse Marketplace find and install m2e-apt plugin. Restart Eclipse.
After that, configure workspace according to instructions [here](http://mapstruct.org/documentation/1.1/reference/html/index.html) (2. Set up - from _If you are working with the Eclipse IDE, make sure to have..._ onward). Note that instead of recommended 'Automatically configure JDT APT' I used Experimental processing mode:

![annotationproc](https://cloud.githubusercontent.com/assets/22557661/19832548/b762d4a2-9e2e-11e6-82e0-2381182d258f.png)

To make sure that everything works correctly, open `SmartsafeUserMapper` class and try changing the name of the method `userDtoToUser` to something different. After saving, go to `SmartsafeUserMapperImpl` and see if it changed there too. If MapStruct annotation processing didn't kick in immediately, try closing project `smartsafe-rest-api` and opening it again - worked for me.

## Start the DB server

Follow the instructions [here](https://github.com/marinan87/smartsafe/wiki/Getting-started:-server:-database#start-dbms-server).

## Run test application

Press Ctrl + Shift + T to view Open Type dialog. Type "Appication" and select the one that resides in the module `smartsafe-applauncher`.

![application](https://cloud.githubusercontent.com/assets/22557661/19813195/33297bde-9d41-11e6-8d7b-254715d353dd.png)

In the opened Application.java source code editor, right click anywhere and choose Run As - Spring Boot App.
If everything went correctly, you should see in Console output something like this:

    [main] INFO  o.s.b.c.e.t.TomcatEmbeddedServletContainer - Tomcat started on port(s): 8443 (https)
    [main] DEBUG o.s.w.c.s.StandardServletEnvironment - Adding [server.ports] PropertySource with highest search precedence
    [main] INFO  com.smartsafe.Application - Started Application in 6.837 seconds (JVM running for 7.411)

Open your browser and navigate to this [page](https://localhost:8443/greeting?name=User). When prompted to enter credentials, use these values:

    username: 89b44e4d3c81ede05d0f5de8d1a68f754d73d997
    password: ri6468xdAxBBAAAAAABBSfLOZ2e8UAnJ0otFI8V6_whVrN7fe00kBhvH39_rday3

Check that the output is:

    {"id":1,"content":"Hello, User!"}
