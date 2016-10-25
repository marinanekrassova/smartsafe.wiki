**NB! Please note that the contents of this page is slightly outdated. I'll make the adaptations as soon as I have time for this. If in doubt or stuck with particular step, please ask.**

## Preparations

_If you haven't yet installed JDK 8, please do it before executing the following steps. It is also assumed that you checked out project's Git repo._ 

### Maven
[Download](https://maven.apache.org/download.cgi) and [install](https://maven.apache.org/install.html) latest version of Maven.

### Eclipse 
Download latest version of Eclipse IDE for Java EE Developers ([Neon](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/neon1a)) and unpack it to the folder of your choice (f.e. C:\eclipse).

Run eclipse.exe (located inside C:\eclipse) and point to the new workspace location (f.e. C:\smartsafe-rest\wks-trunk). Check "Use this as the default and do not ask again". Press OK.

Close the Welcome screen.

From the upper menu select Help - Eclipse Marketplace... Search for Spring Tool Suite plug-in. Install Spring Tool Suite (STS) for Eclipse 3.8.2.RELEASE. On the Confirm Selected Features screen leave all the options selected. Accept the agreement and wait until installation completion. Restart the Eclipse. Close the STS welcome screen.


## Import projects

In the Project Explorer (left sidebar) right-click anywhere and choose Import - Import...

![](https://cloud.githubusercontent.com/assets/22557661/19594683/df1fb3c6-978e-11e6-8468-5373673eacbd.png)

Choose Maven -> Existing Maven Projects

![](https://cloud.githubusercontent.com/assets/22557661/19595592/4d06c0f6-9793-11e6-88e6-2bd9b6bc5d73.png)

Press Browse... and navigate to the server folder inside local project's Git repo. You should see something similar:

![mavenprojects2](https://cloud.githubusercontent.com/assets/22557661/19595689/bcc7d8da-9793-11e6-9f8c-55f96b2b17d1.png)

Uncheck the root pom.xml:

![mavenprojects3](https://cloud.githubusercontent.com/assets/22557661/19595837/6dbab2b6-9794-11e6-9b76-2fed978825cd.png)

Press Finish and wait until import completion. In the right lower corner you may observe the progress of Building workspace operation.

Add Problems view to the current perspective: Window - Show View - Other... - Problems. Make sure that projects have been compiled without errors.  

## Run test application

Press Ctrl + Shift + T to view Open Type dialog. Type "Appication" and select the one that resides in the 'helloworld' package.

![application](https://cloud.githubusercontent.com/assets/22557661/19596008/2e1bd4ea-9795-11e6-950e-9e84b2ea594a.png)

In the opened Application.java source code editor, right click anywhere and choose Run As - Spring Boot App.
If everything went correctly, you should see in Console output the following lines:

    2016-10-21 14:49:27.874  INFO 8180 --- [           main] s.b.c.e.t.TomcatEmbeddedServletContainer : Tomcat started on port(s): 8080 (http)
    2016-10-21 14:49:27.878  INFO 8180 --- [           main] helloworld.Application                   : Started Application in 2.413 seconds (JVM running for 2.823)

Open your browser and navigate to this [page](http://localhost:8080/greeting?name=User). Check that the output is:

    {"id":1,"content":"Hello, User!"}
