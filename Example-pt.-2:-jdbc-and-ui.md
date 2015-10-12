In the first part of this tutorial we basically created everything we need in an event sourcing setup - at least if we just want to play around with the concept. Using the InMemoryEventStore for any purpose other than just trying casual-eventsourcing out is not recommended at all. As we are dead serious in our time reporting application we naturally have to do something about this, so we turn to the eventsourcing-store-jdbc module. This module is a jdbc implementation of the event store that can be used together with Spring for super easy configuration and setup, detailed in the following section.

## Configuration and setup
If you followed the advice in the first part of this tutorial you already have some spring support in your project. In your project, create or add the following contents to your Spring context configuration. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd">

    <bean id="store" class="se.cs.eventsourcing.infrastructure.store.jdbc.JdbcEventStore" />
    <bean id="changeSetRepository" class="se.cs.eventsourcing.infrastructure.store.jdbc.JdbcChangeSetRepository" />
</beans>
```

So far we have defined two beans - store and changeSetRepository - where the former one is the jdbc event store implementation and the latter one a jdbc powered change set repository. If you're unfamiliar with the concept of change sets in casual-eventsourcing you can read up on it over here. Before we can be happy and dance away we also need to set some properties to setup the data source. For a H2 setup, add the following in a property file somewhere in the class path (e.g. in src/main/resources/application.properties):

```
liquibase.changeLog=classpath:/liquibase/db.changelog-master.xml
jdbc.driverClassName=org.h2.Driver
jdbc.url=jdbc:h2:mem:testdb
jdbc.username=
jdbc.password=
```