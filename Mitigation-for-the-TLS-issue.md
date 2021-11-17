For Windows plan:
- Open Kudu: https://docs.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings#kudu
- Add AppSetting Key languageWorkers:java:defaultExecutablePath with value set to full path to the required java.exe, for example - C:\Program Files\Java\zulu8.52.0.23-jre8.0.282-win_x64bin\java.exe
  
- If your app is using consumption plan, you also need add following appsetting. Note: This will increase cold starts for java functions
    - App setting key WEBSITE_USE_PLACEHOLDER with value set to 0

For Linux plan:
- Please follow [Manual version updates on linux](https://docs.microsoft.com/en-us/azure/azure-functions/set-runtime-version?tabs=portal#manual-version-updates-on-linux)

 