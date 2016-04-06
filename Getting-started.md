You should add the NinCore API as an maven dependency.
First add the repository;
```
<repository>
    <id>nincore-api-repo</id>
    <url>https://raw.github.com/martijn-heil/NinCore-API/mvn-repo/</url>
</repository>
```

Then add the dependency;
```
<dependency>
    <groupId>me.ninjoh</groupId>
    <artifactId>NinCore-API</artifactId>
    <version>1.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

Now you can use all features the NinCore API provides.