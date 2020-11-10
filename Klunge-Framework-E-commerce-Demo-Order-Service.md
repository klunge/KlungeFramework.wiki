# ORDER SERVICE

## Event Store
Where all our events will be stored? Event Store stores under the Cassandra.

So we have to create tables and views before running the application;

```sql
CREATE KEYSPACE IF NOT EXISTS eventapis WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};
DROP TABLE IF EXISTS eventapis.orderevents ;
CREATE TABLE eventapis.orderevents (
  entityId  ASCII,
  version   INT,
  eventType ASCII,
  opId      ASCII,
  opDate    TIMESTAMP,
  status    ASCII,
  auditinfo ASCII,
  eventData VARCHAR,
  PRIMARY KEY (entityId, version)
);

CREATE MATERIALIZED VIEW eventapis.orderevents_byOps AS
  SELECT
    opId,
    entityId,
    version,
    eventType,
    opDate,
    status,
    auditinfo,
    eventData
  FROM eventapis.orderevents
  WHERE opId IS NOT NULL AND entityId IS NOT NULL AND version IS NOT NULL
  PRIMARY KEY (opid, entityId, VERSION );
```

## Aggregates
Aggregates doing by the specs that are produce the last state of all events aggregation and then recorded to entity tables by SnapshotRepository.

## What are the klunge framework uses other technologies?
- Event Bus: Kafka
- Event Store: Cassandra
- Snapshot Store: Oracle, Postgres, etc.

### Event types are standart in klunge;

_EVENT OP_TYPE:_
- OP_START (begin transaction)
- OP_EVENT (do something)
- OP_SUCCESS (end transaction)
- OP_SINGLE (do something in an event)

Produces events must have an event type. When we give simple workflow;
- All events record to Cassandra table
- If success events consumes run aggregate functions.
- Aggregate functions all data fetch from Cassandra.
- Aggregated data register to snapshot.

# Getting Started

# Klunge Framework: Maven Dependencies

We’ll use the Klunge maven dependencies in the *pom.xml* for all our projects:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns="http://maven.apache.org/POM/4.0.0"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.2.6.RELEASE</version>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>order-service</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>${project.artifactId}</name>
    <description>Example Order Service built by EventApis and Spring Boot</description>

    <properties>
        <java.version>11</java.version>
        <evetapis.version>0.7.0</evetapis.version>
        <org.mapstruct.version>1.3.1.Final</org.mapstruct.version>
        <spring-cloud.version>Hoxton.SR4</spring-cloud.version>
        <docker.user>example</docker.user>
        <apt.maven.version>1.1.3</apt.maven.version>
        <cassandra-driver-core.version>3.8.0</cassandra-driver-core.version>
        <throwing-function.version>1.3</throwing-function.version>
        <commons-collections4.version>4.4</commons-collections4.version>
        <commons-lang3.version>3.9</commons-lang3.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>${spring-cloud.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            <dependency>
                <groupId>com.google.guava</groupId>
                <artifactId>guava</artifactId>
                <version>20.0</version>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <!-- Klunge -->
        <dependency>
            <groupId>com.kloia.eventapis</groupId>
            <artifactId>spring-integration</artifactId>
            <version>${evetapis.version}</version>
        </dependency>
        <dependency>
            <groupId>com.kloia.eventapis</groupId>
            <artifactId>spring-jpa-view</artifactId>
            <version>${evetapis.version}</version>
        </dependency>
        <dependency>
            <groupId>com.kloia.eventapis</groupId>
            <artifactId>java-api</artifactId>
            <version>${evetapis.version}</version>
        </dependency>
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
            <version>${commons-lang3.version}</version>
        </dependency>
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-collections4</artifactId>
            <version>${commons-collections4.version}</version>
        </dependency>
        <dependency>
            <groupId>com.datastax.cassandra</groupId>
            <artifactId>cassandra-driver-core</artifactId>
            <version>${cassandra-driver-core.version}</version>
        </dependency>
        <dependency>
            <groupId>pl.touk</groupId>
            <artifactId>throwing-function</artifactId>
            <version>${throwing-function.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-openfeign</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.kafka</groupId>
            <artifactId>spring-kafka</artifactId>
        </dependency>

        <!-- Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Data JPA-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>com.querydsl</groupId>
            <artifactId>querydsl-jpa</artifactId>
            <version>${querydsl.version}</version>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!--Utility-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-configuration-processor</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>

        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>

        <!-- Testing -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
            <exclusions>
                <exclusion>
                    <groupId>org.junit.vintage</groupId>
                    <artifactId>junit-vintage-engine</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <dependency>
            <groupId>org.springframework.kafka</groupId>
            <artifactId>spring-kafka-test</artifactId>
            <scope>test</scope>
        </dependency>

        <!-- Swagger -->
        <dependency>
            <groupId>io.springfox</groupId>
            <artifactId>springfox-swagger2</artifactId>
            <version>2.9.2</version>
        </dependency>

        <dependency>
            <groupId>io.springfox</groupId>
            <artifactId>springfox-swagger-ui</artifactId>
            <version>2.9.2</version>
        </dependency>

        <!-- MapStruct -->
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct-jdk8</artifactId>
            <version>${org.mapstruct.version}</version>
        </dependency>

        <!-- Actuator -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
    </dependencies>

    <build>
        <finalName>stock-service</finalName>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.5.1</version> <!-- or newer version -->
                <configuration>
                    <source>11</source> <!-- depending on your project -->
                    <target>11</target> <!-- depending on your project -->
                    <annotationProcessorPaths>
                        <path>
                            <groupId>org.mapstruct</groupId>
                            <artifactId>mapstruct-processor</artifactId>
                            <version>${org.mapstruct.version}</version>
                        </path>
                        <!-- other annotation processors -->
                        <path>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                            <version>1.18.12</version>
                        </path>
                    </annotationProcessorPaths>
                </configuration>
            </plugin>
            <plugin>
                <groupId>com.mysema.maven</groupId>
                <artifactId>apt-maven-plugin</artifactId>
                <version>${apt.maven.version}</version>
                <executions>
                    <execution>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>process</goal>
                        </goals>
                        <configuration>
                            <outputDirectory>target/generated-sources/java</outputDirectory>
                            <processor>com.querydsl.apt.jpa.JPAAnnotationProcessor</processor>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>com.spotify</groupId>
                <artifactId>dockerfile-maven-plugin</artifactId>
                <version>1.4.13</version>
                <executions>
                    <execution>
                        <id>default</id>
                        <goals>
                            <goal>build</goal>
                            <goal>push</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <repository>${docker.user}/${project.name}</repository>
                    <tag>${project.version}</tag>
                    <buildArgs>
                        <JAR_FILE>${project.build.finalName}.jar</JAR_FILE>
                    </buildArgs>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

# The Order Service Application
Let’s start coding! We’ll write a order service application where we can manage order.

![alt text](https://github.com/klunge/KlungeFramework/blob/master/demo-images/order_flow.png)

## Application: Spring Boot

We’ll use Spring Boot which is the easiest way to startup our application:

```java
@SpringBootApplication
public class Application {

	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}
}
```

Commands: Use Cases
The commands are the use cases of our application and needs to verify the data is correct before adding an event. Therefore, we don’t need to validate the events afterwards.

- Register a Order

Let’s define the command to register a new order:

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class CreateOrderCommand {

	private String stockId;

	private int orderAmount;

	private String description;
}
```

We’ll identify our orders by a order amounti, description and stock id.

Let’s start writing the Order aggregate:

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class CreateOrderCommandHandler implements CommandHandler {

    private final OrderMapper mapper;

    private final EventRepository eventRepository;


    @Command
    public EventKey execute(CreateOrderCommand command) throws OrderException {
        EventKey eventKey;
        try {
            eventKey = eventRepository.recordAndPublish(mapper.toEvent(command));
        }
        catch (EventStoreException | ConcurrentEventException exception) {
            log.error("Exception is caught while creating account");
            throw new OrderException(String.format("Account can not be created", command));
        }
        return eventKey;
    }
}
```

Klunge will scan for methods annotated with @Command where the Klunge framework will invoke them after trigger a command of the matching type.

The constructor with the CreateOrderCommand command states the aggregate will be created using this command.

The other protected constructor is used by Klunge to instantiate existing aggregates from events.

And as we already said, the events define the state of the aggregates, so we need to register this creation with a new event:

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class OrderCreatedEvent extends PublishedEvent {

    private String stockId;

    private int orderAmount;

    private String description;

    private EventType eventType = EventType.OP_SINGLE;
}
```

the EntityFunctionSpec methods to listen events of a concrete type and that manipulate the aggregates. 

```java
@Component
public class OrderCreatedSpec extends EntityFunctionSpec<Order, OrderCreatedEvent> {
	public OrderCreatedSpec() {
		super((order, event) -> {
			OrderCreatedEvent createOrderCommandDto = event.getEventData();
			order.setStockId(createOrderCommandDto.getStockId());
			order.setOrderAmount(createOrderCommandDto.getOrderAmount());
			order.setDescription(createOrderCommandDto.getDescription());
			order.setState(OrderState.INITIAL);
			return order;
		});
	}
}
```
## Register a Stock

Let’s write this command:

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class PaymentInformation {

    private float amount;

    private String paymentAddress;

    private String cardInformation;

}
```

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class ProcessOrderCommand {

	private String orderId;

	private PaymentInformation paymentInformation;
}
```

Let’s create the Add Order Process aggregate:

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class ProcessOrderCommandHandler implements CommandHandler {

	private final ViewQuery<Order> viewQuery;

	private final EventRepository eventRepository;

	@Command
	public EventKey execute(ProcessOrderCommand command) throws OrderException {
		try {
			Order order = viewQuery.queryEntity(command.getOrderId());
			if (order.getState() != OrderState.INITIAL) {
				throw new OrderException("Order state is not valid for this operation" + command);
			}
			ReserveStockEvent event = ReserveStockEvent.builder()
					.stockId(order.getStockId())
					.numberOfItemsSold(order.getOrderAmount())
					.paymentInformation(command.getPaymentInformation())
					.build();
			return eventRepository.recordAndPublish(order, event);
		}
		catch (EventStoreException | ConcurrentEventException exception) {
			log.error("Exception is caught while processing order {}", command.getOrderId());
			throw new OrderException(String.format("Can not process order({})", command.getOrderId()));
		}
	}
}
```
Actually we have seen events consumes by itselves by the services but now this event create event chain to payment success;

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class ReserveStockEvent extends PublishedEvent {

    private String stockId;

    private long numberOfItemsSold;

    @JsonView(Views.RecordedOnly.class)
    private PaymentInformation paymentInformation;

    private EventType eventType = EventType.OP_START;

}
```
I would like to pay your attention this event is going to extends PublishedEvent.

*ReserveStockSpec.java*

```java
@Component
public class ReserveStockSpec extends EntityFunctionSpec<Order, ReserveStockEvent> {
	public ReserveStockSpec() {
		super((order, event) -> {
			ReserveStockEvent eventData = event.getEventData();
			PaymentInformation paymentInformation = eventData.getPaymentInformation();
			order.setPaymentAddress(paymentInformation.getPaymentAddress());
			order.setAmount(paymentInformation.getAmount());
			order.setCardInformation(paymentInformation.getCardInformation());
			order.setState(OrderState.RESERVING_STOCK);
			return order;
		});
	}
}
```

## Stock Service

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class ReserveStockEvent extends ReceivedEvent {

    private String stockId;

    private long numberOfItemsSold;

}
```

Aggregate order stock;

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class ReserveStockEventHandler implements EventHandler<ReserveStockEvent> {

    private final ViewQuery<Stock> stockQuery;

    private final EventRepository eventRepository;

    @Override
    @KafkaListener(topics = "ReserveStockEvent", containerFactory = "eventsKafkaListenerContainerFactory")
    public EventKey execute(ReserveStockEvent event) throws Exception {
        Stock stock = stockQuery.queryEntity(event.getStockId());
        if (stock.getRemainingStock() >= event.getNumberOfItemsSold()) {
            StockReservedEvent stockReservedEvent = StockReservedEvent.builder()
                    .orderId(event.getSender().getEntityId())
                    .numberOfItemsSold(event.getNumberOfItemsSold())
                    .build();
            try {
                return eventRepository.recordAndPublish(new EventKey(stock.getId(), stock.getVersion() - 1), stockReservedEvent, () -> new StockConcurrencyResolver(stockQuery, event));
            } catch (StockNotEnoughException e) {
                return recordStockNotEnough(event, stock);
            } catch (Exception e) {
                log.error(e.getMessage(), e);
                return stock.getEventKey();
            }
        } else
            return recordStockNotEnough(event, stock);
    }

    private EventKey recordStockNotEnough(ReserveStockEvent reserveStockEvent, Stock stock) throws EventStoreException, com.kloia.eventapis.cassandra.ConcurrentEventException {
        StockNotEnoughEvent stockNotEnoughEvent =  StockNotEnoughEvent.builder()
                .orderId(reserveStockEvent.getStockId())
                .numberOfItemsSold(stock.getRemainingStock())
                .build();
        return eventRepository.recordAndPublish(stock, stockNotEnoughEvent);
    }

    private static class StockConcurrencyResolver implements ConcurrentEventResolver<StockReservedEvent, StockNotEnoughException> {

        private ViewQuery<Stock> stockQuery;
        private ReserveStockEvent reserveStockEvent;

        private int maxTry = 3;
        private int currentTry = 0;

        public StockConcurrencyResolver(ViewQuery<Stock> stockQuery, ReserveStockEvent reserveStockEvent) {
            this.stockQuery = stockQuery;
            this.reserveStockEvent = reserveStockEvent;
        }

        @Override
        public void tryMore() throws StockNotEnoughException {
            if (maxTry <= currentTry++)
                throw new StockNotEnoughException("Cannot allocate stock in Max Try: " + maxTry);
        }

        @Override
        public Pair<EventKey, StockReservedEvent> calculateNext(StockReservedEvent failedEvent, EventKey failedEventKey, int lastVersion) throws StockNotEnoughException, EventStoreException {
            Stock stock = stockQuery.queryEntity(failedEventKey.getEntityId());
            if (stock.getRemainingStock() < reserveStockEvent.getNumberOfItemsSold()) {
                throw new StockNotEnoughException("Out Of Stock Event");
            } else {
                return new ImmutablePair<>(new EventKey(failedEventKey.getEntityId(), stock.getVersion() + 1), failedEvent);
            }
        }
    }
}
```
It's going to be just EVENT so its just part of the process;

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class StockReservedEvent extends PublishedEvent {

    private String orderId;

    private long numberOfItemsSold;

    private EventType eventType = EventType.EVENT;
}
```

```java
@Component
public class StockReservedSpec extends EntityFunctionSpec<Stock, StockReservedEvent> {
	public StockReservedSpec() {
		super((stock, event) -> {
			StockReservedEvent eventData = event.getEventData();
			stock.setRemainingStock(stock.getRemainingStock() - eventData.getNumberOfItemsSold());
			return stock;
		});
	}
}
```

## Order Service

As you know this event going to be received;

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class StockReservedEvent extends ReceivedEvent {

    private String stockId;

    private String orderId;

    private long numberOfItemsSold;
}
```

```java
@Component
@RequiredArgsConstructor
public class StockReservedEventHandler implements EventHandler<StockReservedEvent> {

    private final ViewQuery<Order> viewQuery;

    private final EventRepository eventRepository;

    @Override
    @KafkaListener(topics = "StockReservedEvent", containerFactory = "eventsKafkaListenerContainerFactory")
    public EventKey execute(StockReservedEvent dto) throws EventStoreException, ConcurrentEventException {
        Order order = viewQuery.queryEntity(dto.getOrderId());

        if (order.getState() == OrderState.RESERVING_STOCK) {
            PaymentProcessEvent event = PaymentProcessEvent.builder()
                    .orderId(order.getId())
                    .reservedStockVersion(dto.getSender().getVersion())
                    .paymentInformation(new PaymentInformation(order.getAmount(), order.getPaymentAddress(), order.getCardInformation()))
                    .build();
            log.info("Payment is processing : " + dto);
            return eventRepository.recordAndPublish(order, event);
        } else
            throw new EventStoreException("Order state is not valid for this Operation: " + dto);
    }
}
```

 And last step, it's going produce PaymentProcessEvent;

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class PaymentInformation {

    private float amount;

    private String paymentAddress;

    private String cardInformation;

}
```

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class PaymentProcessEvent extends PublishedEvent {

    private String orderId;

    private int reservedStockVersion;

    private PaymentInformation paymentInformation;

    private EventType eventType = EventType.EVENT;
}
```

```java
@Component
public class PaymentProcessSpec extends EntityFunctionSpec<Order, PaymentProcessEvent> {
	public PaymentProcessSpec() {
		super((order, event) -> {
			PaymentProcessEvent eventData = event.getEventData();
			order.setReservedStockVersion(eventData.getReservedStockVersion());
			order.setState(OrderState.PAYMENT_READY);
			return order;
		});
	}
}
```

```json
  "request":{
    "method":"POST",
    "header":[
      {
        "key":"Content-Type",
        "value":"application/json"
      }
    ],
    "body":{
      "mode":"raw",
      "raw":"{
                'stockId':'5c714d10-3106-477a-b3c9-2c64c298c7fd',
                'orderAmount': 1,
                'description': 'KLUNGE TEST ORDER'
            }",
      }
    },
    "url":{
      "raw":"{{baseUrl}}/orders",
      "host":[
        "{{baseUrl}}"
      ],
      "path":[
        "orders"
      ]
    }
  }
```
```json
 "response":{
  "body":{
    "mode":"raw",
    "raw":"{ 'entityId': 'd6f2ff2b-5601-49e7-aa78-0da13f8a789d', 'version': '0'}",
  }
}
```

### Order Process

```json
  "request":{
    "method":"POST",
    "header":[
      {
        "key":"Content-Type",
        "value":"application/json"
      }
    ],
    "body":{
      "mode":"raw",
      "raw":"{
                'orderId':'d6f2ff2b-5601-49e7-aa78-0da13f8a789d',
                'paymentInformation':{
                    'paymentAddress': 'KLUNGE TEST ADDRESS',
                    'amount': 5.3,
                    'cardInformation': 'VISA'
                }
            }",
      }
    },
    "url":{
      "raw":"{{baseUrl}}/orders/{d6f2ff2b-5601-49e7-aa78-0da13f8a789d}/process"
    }
  }
```
```json
 "response":{
  "body":{
    "mode":"raw",
    "raw":"{ 'entityId': '68a6ac2c-975a-4a2d-943e-44975106f731', 'version': '1'}",
  }
}
```

Klunge config for order service, we must add these configs klunge take necessary configs;

```java
@Slf4j
@Configuration
public class EventapiConfig {

    @Autowired
    CassandraSession cassandraSession;

    @Autowired
    private ObjectMapper objectMapper;

    @Autowired
    private OperationContext operationContext;

    @Bean
    AggregateListener snapshotRecorder(ViewQuery<Order> orderViewRepository, // View Query with Function Specs
                                       EventRepository orderEventRepository, // Event Repository to mark failed events
                                       OrderRepository orderRepository,      // Jpa Repository to record snapshots
                                       Optional<List<RollbackSpec>> rollbackSpecs // Custom Rollback Specs for Event Failures
    ) {
        return new AggregateListener(orderViewRepository, orderEventRepository, orderRepository, rollbackSpecs.orElseGet(ArrayList::new), objectMapper);
    }

    @Bean
    ViewQuery<Order> orderViewRepository(List<EntityFunctionSpec<Order, ?>> functionSpecs, EventApisConfiguration eventApisConfiguration) {
        return new CassandraViewQuery<>(
                eventApisConfiguration.getTableNameForEvents("order"),
                cassandraSession, objectMapper, functionSpecs);
    }

    @Bean
    EventRecorder orderPersistentEventRepository(EventApisConfiguration eventApisConfiguration, IUserContext userContext) {
        return new CassandraEventRecorder(eventApisConfiguration.getTableNameForEvents("order"), cassandraSession, operationContext, userContext, new ObjectMapper());
    }

    @Bean
    EventRepository orderEventRepository(EventRecorder orderEventRecorder, IOperationRepository operationRepository) {
        return new CompositeRepositoryImpl(orderEventRecorder, new ObjectMapper(), operationRepository);
    }

    @Bean
    DataMigrationService dataMigrationService(EventRecorder orderEventRecorder, ViewQuery<Order> orderViewQuery, OrderRepository orderRepository) {
        return new DataMigrationService(orderEventRecorder, orderViewQuery, orderRepository);
    }
}
```
and order service properties for klunge;

```yaml
eventapis:
  baseEventsPackage: com.example.orderservice.event
  storeConfig:
    contactPoints: ${CASSANDRA_HOST:localhost}:${CASSANDRA_PORT:9042}
    keyspaceName: eventapis
    username: cassandra
    password: cassandra
  eventRecords:
    order: orderevents
  eventBus:
    bootstrapServers: ${KAFKA_HOST:localhost}:${KAFKA_PORT:9092}
    consumer:
      groupId: order-service-group
```