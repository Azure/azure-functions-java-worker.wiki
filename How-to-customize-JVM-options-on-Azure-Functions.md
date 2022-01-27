* **Dedicated and Premium Functions**:<br> Create an app setting named JAVA_OPTS with a value of your customizing parameters for example “-Dexample=true”. If you already have the JAVA_OPTS app setting set, just append “-Dexample=true” to the existing value.

* **Consumption Functions**:<br>
Linux: Create an app setting named “languageWorkers__java__arguments” with a value of “-Dexample=true”.<br>
Windows: Create an app setting named “languageWorkers:java:arguments” with a value of “-Dexample=true”. 

More examples can be find here: https://github.com/Azure/azure-functions-java-worker/issues/474