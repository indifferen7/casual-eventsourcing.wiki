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

## Sample application
There is a super buggy sample application that you can check out. To fire it up, issue the following two commands from the root directory:

	cd eventsourcing-sample/target
	mvn jetty:run

## So how do I use this thingie
### Minimum setup for an aggregate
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
### Adding support for events
Next up we need to create some domain events that should be generated when the aggregate changes state. In the Aggregate base class you get the ability to store events that capture state changes made to the aggregate, but it's up to you to decide when they should be created. Let's say that we want to add two fields in the aggregate, firstName and lastName, that we want to set via a constructor. The domain event could then look something like this:

```java
public class NewPersonCreated extends AbstractDomainEvent {

    private final String firstName;
    private final String lastName;

    public NewPersonCreated(String firstName, String lastName) {
        super(1);
        this.firstName = Preconditions.checkNotNull(firstName);
        this.lastName = Preconditions.checkNotNull(lastName);
    }

    public String getLastName() {
        return lastName;
    }

    public String getFirstName() {
        return firstName;
    }
}
```

Domain events should always be immutable and describe something that happened in the past. The AbstractDomainEvent is just a convenient super class that implements an interface called DomainEvent so it's not that much magic there. Anyway, let's add the constructor to the person class, like so:

```java
public class Person extends Aggregate {

    @EventStreamId
    private String id;

    private String firstName;
    private String lastName;

    private Person() {} // for replay purposes

    public Person(String firstName, String lastName) {
        NewPersonCreated event = new NewPersonCreated(firstName, lastName);
        apply(event);
        append(event);
    }

    public String getFirstName() {
        return firstName;
    }

    public String getLastName() {
        return lastName;
    }
    
    @DomainEventHandler
    private void apply(NewPersonCreated event) {
        this.firstName = event.getFirstName();
        this.lastName = event.getLastName();
    }

    @Override
    public String getEventStreamId() {
        return id;
    }
}
```

So the constructor we added looks quite normal. It takes a first and a last name and creates an event. Then it calls some strange method named "apply" that has a weird looking annotation on it. Wait wait, what's up with that?

Well, to achieve replay functionality - google "event sourcing replay" if you do not know what I'm talking about - we need a way to apply events to aggregates to build up its state. So for _every_ domain event that an aggregate should support there must be a matching one-arg method annotated with @DomainEventHandler that takes the event as argument. Or else exceptions will happen.

The third row in the constructor appends the event to the internal list of domain events that should end up in the event store when the aggregate is saved.

How about making things a bit more complex? There should be individual methods to change either firstName or lastName, like so:

```java
public class Person extends Aggregate {

    @EventStreamId
    private String id;

    private String firstName;
    private String lastName;

    private Person() {} // for replay purposes

    public Person(String firstName, String lastName) {
        NewPersonCreated event = new NewPersonCreated(firstName, lastName);
        apply(event);
        append(event);
    }

    public void changeFirstName(String newValue) {
        FirstNameChanged event = new FirstNameChanged(newValue);
        apply(event);
        append(event);
    }

    public void changeLastName(String newValue) {
        LastNameChanged event = new LastNameChanged(newValue);
        apply(event);
        append(event);
    }

    public String getFirstName() {
        return firstName;
    }

    public String getLastName() {
        return lastName;
    }

    @DomainEventHandler
    private void apply(FirstNameChanged event) {
        this.firstName = event.getFirstName();
    }

    @DomainEventHandler
    private void apply(LastNameChanged event) {
        this.lastName = event.getLastName();
    }

    @DomainEventHandler
    private void apply(NewPersonCreated event) {
        this.firstName = event.getFirstName();
        this.lastName = event.getLastName();
    }

    @Override
    public String getEventStreamId() {
        return id;
    }
}
```

Alright, let's not make it more complex like that. Now let's have a look at persisting stuff.

### Creating a repository
The mechanism used in casual-eventstore to save aggregates is to subclass the AggregateRepository<T>, where T is the aggregate type we want to persist in this repository. It's as easy as this:

```java
public class PersonRepository extends AggregateRepository<Person> {

    public PersonRepository(EventStore store) {
        super(store);
    }

    @Override
    protected Class<? extends Person> getAggregateClass() {
        return Person.class;
    }
}
```

Again, for reflection purposes, you need to specify the aggregate class in the getAggregateClass() method, but other than that it's not much more you need to do. Worth mentioning is that the constructor takes an EventStore as argument. EventStore is an interface that currently only has one implementation - an InMemoryEventStore - but in a not too distant future there will be some more persistent way to store events.

So now we have reached the point where we can use the classes we just defined. Below is an example of how to save aggregate changes:

```java
// Create a new repository backed with an in memory event store
PersonRepository rep = new PersonRepository(new InMemoryEventStore());

/*
Create a new person with our fancy new constructor. Internally the 
NewPersonCreated event has been appended to the list of changes.
*/
Person person = new Person("Martin", "Moberg");

/*
The event is extracted from the aggregate an put in the event store, 
i.e. the aggregate is no longer dirty. The aggregate version has 
increased with the number of events added to the event store.
*/
rep.save(person);
```
There you go, that wasn't so hard was it? Looking the dude up is as easy as:

```java
Optional<Person> result = rep.find(anEventStreamId);
```

Under the hood, the find method fetches the event stream from the backing event store and applies them one by one via the replay method in the Aggregate base class.

That's really all you need to know if you just want to fool around with the in memory event store. The next section will briefly talk about the eventsourcing-store module.

### Event store
The event store code resides in its own maven module called eventsourcing-store. It has no clue about aggregates so you could in theory use only this module and build your own aggregate implementation. Anyway, in eventsourcing-store, you actually append something called change sets rather than just lists of domain events. The idea behind change sets is to group domain events together in a "commit" of sorts. E.g., in a versioning system, you may add several files to a commit. The commit can contain metadata, such as username, some timestamps, a comment etcetera. This analogy inspired the implementation of change sets in eventsourcing-store to look like this (ommitting everything apart from fields): 

```java
public class ChangeSet {
    private final long id;
    private final String eventStreamId;
    private final List<StoredEvent> storedEvents;
    private final Map<String, Metadatum> metadata;

...
```

So change sets have an id and an eventStreamId that form a composite key of sorts. Then comes a list of events - StoredEvents are comprised of a) an id and b) the domain event - and some metadata. The latter construct is used to capture metadata, e.g. username, that is associated with the change set. Adding metadata when storing an aggregate is super easy, like so:

```java
rep.save(person, Metadata.withUserReference("dude123"));
```

The withUserReference is a system known metadata for adding a user reference. The metadata parameter is actually a vararg so we can keep going, this time adding a custom metadata with the very original key name "key":

```java
rep.save(person,
        Metadata.withUserReference("dude123"),
        Metadata.withMetadata("key", "value"));
```