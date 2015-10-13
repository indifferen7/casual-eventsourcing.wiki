Code is an evolving beast and things are constantly changing under the hood of the system. This fact pose some difficult challenges when it comes to event sourcing that has to do with event versioning. What happens when the structure of events has to change? How will this affect existing events of that type in the event store?

The way we tackle this challenge is by providing mechanisms for upgrading events. The idea of upgrading events in casual-eventsourcing has been inspired from various sources on the web like [this one](http://cqrs.nu/Faq/event-sourcing). In short, events that have structural upgrades available are replaced when the event stream is loaded from the event store. The easiest way to get this running is to decorate your event store implementation with a provided event store that fixes this replacement for you. Let's proceed with our example to demonstrate how this works.

## The current situation
Let's pretend that we have been using the domain event below for quite some time when instantiating new aggregates of e.g. type Animal. The requirement we have had so far is that we must supply a name for the animal upon creation.

```java
public class NewAnimalCreated implements DomainEvent {

    private String name;

    public NewAnimalCreated(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}
```

For some odd reason we have now a new requirement on our hands that a birth date must also be supplied upon aggregate creation. Fortunately we have a way to deal with this in casual-eventsouring, and it's a process with five steps.

### 1. Create the upgrade event
Okay, so the first thing to do is to create the upgrade event. This is a completely normal domain event like any other, containing the structural changes that you need for you purpose. In our example we were missing a birth date. Let's see how that turned out:

```java
public class NewAnimalCreatedWithBirthdate implements DomainEvent {

    private String name;
    private LocalDate birthDate;

    public NewAnimalCreatedWithBirthdate(String name, LocalDate birthDate) {
        this.name = name;
        this.birthDate = birthDate;
    }

    public String getName() {
        return name;
    }

    public LocalDate getBirthDate() {
        return birthDate;
    }
}
```

So there we have it. The event looks pretty much like the old one aside from the new birthDate field that we had to add. 

### 2. Annotate the old event
Alright, the next thing to do is to annotate the event we want to upgrade with some metadata to express their relationship in the domain model. This is performed via the @EventHasUpgrade annotation, like so:
```java
@EventHasUpgrade(NewAnimalCreatedWithBirthdate.class)
public class NewAnimalCreated implements DomainEvent {

    private String name;

    public NewAnimalCreated(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}
```
As you can see we specify the upgrade with a class reference in the annotation. In that way we express this evolution of event upgrades as metadata in the domain layer, i.e. the concept of upgrades is a part of the domain model in the eventsourcing-store module. 

### 3. Replace the old event with the new one in the aggregate class
The third step is to alter the Animal class to append the upgraded event whenever new instances are created, i.e. remove the NewAnimalCreated event from the constructor and replace it with NewAnimalCeratedWithBirthdate.

### 4. Creating an upgrader
So far we have expressed the upgrade relationship between the two events. While that's pretty cool we have not yet specified _how_ the actual upgrade should happen. Enter event upgraders.

```java
public class AnimalEventUpgrader {

    @EventUpgrader
    public NewAnimalCreatedWithBirthdate upgrade(NewAnimalCreated event) {
        // let's pretend that we looked up the animal birth date
        LocalDate lookedUpBirthDate = LocalDate.of(1979, 10 ,9);

        return new NewAnimalCreatedWithBirthdate(
                event.getName(),
                lookedUpBirthDate);
    }
}
```

Above we have a super simple example of an event upgrader for the Animal class. As you can see it does not implement any particular interface; the only thing that might catch your eye is the @EventUpgrader annotation. This annotation is used to mark any number of methods in a class that provide upgrades for domain events, i.e. the AnimalEventUpgrader class may very well be enriched with more of these later on. A method with this annotation must take precisely one argument of type DomainEvent and return an instance of DomainEvent. It's not more complicated than that. In this example we see that we handle this upgrade by pretending to look up the animal birthdate from some mysterious source.

### 5. Decorating your event store
So far we have created an upgrade event and defined its relationship with its predecessor. We have also defined how the event upgrades work. The final step to make this mechanism transparent you need to decorate your event store implementation with EventStoreWithEventUpgrades decorator. An example taken from unit tests in the code illustrates this:

```java
    @Before
    public void setup() {
        EventUpgradeService service =
                new EventUpgradeService(
                        Collections.singleton(new AnimalEventUpgrader()));

        EventStore store = new EventStoreWithEventUpgrades(new InMemoryEventStore(), service);

        // more code goes here
    }
```
Worth noting here is that we add our AnimalEventUpgrader instance to the constructor of something called EventUpgradeService. All you need to know is that this class handles all reflection magic needed to orchestrate so that domain events find their matching upgrade method.

## Wrapping up
A complete example would be to look at the test class over [here](https://github.com/indifferen7/casual-eventsourcing/blob/master/eventsourcing-store/src/test/java/se/cs/eventsourcing/infrastructure/store/EventStoreWithEventUpgradesTest.java).