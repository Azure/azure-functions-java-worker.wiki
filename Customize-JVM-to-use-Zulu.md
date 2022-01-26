In early 2022, Azure Functions will begin distributing Microsoft builds of the OpenJDK for Java 11 and Adoptium Temurin binaries for Java 8. If you would like to configure your Function app to continue using the Zulu binaries, follow the instructions below.

Please note that bug fixes, security patches, and new features are only made available in new versions of the OpenJDK (and not often backported to previous versions). Therefore, we recommend that you only pin your Function app to an old Java version as a temporary mitigation.

**Notes: Below linux approach is temporary and will be depreciated in 6 months.**

## Windows plan

There are two methods to configure your Function app to use the Zulu binaries:

1. Create an app setting named `languageWorkers:java:defaultExecutablePath` with one of the following values:  
   - **Java 8**: set value to `C:\Program Files\Java\zulu8.54.0.21-jre8.0.292-win_x64\bin\java.exe`  
   - **Java 11**: set value to `C:\Program Files\Java\zulu11.48.21-jre11.0.11-win_x64\bin\java.exe`

2. Run the CLI command `az functionapp config set -g \<resource-group\> -n \<function name\> --java-version "< correct java version >"`. For example:
   - **Java 8**: `az functionapp config set -g java-functions-group-demo-mamoun-trigger -n testdemo-demo-mamoun-trigger --java-version "1.8.0_292"`
   - **Java 11**: `az functionapp config set -g java-functions-group-demo-mamoun-trigger -n testdemo-demo-mamoun-trigger --java-version "11.0.11"`
  
     More details about this CLI command can be found at [az functionapp config set](https://docs.microsoft.com/cli/azure/functionapp/config?view=azure-cli-latest#az_functionapp_config_set).

If your app is using Consumption plan, you will also need add an app setting named `WEBSITE_USE_PLACEHOLDER` with value of `0`. **Note:** This will increase cold start time of your Java functions.

## Linux plan

More info can be found at [Manual version updates on linux](https://docs.microsoft.com/azure/azure-functions/set-runtime-version?tabs=portal#manual-version-updates-on-linux). **Note:** The Docker images referenced below image are currently releasing, this page will be updated once the images are fully released.

For Functions running on an [App Service Plan](https://docs.microsoft.com/azure/azure-functions/dedicated-plan) or [Premium plan](https://docs.microsoft.com/azure/azure-functions/functions-premium-plan?tabs=portal):

- Java 8
  - Functions V3 Apps: set `LinuxFxVersion` to `DOCKER|mcr.microsoft.com/azure-functions/java:3.4.2-java8-appservice`
  - Functions V4 Apps: set `LinuxFxVersion` to `DOCKER|mcr.microsoft.com/azure-functions/java:4.1.2-java8-appservice`
- Java 11
  - Functions V3 Apps: set `LinuxFxVersion` to `DOCKER|mcr.microsoft.com/azure-functions/java:3.4.2-java11-appservice`
  - Functions V4 Apps: set `LinuxFxVersion` to `DOCKER|mcr.microsoft.com/azure-functions/java:4.1.2-java11-appservice` 

For Functions running on a [Linux Consumption plan](https://docs.microsoft.com/azure/azure-functions/consumption-plan):

- Java 8: set `LinuxFxVersion` to `JAVA|8.1`
- Java 11: set `LinuxFxVersion` to `JAVA|11.1`