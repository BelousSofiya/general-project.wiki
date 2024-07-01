# 1. Import project

# 2. Run in ~/common-project
```bash
mvn clean package install:install
```

# 3. Add dependency to pom.xml data to insert in project pom.xml

## a.
```plaintext
/home/******n/.m2/repository/com/mycompany/common-project/maven-metadata-local.xml
```

```
<metadata>
  <groupId>com.mycompany</groupId>
  <artifactId>common-project</artifactId>
  <versioning>
    <versions>
      <version>1.0.0-SNAPSHOT</version>
    </versions>
    <lastUpdated>20240701100303</lastUpdated>
  </versioning>
</metadata>
```
## b. Add in pom.xml
```xml
<dependency>
  <groupId>com.mycompany</groupId>
  <artifactId>common-project</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <classifier>mule-plugin</classifier>
</dependency>
```
# 4. Add in global config 
- import(configuration) name imported flow (ua-****-error.xml)

# 5. Restart project