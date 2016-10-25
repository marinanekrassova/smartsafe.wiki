For prototyping purposes we use HSQLDB as a DBMS. You don't need to install the DBMS separately, it is already provided via Maven dependencies for `smartsafe-rest-dao` module.

Here are described the steps you need to perform manually in order to import DB schema. The schema itself can be downloaded here.

## Start DBMS server

In the Project Explorer (left sidebar) expand the tree under `snartsafe-rest-dao` module. Expand Maven Dependencies. Right-click on the dependency hsqldb-1.8.0.10.jar and choose **Run As** - **Java application**.

![hsqldb_dependency_run](https://cloud.githubusercontent.com/assets/22557661/19680082/fe3801e8-9aac-11e6-9a9d-c83afadf10fb.png)

In the opened dialog, select **Server - org.hsqldb**.

![dbms_server](https://cloud.githubusercontent.com/assets/22557661/19680184/6335213e-9aad-11e6-8086-edba8f5cf681.png)
