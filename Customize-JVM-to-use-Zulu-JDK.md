### Windows plan
- Option1: Add AppSetting Key **languageWorkers:java:defaultExecutablePath**  
     - **java8**: set value to "C:\Program Files\Java\zulu8.54.0.21-jre8.0.292-win_x64\bin\java.exe" for jdk8  
     - **java11**: set value to "set to C:\Program Files\Java\zulu11.48.21-jre11.0.11-win_x64\bin\java.exe" for jdk11
- Option2: run command **az functionapp config set -g \<resource-group\> -n \<function name\> --java-version "< correct java version >"**  
 For ex:   
    * **java8**: `az functionapp config set -g java-functions-group-demo-mamoun-trigger -n testdemo-demo-mamoun-trigger --java-version "1.8.0_292"`   
    * **java11**: `az functionapp config set -g java-functions-group-demo-mamoun-trigger -n testdemo-demo-mamoun-trigger --java-version "11.0.11"`    
More details about this command can be find here [az functionapp config set](https://docs.microsoft.com/en-us/cli/azure/functionapp/config?view=azure-cli-latest#az_functionapp_config_set)
- If your app is using consumption plan, you also need add following appsetting. Note: This will increase cold starts for java functions
    - App setting key WEBSITE_USE_PLACEHOLDER with value set to 0

### Linux plan
More info can be found at [Manual version updates on linux](https://docs.microsoft.com/en-us/azure/azure-functions/set-runtime-version?tabs=portal#manual-version-updates-on-linux)  
**(notes below image are all under releasing, will update this page once they are released)**
- Please for linux app service/elastic premium java 8 apps
    - V3 Apps: set LinuxFxVersion to DOCKER|mcr.microsoft.com/azure-functions/java:3.4.2-java8.1-appservice
    - V4 Apps: set LinuxFxVersion to DOCKER|mcr.microsoft.com/azure-functions/java:4.1.2-java8.1-appservice  
 
- Please for linux app service/elastic premium java 11 apps 
    - V3 Apps: set LinuxFxVersion to DOCKER|mcr.microsoft.com/azure-functions/java:3.4.2-java11.1-appservice
    - V4 Apps: set LinuxFxVersion to DOCKER|mcr.microsoft.com/azure-functions/java:4.1.2-java11.1-appservice  

- Please for linux consumption java 8 apps set LinuxFxVersion to JAVA|8.1 
- Please for linux consumption java 11 apps set LinuxFxVersion to JAVA|11.1 
 