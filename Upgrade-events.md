# How to use this thingie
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
Imagine that the aggregate seen above is in production and the event store now contains plenty of person event streams. This also means that there are one NewPersonCreated event in the event store per person aggregate, as this event is the first one ever created in the aggregate life span. One happy afternoon the following super important requirement falls into your lap: when a person is registered in the system we must also store the person's birth date.

Looking at the Person class we would like to alter the constructor to take the additional birth date argument. This would not break the replay functionality so that is not a problem. But what about replay functionality? Can we alter the NewPersonCreated event structure and add a third argument to its constructor without breaking anything? This could possibly work when adding fields as in this example - depending on the event store implementation - but consider what would happen if we try to remove fields from the event.

