- Open Kudu: https://docs.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings#kudu

- Copy your JRE to a folder in d:\home. For example D:\home\MyJre

- Add AppSetting Key languageWorkers:java:defaultExecutablePath with value set to full path to your java.exe, for example d:\home\MyJre\bin\java

- If your app is using consumption plan, you also need add following appsetting. Note: This will increase cold starts for java functions

    - App setting key WEBSITE_USE_PLACEHOLDER with value set to 0
