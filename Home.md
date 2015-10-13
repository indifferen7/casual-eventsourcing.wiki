## Requirements
* Java 8
* Maven 3

## Installing
Download [release v0.1.0](https://github.com/indifferen7/casual-eventsourcing/releases/tag/v0.1.0) to your computer. Then from the root directory, run the following Maven command:

	mvn clean install

This command will install casual-eventsourcing in your local maven repository.

### Sample application
There is a super simple application you can check out to better illustrate how to use casual-eventsourcing in your code. This requires that casual-eventsourcing is installed on your machine (see the previous section). This example uses a h2 database but this can easily be switched out via configuration. Just follow the steps below to get things up and running:

* Download the sample application from [here](https://dl.dropboxusercontent.com/u/404130/casual-eventsourcing/eventsourcing-timereport-sample.zip)
* Unzip the file
* In the directory where the pom.xml file resides, issue the following two commands:
```
mvn package
java -jar target/eventsourcing-timereport-sample-0.0.1-SNAPSHOT.jar
```
* After the server has booted, travel to [http://localhost:8080](http://localhost:8080) and enjoy!

### I want to know more
Start by going through [the tutorial](https://github.com/indifferen7/casual-eventsourcing/wiki/Example-pt.-1:-creating-an-aggregate) for an example of how to set up a casual-eventsourcing project.