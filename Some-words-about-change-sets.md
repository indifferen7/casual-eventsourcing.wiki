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
rep.save(aggregate, Metadata.withUserReference("dude123"));
```

The withUserReference is a system known metadata for adding a user reference. The metadata parameter is actually a vararg so we can keep going, this time adding a custom metadata with the very original key name "key":

```java
rep.save(aggregate,
        Metadata.withUserReference("dude123"),
        Metadata.withMetadata("key", "value"));
```