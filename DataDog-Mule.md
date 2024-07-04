# Setup log4j2.xml
## Appenders 
### Appenders hardcord

``` log4j2.xml
<Appenders>
        <Http name="DATADOG"
              url="https://http-intake.logs.${sys:doghost}/api/v2/logs?host=${sys:hostName}&amp;ddsource=Api-project&amp;service=ApiMule">
             <Property name="Content-Type" value="application/json" />
             <Property name="DD-API-KEY" value="${sys:dogkey}" />
             <JsonLayout compact="false" properties="true"> </JsonLayout>
        </Http>
```

### Appenders global scope

```result 
<Http name="DATADOG" url="https://http-intake.logs.datadoghq.eu/api/v2/logs
                                  ?host=Anypoint&ddsource=Mulesoft&service=DatadogMule">
```
``` sample
  url="https://http-intake.logs.${sys:doghost}/api/v2/logs?host=${sys:hostName}&amp;ddsource=Api-project&amp;service=ApiMule"
```

 - insert in url => datadoghq.eu or us1.datadoghq.com => ${sys:doghost}
 - source: common-project
 - host: common-project ...api or sys '${sys:hostName}'
 - service: Error-handler, ...api
 - DD-API-KEY: "60699**********929"

#### in   run => configuration => arguments  add 
``` run configure
-M-Ddogkey=606999587bc833c63f2f403b6aa54929 -M-Ddoghost=datadoghq.eu
```
#### in deploy add key/value
```deploy
dogkey / 606999587bc833c63f2f403b6aa54929
doghost / datadoghq.eu
```

### Setup loggers
``` loggers
<Loggers>
        <!-- Http Logger shows wire traffic on DEBUG -->
        <AsyncLogger name="org.mule.service.http.impl.service.HttpMessageLogger" level="DEBUG"/>
        <AsyncLogger name="org.mule.service.http" level="WARN"/>
        <AsyncLogger name="org.mule.extension.http" level="WARN"/>
```

### AsyncRoot
```
<AsyncRoot level="INFO">
            <AppenderRef ref="DATADOG"/>
            <AppenderRef ref="file"/>
        </AsyncRoot>
```