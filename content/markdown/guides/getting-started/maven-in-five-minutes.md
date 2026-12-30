<!--
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements.  See the NOTICE file
distributed with this work for additional information
regarding copyright ownership.  The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License.  You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied.  See the License for the
specific language governing permissions and limitations
under the License.
-->

# Maven in 5 Minutes

In this tutorial, you create a Java application, run its test and package the application in a JAR.
When you run the application, it prints `Hello World!`.

## Prerequisites

- Install a Java Development Kit (JDK) version 17 or later. The sample project targets Java 17.
- [Download Maven](../../download.html) and follow the [installation instructions](../../install.html).
  On Windows, see [Windows Prerequisites](./windows-prerequisites.html).
- Connect to the internet so Maven can download the project template, plugins and dependencies.

## Installation

Open a terminal and check which versions of Maven and Java you use:

```shell
mvn --version
```

Check that the `Java version` line shows version 17 or later.
If Maven uses an older JDK, set `JAVA_HOME` to the directory of your new JDK.
Run `mvn --version` again.

## Creating a Project

In an empty directory, run this command to create a project from the
[Quickstart archetype](../../archetypes/maven-archetype-quickstart/):

```shell
mvn archetype:generate -DgroupId=com.mycompany.app -DartifactId=my-app -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false
```

The first run can take a few minutes while Maven downloads files.
If you need a proxy, see the [Guide to Configuring Maven](../mini/guide-configuring-maven.html).

Look for `BUILD SUCCESS`. You can ignore the `Don't override file` warnings for the two package directories and `.mvn`.
The archetype already created these directories.

Change to the directory that Maven created:

```shell
cd my-app
```

This directory contains `pom.xml`, the file that describes your project.
Run the remaining commands from this directory.

## Build the Project

```shell
mvn package
```

Maven compiles the application, runs the test and creates `target/my-app-1.0-SNAPSHOT.jar`.
Look for these lines in the output:

```text
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
...
[INFO] BUILD SUCCESS
```

Run the application from the JAR:

```shell
java -cp target/my-app-1.0-SNAPSHOT.jar com.mycompany.app.App
```

The application prints:

```text
Hello World!
```

## What did I just do?

The `archetype:generate` goal created a project with the
[standard directory layout](../introduction/introduction-to-the-standard-directory-layout.html).

- `src/main/java/com/mycompany/app/App.java` contains the `main` method that prints the greeting.
- `src/test/java/com/mycompany/app/AppTest.java` contains a sample test. It does not check the greeting.
- `.mvn` contains two empty files for [project-specific options](../../configure.html#a.mvn_directory.3A).
- `target` contains the files that Maven produced during the build.

### The POM

Open `pom.xml`, the Project Object Model (POM). Near the top, you can see the project coordinates:

```xml
  <groupId>com.mycompany.app</groupId>
  <artifactId>my-app</artifactId>
  <version>1.0-SNAPSHOT</version>
```

The `groupId` identifies the group of projects to which this application belongs.
Maven uses the `artifactId` and `version` to form the default JAR name, `my-app-1.0-SNAPSHOT.jar`.

<a id="Java_9_or_later"></a>

### Target Java version

The `maven.compiler.release` property in this POM sets the target Java release to 17.
This is why you need JDK 17 or later to build the example.
For details, see [Guide to Targeting a Java Version](../mini/guide-java-target.html).

## Running Maven Tools

### Maven Phases

The `package` phase is one step in the [build lifecycle](../introduction/introduction-to-the-lifecycle.html).
Maven runs the earlier phases, including `compile` and `test`, before it packages the application.
[Plugins](../../plugins/index.html) provide the goals that do the work in each phase.
To run the test without creating a new JAR, run `mvn test`.

### Generating the Site

To generate project documentation and reports, see the [Maven Site Plugin](../../plugins/maven-site-plugin/).

## Conclusion

You built and ran a Java application. To learn how to add dependencies and write tests,
continue with the [Maven Getting Started Guide](./index.html).
