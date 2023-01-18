## Customize JVM options on Azure Functions
* **Dedicated and Premium Functions**:<br> Create an app setting named `JAVA_OPTS` with a value of your customizing parameters for example “-Dexample=true”. If you already have the JAVA_OPTS app setting set, just append “-Dexample=true” to the existing value.

* **Consumption Functions**:<br>
Linux: Create an app setting named `languageWorkers__java__arguments` with a value of “-Dexample=true”.<br>
Windows: Create an app setting named `languageWorkers:java:arguments` with a value of “-Dexample=true”. 

More examples can be find here: https://github.com/Azure/azure-functions-java-worker/issues/474

### Case - Update JVM heap size
Dedicate plan (P1V2)
> * default (without setting `JAVA_OPTS`): heap size is 711589888 bytes
<img width="549" alt="image" src="https://user-images.githubusercontent.com/89094811/213300251-ff25e383-a996-456d-9c7a-d31e8af53a85.png">

> * set `JAVA_OPTS` to `-Xmx2g`: heap size is 2075918336 bytes
<img width="554" alt="image" src="https://user-images.githubusercontent.com/89094811/213300365-2e86039d-60b8-4fde-a13c-547ba39cb102.png">

**The sample apply to appsetting `languageWorkers__java__arguments` on Linux consumption plan and `languageWorkers:java:arguments` on Windows consumption plan**