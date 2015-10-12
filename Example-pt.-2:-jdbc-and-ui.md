In the first part of this tutorial we basically created everything we need in an event sourcing setup - at least if we just want to play around with the concept. Using the InMemoryEventStore for any purpose other than just trying casual-eventsourcing out is not recommended at all. As we are dead serious in our time reporting application we naturally have to do something about this, so we turn to the eventsourcing-store-jdbc module. This module is a jdbc implementation of the event store that can be used together with Spring for super easy configuration and setup, detailed in the following section.

## Configuration and setup
If you followed the advice in the first part of this tutorial you already have some spring support in your project. This makes configuration and setup much simpler as eventsourcing-store-jdbc is rigged to be used with spring. In the resources folder of that module there is an example context file that can be used as template for your configuration. For the purposes of this example project we can copy and add the file to the resources folder (src/main/resources/jdbcStoreContext.xml). The file contents are as follows:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:tx="http://www.springframework.org/schema/tx"
       xsi:schemaLocation="
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd
        http://www.springframework.org/schema/tx
        http://www.springframework.org/schema/tx/spring-tx.xsd">

    <context:component-scan base-package="se.cs.eventsourcing.infrastructure.store" />

    <bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
        <property name="driverClassName" value="org.h2.Driver"/>
        <property name="url" value="jdbc:h2:mem:testdb"/>
        <property name="username" value=""/>
        <property name="password" value=""/>
    </bean>

    <tx:annotation-driven transaction-manager="txManager" proxy-target-class="true" />
    <bean id="txManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
        <property name="dataSource" ref="dataSource" />
    </bean>

    <bean id="liquibase" class="liquibase.integration.spring.SpringLiquibase">
        <property name="dataSource" ref="dataSource" />
        <property name="changeLog" value="classpath:liquibase/db.changelog-master.xml" />
        <property name="contexts" value="test, production" />
    </bean>

    <bean id="objectMapper" class="com.fasterxml.jackson.databind.ObjectMapper" />
</beans>
```
In the same file (or another context file if you will) we also add the following:


```xml
    ...
    <bean id="store" class="se.cs.eventsourcing.infrastructure.store.jdbc.JdbcEventStore" />
    <bean id="changeSetRepository" class="se.cs.eventsourcing.infrastructure.store.jdbc.JdbcChangeSetRepository" />
    ...
```

The addition to our context involves two beans - store and changeSetRepository - where the former one is the jdbc event store implementation and the latter one a jdbc powered change set repository. If you're unfamiliar with the concept of change sets in casual-eventsourcing you can read up on it over here. Before we can be happy and dance away we also need to set some properties to setup the data source. For a H2 setup, add the following in a property file somewhere in the class path (e.g. in src/main/resources/application.properties):

```
liquibase.changeLog=classpath:/liquibase/db.changelog-master.xml
jdbc.driverClassName=org.h2.Driver
jdbc.url=jdbc:h2:mem:testdb
jdbc.username=
jdbc.password=
```