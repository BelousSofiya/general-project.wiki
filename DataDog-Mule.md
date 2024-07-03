# Setup log4j2.xml
## Appenders 
### Appenders hardcord

``` log4j2.xml
<Appenders>
         <Http name="DATADOG"
              url="https://http-intake.logs.datadoghq.eu/api/v2/logs
                     ?host=Anypoint&amp;ddsource=Mulesoft&amp;service=DatadogMule">
             <Property name="Content-Type" value="application/json" />
             <Property name="DD-API-KEY" value="60699**********929" />
             <JsonLayout compact="false" properties="true"> </JsonLayout>
        </Http>
```
### Appenders global scope, create file {*}-settings.yaml

```result 
<Http name="DATADOG" url="https://http-intake.logs.datadoghq.eu/api/v2/logs
                                  ?host=Anypoint&ddsource=Mulesoft&service=DatadogMule">
```
``` sample
 url="https://http-intake.logs.us5.datadoghq.com/api/v2/logs?
host=${sys:hostName}&amp;ddsource=Mulesoft&amp;
service=${sys:application.name}&amp;ddtags=env:${sys:env}">
```

 - insert in url => datadoghq.eu or us1.datadoghq.com
 - source: common-project
 - host: common-project ...api
 - service: Error-handler, ...api
 - DD-API-KEY: "60699**********929"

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