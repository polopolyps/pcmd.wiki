How to release

You can use Maven release plugin to release a new version of PCMD


Steps

`mvn release:prepare`


Define the new release number


`mvn release:perform`

Maven will deploy to nexus, tag on git and set the next development iteration SNAPSHOT