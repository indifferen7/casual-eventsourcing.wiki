# How to use this thingie
## Requirements
* Java 8
* Maven 3

## Getting casual-eventsourcing into your project
From the root directory, run the following Maven command:

	mvn clean install

This command will install casual-eventsourcing in your local maven repository. After that you can add a dependency to it in your pom file, like so:

	<dependency>
		<groupId>se.cs</groupId>
		<artifactId>eventsourcing-aggregate</artifactId>
		<version>0.1</version>
	</dependency>

And now you're good to go!

## So how do I use this thingie
First, you want to create an aggregate by subclassing the abstract Aggregate class. Let's take this step by step by creating an aggregate called Person. When extending the Aggregate class, your IDE will most likely complain that you need to implement a method called getEventStreamId. Event stream id? What's that?

Well, in event sourcing, the aggregate state is constructed by applying a stream of events on the aggregate, so the event stream is vital to the aggregate. To make the event stream id work you also need to add a field in your aggregate that a) is of type string and b) is annotated with @EventStreamId. This latter part is necessary for some framework magic to work. Moreover, the id field must _never_ be altered from your code. Don't worry, it will get its id in some magic way. ;)

The last part you need to do before you have a somewhat functional aggregate is to add a no-arg constructor with the visibility of your choice. I'd go for private as it is used by the magic wizards in casual-eventsourcing.

The aggregate should now look a bit like this:

```java
public class Person extends Aggregate {

    @EventStreamId
    private String id;

    private Person() {} // for replay purposes

    @Override
    public String getEventStreamId() {
        return id;
    }
}
```