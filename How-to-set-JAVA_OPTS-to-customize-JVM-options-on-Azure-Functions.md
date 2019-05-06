- Default options used by Azure Functions JVM : [-XX:+TieredCompilation -XX:TieredStopAtLevel=1 -noverify -Djava.net.preferIPv4Stack=true](https://github.com/Azure/azure-functions-java-worker/blob/master/worker.config.json#L7)
- Add AppSetting Key JAVA_OPTS with value set to options you need to customize. For example, to enable headless mode add

SETTING NAME | VALUE
-- | --
`JAVA_OPTS `| `-Djava.awt.headless=true`

- If your app is using consumption plan, you also need add following appsetting. **Note: This will increase cold starts for java functions**

    - App setting key WEBSITE_USE_PLACEHOLDER with value set to 0
