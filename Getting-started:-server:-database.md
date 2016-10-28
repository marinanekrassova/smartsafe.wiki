For prototyping purposes we use HSQLDB as a DBMS. You don't need to install the DBMS separately, it is already provided via Maven dependencies for `smartsafe-rest-dao` module.

Here are described the steps you need to perform manually in order to import DB schema. The schema itself (file `create-schema.sql`) can be found in `server` directory of project repository.

## Start DBMS server

In the Project Explorer (left sidebar) expand the tree under `snartsafe-rest-dao` module. Expand Maven Dependencies. Right-click on the dependency hsqldb-1.8.0.10.jar and choose **Run As** - **Java application**.

![hsqldb_dependency_run](https://cloud.githubusercontent.com/assets/22557661/19680082/fe3801e8-9aac-11e6-9a9d-c83afadf10fb.png)

In the opened dialog, select **Server - org.hsqldb**.

![dbms_server](https://cloud.githubusercontent.com/assets/22557661/19680184/6335213e-9aad-11e6-8086-edba8f5cf681.png)

In the Console view, you should now see something like this:

    [Server@5451c3a8]: [Thread[main,5,main]]: checkRunning(false) entered
    [Server@5451c3a8]: [Thread[main,5,main]]: checkRunning(false) exited
    [Server@5451c3a8]: Startup sequence initiated from main() method
    [Server@5451c3a8]: Loaded properties from [C:\Users\Marina\git\smartsafe\server\smartsafe-rest-dao\server.properties]
    [Server@5451c3a8]: Initiating startup sequence...
    [Server@5451c3a8]: Server socket opened successfully in 5 ms.
    [Server@5451c3a8]: Database [index=0, id=0, db=file:test, alias=] opened sucessfully in 119 ms.
    [Server@5451c3a8]: Startup sequence completed in 125 ms.
    [Server@5451c3a8]: 2016-10-25 12:39:18.596 HSQLDB server 1.8.0 is online
    [Server@5451c3a8]: To close normally, connect and execute SHUTDOWN SQL
    [Server@5451c3a8]: From command line, use [Ctrl]+[C] to abort abruptly

Note that on the subsequent runs you may use shorter procedure. Each run configuration is remembered and can be invoked from the toolbar:

![runconfiguration](https://cloud.githubusercontent.com/assets/22557661/19681031/922031b6-9ab0-11e6-8438-dcfe66ab30fa.png)

## Start Database manager

Again, start with right-clicking on the dependency hsqldb-1.8.0.10.jar and choosing **Run As** - **Java application**, but this time select **DatabaseManager - org.hsqldb.util** in the opened dialog. 

You should now see Connect dialog of HSQL Database manager. Select **HSQL Database Engine Server** as Type and press OK.

![connect](https://cloud.githubusercontent.com/assets/22557661/19681644/e83b818e-9ab2-11e6-849c-3d561c86e8c1.png)

## Import schema

Choose File - Open Script...  and navigate to the repository folder that contains DB schema: `{project-root}/server`. Select file `create-schema.sql` and press Execute. After that press Ctrl+R to refresh the tree (left sidebar).

If everything went fine you should now see something like that:

![executed](https://cloud.githubusercontent.com/assets/22557661/19683160/cdc52178-9ab9-11e6-981b-f225369d03e8.png)

## Insert test data

Again, choose File - Open Script... and navigate to folder `{project-root}/server`. Execute script `insert-data.sql`.

## Shutdown DBMS server

To stop the server, execute command SHUTDOWN.
You may now close Database Manager (File - Exit).