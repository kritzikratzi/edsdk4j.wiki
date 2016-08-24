## releasing to sonatype repository
As of 2016-08-23 this is the command to release to the central maven repository via Sonatype

```
mvn -P dist deploy -D skipTests 
```

and if successful
```
mvn -P dist nexus-staging:release
```

The above procedure currently works with WF's Sonatype account but throws an error.
# checking the sonatype repository
https://oss.sonatype.org/#nexus-search;quick~edsdk4j
