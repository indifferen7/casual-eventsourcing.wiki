In this little tutorial we will create a small example application for submitting time reports. The example is super-simplified so that we can focus on the concept rather than the complexity of the time reporting domain. Here we will just create something that allows you to report full hours for a particular person in a particular week, and in this "first iteration" of the application we will just set the user and week reference statically.

## Install casual-eventsourcing
The first thing you'd want to do is to install casual-eventsourcing in your maven repository as described in the index page of this wiki. Please note that you will need Java 8 and Maven 3 to install and use the various modules in casual-eventsourcing. 

## Create a new Maven project
Fire up a new Maven project in your favourite IDE. In order to make your life easier along this tutorial you also should add basic Spring support for your project. An easy way to do this is to visit [Spring Initializr](https://start.spring.io/) and generate a Maven project with Web support.

Once that's done, add a dependency on casual-aggregate, the module that let's you define aggregates to model your domain, like so:
```
<dependency>
      <groupId>se.cs</groupId>
      <artifactId>eventsourcing-aggregate</artifactId>
      <version>0.1.0</version>
</dependency>
```
Alright, that's all the configuration needed to start modeling!

## Create the domain model
First, you want to create an aggregate by subclassing the abstract Aggregate class. Let's take this step by step by creating an aggregate called TimeReport.

In event sourcing, the aggregate state is constructed by applying a stream of events on the aggregate, so the event stream is vital to the aggregate. To make this work in casual-eventsourcing you need to add a field in your aggregate that a) is of type string and b) is annotated with @EventStreamId. This latter part is necessary for some framework magic to work. Moreover, the id field must never be altered from your code. Don't worry, it will get its id in some magic way. ;)

The last part you need to do before you have a somewhat functional aggregate is to add a no-arg constructor with the visibility of your choice. I'd go for private as it is only used by the magic wizards in casual-eventsourcing.

The aggregate should now look a bit like this:
```java
public class TimeReport extends Aggregate {

    @EventStreamId
    private String eventStreamId;

    private TimeReport() {}
}
```

## Adding domain events
Next up we need to create some domain events that should be generated when the aggregate changes state. The aggregate base class will handle all that for you as long as you control when they should be appended to the internal list of changes. Let's say that we want to set two fields in the aggregate, userId and weekNumber, via a constructor. The domain event could then look something like this:

```java
public class NewTimeReportCreated implements DomainEvent {

    private String userId;
    private int weekNumber;

    private NewTimeReportCreated() {}
    
    public NewTimeReportCreated(String userId, int weekNumber) {
        this.userId = checkNotNull(userId);
        this.weekNumber = weekNumber;
    }

    public String getUserId() {
        return userId;
    }

    public int getWeekNumber() {
        return weekNumber;
    }
}
```

The empty private constructor is there for json (de)serialization; don't worry too much about the empty private constructor for now, just put it there. :)

Now, let's add the constructor to the time report class, like so:

```java
public class TimeReport extends Aggregate {

    @EventStreamId
    private String eventStreamId;

    private String userId;
    private int weekNumber;

    private TimeReport() {}

    public TimeReport(String userId, int weekNumber) {
        NewTimeReportCreated event = new NewTimeReportCreated(userId, weekNumber);
        apply(event);
        append(event);
    }

    @DomainEventHandler
    private void apply(NewTimeReportCreated event) {
        this.userId = event.getUserId();
        this.weekNumber = event.getWeekNumber();
    }
}
```

So the constructor we added looks quite normal. It takes the user id and week number and creates an event. Then it calls some strange method named "apply" that has a weird looking annotation on it. Wait wait, what's up with that?

Well, to achieve replay functionality - google "event sourcing replay" if you do not know what I'm talking about - we need a way to apply events to aggregates to build up its state. So for every domain event that an aggregate should support there must be a matching one-arg method annotated with @DomainEventHandler that takes the event as argument. Or else exceptions will happen.

The third row in the constructor appends the event to the internal list of domain events that should end up in the event store when the aggregate is saved.

As you might have noticed we still lack some construct to hold the reported time so let's add that along with a matching domain event. Now our aggregate looks like this:

```java
public class TimeReport extends Aggregate {

    @EventStreamId
    private String eventStreamId;

    private String userId;
    private int weekNumber;
    private int hoursReported;

    private TimeReport() {}

    public TimeReport(String userId, int weekNumber) {
        NewTimeReportCreated event = new NewTimeReportCreated(userId, weekNumber);
        apply(event);
        append(event);
    }

    public void reportHours(int hours) {
        HoursReported event = new HoursReported(hours);
        apply(event);
        append(event);
    }

    public int getHoursReported() {
        return hoursReported;
    }

    public int getWeekNumber() {
        return weekNumber;
    }

    public String getUserId() {
        return userId;
    }

    @DomainEventHandler
    private void apply(NewTimeReportCreated event) {
        this.userId = event.getUserId();
        this.weekNumber = event.getWeekNumber();
    }

    @DomainEventHandler
    private void apply(HoursReported event) {
        this.hoursReported += event.getHours();
    }
}
```

Alright, let's not make it more complex than that. Next up we will talk about persisting stuff.

## Creating a repository
The mechanism used in casual-eventstore to save aggregates is to subclass the AggregateRepository, where T is the aggregate type we want to persist in this repository. It's as easy as this:

```java
public class TimeReportRepository extends AggregateRepository<TimeReport> {

    public TimeReportRepository(EventStore store) {
        super(store);
    }

    @Override
    protected Class<? extends TimeReport> getAggregateClass() {
        return TimeReport.class;
    }
}
```

Again, for reflection purposes, you need to specify the aggregate class in the getAggregateClass() method, but other than that it's not much more you need to do. Worth mentioning is that the constructor takes an EventStore interface as argument.

So now we have reached the point where we can use the classes we just defined. Below is an example of how to save aggregate changes:

```java
// Create a new repository backed with an in memory event store
TimeReportRepository rep = new TimeReportRepository(new InMemoryEventStore());

/*
Create a new time report with our fancy new constructor. Internally the
NewTimeReportCreated event has been appended to the list of changes.
*/
TimeReport timeReport = new TimeReport("someUserId", 42);

/*
The event is extracted from the aggregate an put in the event store,
i.e. the aggregate is no longer dirty. The aggregate version has
increased with the number of events added to the event store.
*/
rep.save(timeReport);
```

There you go, that wasn't so hard was it? Looking the report up is as easy as:
```java
Optional<TimeReport> result = rep.find(anEventStreamId);
```

Under the hood, the find method fetches the event stream from the backing event store and applies them one by one via the replay method in the Aggregate base class.

That's all for part one. Head over to [part two](https://github.com/indifferen7/casual-eventsourcing/wiki/Example-pt.-2:-jdbc-event-store) for some ramblings about jdbc!