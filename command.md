Run from a directory that contains a stub `pom.xml` (Maven 3.9+ requires a project for archetype:generate due to lifecycle forking).

**Stub pom.xml** (place in the directory you run from):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
  <modelVersion>4.0.0</modelVersion>
  <groupId>temp</groupId>
  <artifactId>temp-parent</artifactId>
  <version>1.0.0</version>
  <packaging>pom</packaging>
</project>
```

**Command:**
```
mvn archetype:generate -DarchetypeGroupId=org.mule.tools -DarchetypeArtifactId=api-gateway-custom-policy-archetype -DarchetypeVersion=1.2.0 -DgroupId=a0fd0f29-b9f3-4912-a0eb-aa2e6e473ef2 -DartifactId=custom-response-policy4 -Dversion=1.0.0 -Dpackage=mule-policy -DinteractiveMode=false -DarchetypeCatalog=local -DpolicyName=custom-response-policy4 -DpolicyDescription="Custom response policy"
```