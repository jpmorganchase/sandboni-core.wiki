## Quickstart

### Requirements

- [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
- [Maven](https://maven.apache.org)

### Building the project

* Build using Maven `mvn clean install`

Expected output:
```text
[INFO] Sandboni Intelligent Testing Parent ................ SUCCESS [  2.590 s]
[INFO] Sandboni SCM ....................................... SUCCESS [ 15.376 s]
[INFO] Sandboni Core Engine ............................... SUCCESS [ 24.612 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

### Running the project

1. Make any change in codebase
2. Add following VM options
```text
-Dsandboni.scm.from=LATEST_PUSH
-Dsandboni.scm.to=LOCAL_CHANGES_NOT_COMMITTED
-Dsandboni.scm.repository=.
-Dsandboni.source.locations=./engine/target/classes,./scm/target/classes
-Dsandboni.test.locations=./engine/target/test-classes,./scm/target/test-classes
-Dsandboni.selectiveMode=true
```

3. Navigate to 'com.sandboni.core.engine.Application' class and run main' method
Expected output:
```text
INFO: Tracked branch: refs/remotes/origin/master:master
Sep 09, 2019 12:25:45 PM com.sandboni.core.scm.resolvers.RevisionResolver validate
INFO: Resolved revision scope: AnyObjectId[46bb247edba1d5edb8eb6fa5a5c46ff225d2cb06] : AnyObjectId[0000000000000000000000000000000000000000]
INFO: Found changes: com/sandboni/core/engine/Application.java:ADD:[10]
com/sandboni/core/engine/Application.java:MODIFY:[32, 33, 34, 29, 30, 31]

Sep 09, 2019 12:25:48 PM com.sandboni.core.engine.Application main
INFO: Related tests to execute: {com.sandboni.core.engine.ApplicationTest=[testNoScmRepositorySystemProperty(), testNoScmFromSystemProperty(), testNoSystemProperties(), testNoScmToSystemProperty(), testNoLocationsSystemProperty(), testAllPropertiesAreMatched()]}
Sep 09, 2019 12:25:48 PM com.sandboni.core.engine.Application main
INFO: Disconnected tests to execute: {com.sandboni.core.engine.ApplicationTest=[testDisconnectedTest()], com.sandboni.core.engine.scenario.EmptyTest=[testNotIgnoredMethod()], Bookmarks List Display Grid=[Verify Date Added Sort works in Bookmark Page, Displays bookmarks and default actions in Bookmark page], Receive and process Cash Forecast messages of type cash management=[Cash Forecast should receive and process Cash Forecasts of type cash management, Cash Forecast should receive and generate offsets for updates to a previously submitted Cash Forecast of type cash management], Onboarding of Input Value Definitions=[Happy Path - Onboard to monitoring, query monitoring and publish updates to clients.]}
```
Explanation of output:
* `refs/remotes/origin/master:master` current project under `master` branch and found remote branch is `refs/remotes/origin/master`
* `LATEST_PUSH` commit resolved to `46bb247edba1d5edb8eb6fa5a5c46ff225d2cb06` revision
* `LOCAL_CHANGES_NOT_COMMITTED` commit resolved to `0000000000000000000000000000000000000000` revision (local changes)
* `Found changes` is change scope between two revisions
* `Related tests to execute` result map of related tests that need to be executed because of change scope
* `Disconnected tests to execute` result map of disconnected tests that you can either execute or skip. Disconnected tests are tests that we sandboni not safely identify or that don't have relation to main codebase