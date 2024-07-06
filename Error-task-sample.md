# This is a sample completion of the task

## Dependency structure task
```structure
ua-1185-spacex-<name>-error.xml (ua-1185-spacex-api-error.xml)
├── Error handler (ua-1185-spacex-api-Error_Handler)
│   ├── Error Continue / Error Propagate
│   ├── code error: 404
│   └── Type error: HTTP: NOT_FOUND
├── Error description: Error was received during creation process for new Launch
│   └── Source error: Launch externalId: '12412424'
```
## Is the real structure of error handler
```structure
├── ua-1185-spacex-api-error.xml
   ├── ua-1185-spacex-APIKit-Error_Handler (flow)
   ├── ua-1185-spacex-api-Error_Handler  (flow)
├── ua-1185-spacex-db-error.xml
   ├── ua-1185-spacex-mysql-Error_Handler (flow)
├── ua-1185-spacex-common-project-api.xml
├── ua-1185-spacex-common-project-config.xml
├── ua-1185-spacex-common-project-impl.xml
└── ua-1185-spacex-main-error.xml
    ├── ua-1185-spacex-main-Error_Handler (flow)
```
## Table

| MuleSoft API Error Configuration File | Error handler Flow name          |Error Continue/Error Propagate|Code error|Type error      |description|source|
|---------------------------------------|----------------------------------|------------------------------|----------|----------------|----------|----------------|
| ua-1185-spacex-api-error.xml          | ua-1185-spacex-api-Error_Handler |        Error      Propagate  | 404      |HTTP: NOT_FOUND |
# Global to custom used var ERROR_MESSAGE =>  ua-1185-spacex-common-project-impl.xml
## Var Name
``` global var name 
ERROR_MESSAGE
```
## Var Structure
```var structure
%dw 2.0
output application/json
---
{
	"logType":"Error: ",
	"code": 503,
	"message": "Service Unavailable",
	"errorType": "DB:CONNECTIVITY",
	"dateTime": now(),
	"description": "Test description",
	"source": "Test source: 123456"
}
```