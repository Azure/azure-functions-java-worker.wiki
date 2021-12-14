* **Dedicated and Premium Functions**: Create an app setting named JAVA_OPTS with a value of “-Dlog4j2.formatMsgNoLookups=true”. If you already have the JAVA_OPTS app setting set, just append “-Dlog4j2.formatMsgNoLookups=true” to the existing value.

* **Consumption Functions**:
Linux: Create an app setting named “languageWorkers__java__arguments” with a value of “-Dlog4j2.formatMsgNoLookups=true”.
Windows: Create an app setting named “languageWorkers:java:arguments” with a value of “-Dlog4j2.formatMsgNoLookups=true”. 