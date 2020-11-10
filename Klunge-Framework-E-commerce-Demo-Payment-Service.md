# PAYMENT SERVICE

## Event Store
Where all our events will be stored? Event Store stores under the Cassandra.

So we have to create tables and views before running the application;

```sql
CREATE KEYSPACE IF NOT EXISTS eventapis WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};
DROP TABLE IF EXISTS eventapis.paymentevents ;
CREATE TABLE eventapis.paymentevents (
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

CREATE MATERIALIZED VIEW eventapis.paymentevents_byOps AS
  SELECT
    opId,
    entityId,
    version,
    eventType,
    opDate,
    status,
    auditinfo,
    eventData
  FROM eventapis.paymentevents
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
    <artifactId>payment-service</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>${project.artifactId}</name>
    <description>Example Stock Service built by EventApis and Spring Boot</description>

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

# The Payment Service Application
Let’s start coding! We’ll write a payment service application where we can manage payment.

![alt text](https://github.com/klunge/KlungeFramework/blob/master/demo-images/payment_flow.png)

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

- Payment process

Let’s define the event for payment process:

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class PaymentInformation {
    private String paymentAddress;
    private float amount;
    private String cardInformation;
}
```

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class PaymentProcessEvent extends ReceivedEvent {

    private PaymentInformation paymentInformation;
}
```

```java
@Slf4j
@Service
public class PaymentProcessEventHandler implements EventHandler<PaymentProcessEvent> {

	private final EventRepository eventRepository;

	@Autowired
	public PaymentProcessEventHandler(EventRepository eventRepository) {
		this.eventRepository = eventRepository;
	}

	@KafkaListener(topics = "PaymentProcessEvent", containerFactory = "eventsKafkaListenerContainerFactory")
	public EventKey execute(PaymentProcessEvent event) throws EventStoreException, ConcurrentEventException, PaymentException {
		PaymentSuccessEvent paymentSuccessEvent = PaymentSuccessEvent.builder()
				.paymentAddress(event.getPaymentInformation().getPaymentAddress())
				.orderId(event.getSender().getEntityId())
				.build();
		if (event.getPaymentInformation().getAmount() > 2000)
			throw new PaymentException("Bla Bla");
		if (event.getPaymentInformation().getAmount() > 1000) {
			PaymentFailedEvent paymentFailedEvent = PaymentFailedEvent.builder()
					.orderId(event.getSender().getEntityId())
					.paymentAddress(event.getPaymentInformation().getPaymentAddress())
					.build();
			return eventRepository.recordAndPublish(paymentFailedEvent);
		}

		return eventRepository.recordAndPublish(paymentSuccessEvent);

	}
}
```

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class PaymentSuccessEvent extends PublishedEvent {

    private String orderId;

    private String paymentAddress;

    private float amount;

    @JsonView(Views.RecordedOnly.class)
    private String cardInformation;

    private EventType eventType = EventType.EVENT;
}
```

```java
@Component
public class PaymentSuccessSpec extends EntityFunctionSpec<Payment, PaymentSuccessEvent> {
	public PaymentSuccessSpec() {
		super((payment, event) -> {
			PaymentSuccessEvent createOrderCommandDto = event.getEventData();
			payment.setOrderId(createOrderCommandDto.getOrderId());
			payment.setAmount(createOrderCommandDto.getAmount());
			payment.setCardInformation(createOrderCommandDto.getCardInformation());
			payment.setPaymentAddress(createOrderCommandDto.getPaymentAddress());
			payment.setState(PaymentState.PAID);
			return payment;
		});
	}
}
```

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class PaymentSuccessEvent extends ReceivedEvent {

    private String orderId;
}
```

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class PaymentSuccessEventHandler implements EventHandler<PaymentSuccessEvent> {

    private final ViewQuery<Order> orderQuery;

    private final EventRepository eventRepository;

    @Override
    @KafkaListener(topics = "PaymentSuccessEvent", containerFactory = "eventsKafkaListenerContainerFactory")
    public EventKey execute(PaymentSuccessEvent dto) throws EventStoreException, ConcurrentEventException {
        Order order = orderQuery.queryEntity(dto.getOrderId());

        if (order.getState() == OrderState.PAYMENT_READY) {
            log.info("Payment is processing : " + dto);
            return eventRepository.recordAndPublish(order.getEventKey(), OrderPaidEvent.builder().paymentId(dto.getSender().getEntityId()).build());
        } else
            throw new EventStoreException("Order state is not valid for this Operation: " + dto);
    }
}
```

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class OrderPaidEvent extends PublishedEvent {

    private String paymentId;

    private EventType eventType = EventType.OP_SUCCESS;

}
```

```java
@Component
public class OrderPaidSpec extends EntityFunctionSpec<Order, OrderPaidEvent> {
	public OrderPaidSpec() {
		super((order, event) -> {
			OrderPaidEvent eventData = event.getEventData();
			order.setPaymentId(eventData.getPaymentId());
			order.setState(OrderState.PAID);
			return order;
		});
	}
}
```

Klunge config for payment service, we must add these configs klunge take necessary configs;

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
    public AggregateListener snapshotRecpayment(ViewQuery<Payment> paymentViewRepository, // View Query with Function Specs
            EventRepository paymentEventRepository, // Event Repository to mark failed events
            PaymentRepository paymentRepository,      // Jpa Repository to record snapshots
            Optional<List<RollbackSpec>> rollbackSpecs // Custom Rollback Specs for Event Failures
    ) {
        return new AggregateListener(paymentViewRepository, paymentEventRepository, paymentRepository, rollbackSpecs
                .orElseGet(ArrayList::new), objectMapper);
    }

    @Bean
    public ViewQuery<Payment> paymentViewRepository(List<EntityFunctionSpec<Payment, ?>> functionSpecs, EventApisConfiguration eventApisConfiguration) {
        return new CassandraViewQuery<>(
                eventApisConfiguration.getTableNameForEvents("payment"),
                cassandraSession, objectMapper, functionSpecs);
    }

    @Bean
    public EventRecorder paymentPersistentEventRepository(EventApisConfiguration eventApisConfiguration, IUserContext userContext) {
        return new CassandraEventRecorder(eventApisConfiguration
                .getTableNameForEvents("payment"), cassandraSession, operationContext, userContext, new ObjectMapper());
    }

    @Bean
    public EventRepository paymentEventRepository(EventRecorder paymentEventRecpayment, IOperationRepository operationRepository) {
        return new CompositeRepositoryImpl(paymentEventRecpayment, new ObjectMapper(), operationRepository);
    }

    @Bean
    public DataMigrationService dataMigrationService(EventRecorder paymentEventRecpayment, ViewQuery<Payment> paymentViewQuery, PaymentRepository paymentRepository) {
        return new DataMigrationService(paymentEventRecpayment, paymentViewQuery, paymentRepository);
    }

}
```

and payment service properties for klunge;

```yaml
eventapis:
  baseEventsPackage: com.example.paymentservice.event
  storeConfig:
    contactPoints: ${CASSANDRA_HOST:localhost}:${CASSANDRA_PORT:9042}
    keyspaceName: eventapis
    username: cassandra
    password: cassandra
  eventRecords:
    payment: paymentevents
  eventBus:
    bootstrapServers: ${KAFKA_HOST:localhost}:${KAFKA_PORT:9092}
    consumer:
      groupId: payment-service-group
```