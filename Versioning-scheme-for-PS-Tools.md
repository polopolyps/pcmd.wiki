# No longer coupled with Polopoly versions
The PS tools are now versioned separately from the Polopoly releases. Earlier the PS tools followed the Polopoly versions and therefore had versions like 10.2.0 or 10.5-DR2-SNAPSHOT. Since the splitting of the tools into separate repositories the versioning has been decoupled from the Polopoly versions and instead uses a standard MAJOR.MINOR syntax. The first version after the split (for all tools) is *2.0*.

# So what about the Polopoly dependency? 
For those tools that have a dependency to Polopoly there is still a Polopoly dependency with a version in the tool's POM file.

> 
    <dependency>
      <groupId>com.polopoly</groupId>
      <artifactId>polopoly</artifactId>
      <version>10.3-DR2-r59409</version>
      <scope>provided</scope>
    </dependency>

Note that the dependency has scope _provided_ meaning that tools that need access to the actual polopoly JAR file will not attempt to download it in any assembly stage. Instead it will have to be manually inserted. 
This shouldn't affect most scenarios since the Polopoly JAR is probably already present in an environment that uses these tools.


_For the tool *pcmd-client* this means that the lib-folder will no longer contain the polopoly JAR. You will have to copy the version of the Polopoly JAR that matches your system to this folder after unpacking the pcmd-client ZIP._

The version that is stated in the POM files is the earliest compatible version of Polopoly. This means that if a new release of a tool has to be made in order to be compatible with a new Polopoly version the Polopoly version stated in the corresponding POM file needs to be updated to that Polopoly version. As long as no compatibility issues exist the version in the POM's shouldn't be changed.

## Tagging and Branching
As stated above, the tool versions are now decoupled from the Polopoly versions. If there should be a compatibility issue with a new Polopoly release that requires a new tool release the Polopoly version in the dependency should be updated and a tag should be created to mark the Polopoly version change. Lets illustrate with an example:

 - PCMD has the following Polopoly dependency in its POM:

> 
    <dependency>
      <groupId>com.polopoly</groupId>
      <artifactId>polopoly</artifactId>
      <version>10.3-DR2-r59409</version>
      <scope>provided</scope>
    </dependency>

 - Polopoly releases version 10.8 which has an API change that makes PCMD stop working. You fix the compatibility issue but find that it is not backward compatible with the versions prior 10.8.
 - You create a tag for PCMD in GitHub on the latest commit *before* your compatibility fix for 10.8. Give the tag the name of the previous tool version in the POM file. For instance 2.4 or what ever it may be.
 - Change the dependency in the POM file to match the new Polopoly version:

> 
    <dependency>
      <groupId>com.polopoly</groupId>
      <artifactId>polopoly</artifactId>
      <version>10.8-rXXXX</version>
      <scope>provided</scope>
    </dependency>
 

- Change the tool version by incrementing the major version (see more on _Versioning new tool releases_ below).
- Commit your change to the master branch of the PCMD repository on GitHub (or issue a Pull Request if you are not an owner).

## When to branch?
Branches are created when bugs are found that need to be fixed for code that does not belong to the latest Polopoly dependency for that tool. In the above example this would be a fix to PCMD for a version that depend on Polopoly 10.3-DR2-r59409. When this happens you create a branch from the same position that the tag was created (se above example) and do the fix on that branch. 
 
# Versioning new tool releases
When tools are updated you simply increment the minor of the version by one (2.0 becomes 2.1 etc.). When there is an API change or a change of greater magnitude the major is incremented by one (2.1 becomes 3.0). Major increments are also applied when the Polopoly version is changed according to the _Tagging and Branching_ example. 