# How to setup
- pom.xml
Insert the following source code between <dependencies&gt; and </dependencies&gt; in "pom.xml".
```xml
      <dependency>
            <groupId>ml.pkom.jsonconfig</groupId>
            <artifactId>jsonconfig</artifactId>
            <version>1.0.0</version>
            <scope>provided</scope>
      </dependency>
```
If you can do the above, build the project. (mvn clear install)