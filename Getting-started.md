You should add the NinCore API as an maven dependency.
First add the repository;
```
<repositories>
  ...
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>

        <snapshots>
            <updatePolicy>always</updatePolicy>
        </snapshots>
    </repository>
  ...
</repositories>
```

Then add the dependency;
```
<dependencies>
  ...
    <dependency>
        <groupId>tk.martijn-heil</groupId>
        <artifactId>NinCore-API</artifactId>
        <version>-SNAPSHOT</version>
    </dependency>
  ....
</dependencies>
```

Now you can use all features the NinCore API provides.