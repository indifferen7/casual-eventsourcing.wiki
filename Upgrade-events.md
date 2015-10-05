# Upgrade events explained
Code is an evolving beast and things are constantly changing under the hood of the system. This fact pose some difficult challenges when it comes to event sourcing that has to do with event versioning. What happens when the structure of events has to change? How will this affect existing events of that type in the event store? The problem - and the proposed solution in casual-eventsourcing - is explained throughout the following sections.

## A problematic case
Let's reuse the Person aggregate used across this wiki to illustrate the problem. When new person objects are created the constructor creates and appends a NewPersonCreated event to the internal list of changes. If the aggregate is saved, this event is extracted from the aggregate and put into the event store, ready for action whenever the aggregate state needs to be replayed. 

To be more concrete we outline the Person class below:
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
}
```
And here is the NewPersonCreated domain event:
```java
public class NewPersonCreated implements DomainEvent {

    private final String firstName;
    private final String lastName;

    public NewPersonCreated(String firstName, String lastName) {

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
### Super important requirement
Imagine that the aggregate seen above is in production and the event store now contains plenty of person event streams. This also means that there is one NewPersonCreated event in the event store per person aggregate, as this event is the first one ever created in the aggregate life span. One happy afternoon the following super important requirement falls into your lap: when a person is registered in the system we must also store the person's birth date.

Looking at the Person class we would like to alter the constructor to take the additional birth date argument. This change does not affect replay functionality so that is not a problem at all. But as it stands now the event does not take the birthDate argument; can we alter the NewPersonCreated event structure and add a third argument to its constructor without breaking anything? This could possibly work when adding fields - depending on the event store implementation - like we do in this example but would most probably be very problematic when we want to remove fields from an event. So what do we do? Introduce some version mechanism to our events?

Nope, we upgrade them.

The concept of upgrade events in casual-eventsourcing have been inspired from various sources on the web like [this one](http://cqrs.nu/Faq/event-sourcing). In short, events that have structural upgrades available are replaced when the event stream is loaded from the event store. The easiest way to get this running is to decorate your event store implementation with a provided event store that fixes this replacement for you. Let's proceed with our example to demonstrate how this works.

## Creating the new event
Okay, so the first thing to do is to create the upgrade event. This is a completely normal domain event like any other, containing the structural changes that you need for you purpose. In our example we were missing a birth date. Let's see how that turned out:

```java
public class NewPersonCreatedWithBirthdate implements DomainEvent {

    private final String firstName;
    private final String lastName;
    private final Optional<LocalDate> birthDate;

    public NewPersonCreatedWithBirthdate(String firstName,
                                         String lastName,
                                         Optional<LocalDate> birthDate) {

        this.firstName = Preconditions.checkNotNull(firstName);
        this.lastName = Preconditions.checkNotNull(lastName);
        this.birthDate = birthDate;
    }

    public String getLastName() {
        return lastName;
    }

    public String getFirstName() {
        return firstName;
    }

    public Optional<LocalDate> getBirthDate() {
        return birthDate;
    }
}
```
So there we have it. The event looks pretty much like the old one aside from the new optional field that we wanted to add. Alright, the next thing to do is to annotate the event we want to upgrade with some metadata to express their relationship in the domain model. This is performed via the @EventHasUpgrade annotation, like so:
```java
@EventHasUpgrade(NewPersonCreatedWithBirthdate.class)
public class NewPersonCreated implements DomainEvent {

    private final String firstName;
    private final String lastName;

    public NewPersonCreated(String firstName, String lastName) {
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
As you can see we specify the upgrade with a class reference in the annotation. In that way we express this evolution of event upgrades as metadata in the domain layer, i.e. the concept of upgrades is a part of the domain model in the eventsourcing-store module. The last step is to alter the Person class to append the upgraded event whenever new instances are created.
```java
public class Person extends Aggregate {

    @EventStreamId
    private String id;

    private String firstName;
    private String lastName;
    private Optional<LocalDate> birthDate;

    private Person() {} // for replay purposes

    public Person(String firstName, String lastName, Optional<LocalDate> birthDate) {
        NewPersonCreatedWithBirthdate event =
                new NewPersonCreatedWithBirthdate(firstName, lastName, birthDate);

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

    public Optional<LocalDate> getBirthDate() {
        return birthDate;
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
    private void apply(NewPersonCreatedWithBirthdate event) {
        this.firstName = event.getFirstName();
        this.lastName = event.getLastName();
        this.birthDate = event.getBirthDate();
    }
}
```

## Creating an upgrade provider
So far we have expressed the upgrade relationship between the two events. While that's pretty cool we have not yet specified _how_ the actual upgrade should happen. Enter upgrade providers.

```java
public class PersonEventUpgrader {

    @EventUpgrader
    public NewPersonCreatedWithBirthdate upgrade(NewPersonCreated event) {

        return new NewPersonCreatedWithBirthdate(
                event.getFirstName(),
                event.getLastName(),
                Optional.empty());
    }
}
```

Above we have a super simple example of an upgrade provider for the Person class. As you can see it does not implement any particular interface; the only thing that might catch your eye is the @EventUpgrader annotation. This annotation is used to mark any number of methods in a class that provide upgrades for domain events, i.e. the PersonEventUpgrader class may very well be enriched with more of these later on. A method with this annotation must take precisely one argument of type DomainEvent and return an instance of DomainEvent. It's not more complicated than that. In this example we see that we handle this upgrade by simply setting the birthDate to null.

## Decorating your event store
So far we have created an upgrade event and defined its relationship with its predecessor. We have also defined how the upgrade should work. The final step to make this mechanism transparent you need to decorate your event store implementation with EventStoreWithEventUpgrades decorator. An example taken from unit tests in the code illustrates this:

```java
    @Before
    public void setup() {
        EventUpgradeService service =
                new EventUpgradeService(
                        Collections.singleton(new PersonEventUpgrader()));

        EventStore store = new EventStoreWithEventUpgrades(new InMemoryEventStore(), service);

        // more code goes here
    }
```
Worth noting here is that we add our PersonEventUpgrader instance to the constructor of something called EventUpgradeService. All you need to know is that this class handles all reflection magic needed to orchestrate so that domain events find their matching upgrade method.

## Wrapping up
A complete example would be to look at the test class over [here](https://github.com/indifferen7/casual-eventsourcing/blob/master/eventsourcing-store/src/test/java/se/cs/eventsourcing/infrastructure/store/EventStoreWithEventUpgradesTest.java).