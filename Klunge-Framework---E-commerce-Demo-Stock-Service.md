# STOCK SERVICE

## Event Store
Where all our events will be stored? Event Store stores under the Cassandra.

So we have to create tables and views before running the application;

```sql
CREATE KEYSPACE IF NOT EXISTS eventapis WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};
DROP TABLE IF EXISTS eventapis.stockevents ;
CREATE TABLE eventapis.stockevents (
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

CREATE MATERIALIZED VIEW eventapis.stockevents_byOps AS
  SELECT
    opId,
    entityId,
    version,
    eventType,
    opDate,
    status,
    auditinfo,
    eventData
  FROM eventapis.stockevents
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
    <artifactId>stock-service</artifactId>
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

# The Stock Service Application
Let’s start coding! We’ll write a stock service application where we can manage stock.

![alt text](https://github.com/klunge/KlungeFramework/blob/master/demo-images/stock_flow.png)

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

- Register a Stock

Let’s define the command to register a new stock:

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class CreateStockCommand {

	private String stockName;

	private long remainingStock;
}
```

We’ll identify our stocks by a name and a remaining stock count.

Let’s start writing the Stock aggregate:

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class CreateStockCommandHandler implements CommandHandler {

	private final StockMapper mapper;

	private final EventRepository eventRepository;

	private final AddStockCommandHandler addStockCommandHandler;

	@Command
	public EventKey execute(CreateStockCommand command) throws StockException {
		EventKey eventKey = null;
		try {
			eventKey = eventRepository.recordAndPublish(mapper.toEvent(command));
		}
		catch (EventStoreException | ConcurrentEventException exception) {
			log.error("Exception is caught while creating stock {}", eventKey.getEntityId());
			throw new StockException(String.format("Can not create stock({})", eventKey.getEntityId()));
		}
		return eventKey;
	}
}
```

Klunge will scan for methods annotated with @Command where the Klunge framework will invoke them after trigger a command of the matching type.

The constructor with the CreateStockCommand command states the aggregate will be created using this command.

The other protected constructor is used by Klunge to instantiate existing aggregates from events.

And as we already said, the events define the state of the aggregates, so we need to register this creation with a new event:

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class StockCreatedEvent extends PublishedEvent {

    private String stockName;

    private long remainingStock;

    private EventType eventType = EventType.OP_SINGLE;
}
```
the EntityFunctionSpec methods to listen events of a concrete type and that manipulate the aggregates. 

```java
@Component
public class StockCreatedSpec extends EntityFunctionSpec<Stock, StockCreatedEvent> {
	public StockCreatedSpec() {
		super((stock, event) -> {
			StockCreatedEvent eventData = event.getEventData();
			stock.setRemainingStock(0);
			stock.setStockName(eventData.getStockName());
			stock.setState(StockState.INUSE);
			return stock;
		});
	}
}
```

## Register a Stock

Let’s write this command:

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class AddStockCommand {

	private long stockToAdd;

	private String stockId;
}
```
Let’s create the Add Stock aggregate:

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class AddStockCommandHandler implements CommandHandler {

    private final ViewQuery<Stock> viewQuery;

    private final EventRepository eventRepository;

    @Command
    public EventKey execute(AddStockCommand command) throws StockException {
        try {
            Stock stock = viewQuery.queryEntity(command.getStockId());

            if (command.getStockToAdd() > 1000000) {
                throw new StockException("Invalid Stock to Add");
            }
            StockAddedEvent event = StockAddedEvent.builder().addedStock(command.getStockToAdd()).build();
            return eventRepository.recordAndPublish(stock.getEventKey(), event);
        }
        catch (EventStoreException | ConcurrentEventException exception) {
            log.error("Exception is caught while adding stock {}", command.getStockId());
            throw new StockException(String.format("Can not add stock({})", command.getStockId()));
        }
    }
}
```

Where StockAddedEvent class is:

```java
@Value
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class StockAddedEvent extends PublishedEvent {
    private long addedStock;

    private EventType eventType = EventType.OP_SINGLE;
}
```

Where StockAddedSpec class is:

```java
@Component
public class StockAddedSpec extends EntityFunctionSpec<Stock, StockAddedEvent> {
	public StockAddedSpec() {
		super((stock, event) -> {
			StockAddedEvent eventData = event.getEventData();
			stock.setRemainingStock(stock.getRemainingStock() + eventData.getAddedStock());
			return stock;
		});
	}
}
```

We have to create entity for keeping last state of aggreated data so that is going to persist data:

```java
public enum StockState {
    INUSE, OUT, HOLD, DELETED
}
```

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
@Entity(name = "STOCK")
public class Stock extends JpaEntity {

    private String stockName;

    private long remainingStock;

    @Enumerated(EnumType.STRING)
    private StockState state;

}
```

We’ll use a JPA repository and Postgresql as a RDBMS database.
Then, create the repository using Spring Data:

```java
@Repository
public interface StockRepository extends JpaRepository<Stock, String>, QuerydslPredicateExecutor<Stock>, SnapshotRepository<Stock, String> {
}
```
And that’s all!

Queries
We are done with the use cases and commands. We’ll work now about how to expose our data outside.

- Query List of Stocks

If we own the repository where our data is stored, we could only read the data from the repository provided by Spring Data:

```java
@Api(value = "Stock Resource", tags = "stocks")
public interface StockQueryResource {

	@GetMapping(value = "/stocks/{stockId}")
	Stock findStockById(@PathVariable("stockId") String stockId);

	@GetMapping(value = "/stocks/{stockId}/history")
	List<EntityEvent> findStockHistoriesByStockId(@PathVariable("stockId") String stockId) throws StockException;

	@GetMapping(value = "/stocks/{stockId}/{version}")
	Stock findStockByIdAndVersion(@PathVariable("stockId") String stockId, @PathVariable("version") Integer version) throws StockException;

	@GetMapping(value = "/stocks")
	Page<Stock> findStocks(@QuerydslPredicate(root = Stock.class) Predicate predicate, Pageable pageable);
	
}
```

```java
@Slf4j
@RestController
@RequiredArgsConstructor
public class StockQueryApiController implements StockQueryResource {

    private final ViewQuery<Stock> viewQuery;
    
    private final StockRepository repository;

    @Override
    @SneakyThrows
    public Stock findStockById(String stockId) {
        return repository.findById(stockId).orElseThrow(() -> new StockException(String.format("There is no stock with %s", stockId)));
    }

    @Override
    public List<EntityEvent> findStockHistoriesByStockId(String stockId) throws StockException {
        List<EntityEvent> history;
        try {
            history = viewQuery.queryHistory(stockId);
        }
        catch (EventStoreException exception) {
            log.error("Exception is caught while querying stock with {}", stockId);
            throw new StockException(String.format("There is no stock with %s", stockId));
        }
        return history;
    }

    @Override
    public Stock findStockByIdAndVersion(String stockId, Integer version) throws StockException {
        Stock stock;
        try {
            stock = Objects.isNull(version) ? viewQuery.queryEntity(stockId) : viewQuery
                    .queryEntity(stockId, version);
        }
        catch (EventStoreException exception) {
            log.error("Exception is caught while querying stock with {}, {}", stockId, version);
            throw new StockException(String
                    .format("There is no stock with %s id and %s version", stockId, version));
        }
        return stock;
    }

    @Override
    public Page<Stock> findStocks(Predicate predicate, Pageable pageable) {
        return repository.findAll(predicate, pageable);
    }
}
```

Command Queries:

```java
@Api(value = "Stock Resource", tags = "stocks")
public interface StockCommandResource {

	@PostMapping(value = "/stocks/{stockId}")
	EventKey addStock(@PathVariable String stockId, @RequestBody AddStockDto dto) throws StockException;

	@PostMapping(value = "/stocks")
	EventKey createStock(@RequestBody CreateStockDto dto) throws StockException;
}
```

```java
@Slf4j
@RestController
@RequiredArgsConstructor
public class StockCommandApiController implements StockCommandResource {

	private final StockMapper mapper;

	private final AddStockCommandHandler addStockCommandHandler;

	private final CreateStockCommandHandler createStockCommandHandler;

	@Override
	public EventKey addStock(String stockId, AddStockDto dto) throws StockException {
		return addStockCommandHandler.execute(mapper.toCommand(stockId, dto));
	}

	@Override
	public EventKey createStock(CreateStockDto dto) throws StockException{
		return createStockCommandHandler.execute(mapper.toCommand(dto));
	}
}
```

### **Stock Create**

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
      "raw":"{ 'stockName': 'Klunge Stock', 'remainingStock': '3'}",
      }
    },
    "url":{
      "raw":"{{baseUrl}}/stocks",
      "host":[
        "{{baseUrl}}"
      ],
      "path":[
        "stocks"
      ]
    }
  }
```
```json
 "response":{
  "body":{
    "mode":"raw",
    "raw":"{ 'entityId': '5c714d10-3106-477a-b3c9-2c64c298c7fd', 'version': '0'}",
  }
}
```

### **Stock Add**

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
      "raw":"{ 'stockToAdd': '300', 'stockId': '5c714d10-3106-477a-b3c9-2c64c298c7fd'}",
      }
    },
    "url":{
      "raw":"{{baseUrl}}/stocks/5c714d10-3106-477a-b3c9-2c64c298c7fd",
      "host":[
        "{{baseUrl}}"
      ],
      "path":[
        "stocks"
      ]
    }
  }
```
```json
 "response":{
  "body":{
    "mode":"raw",
    "raw":"{ 'entityId': '5c714d10-3106-477a-b3c9-2c64c298c7fd', 'version': '1'}",
  }
}
```

Klunge config for stock service, we must add these configs klunge take necessary configs;

```java
@Configuration
@Slf4j
public class EventapiConfig {

    @Autowired
    private CassandraSession cassandraSession;

    @Autowired
    private ObjectMapper objectMapper;

    @Autowired
    private OperationContext operationContext;

    @Bean
    AggregateListener snapshotRecorder(
            ViewQuery<Stock> stockViewRepository,
            EventRepository stockEventRepository,
            StockRepository stockRepository,
            Optional<List<RollbackSpec>> rollbackSpecs
    ) {
        return new AggregateListener(stockViewRepository, stockEventRepository, stockRepository, rollbackSpecs.orElseGet(ArrayList::new), objectMapper);
    }

    @Bean
    ViewQuery<Stock> stockViewRepository(
            List<EntityFunctionSpec<Stock, ?>> functionSpecs, EventApisConfiguration eventApisConfiguration
    ) {
        return new CassandraViewQuery<>(
                eventApisConfiguration.getTableNameForEvents("stock"),
                cassandraSession, objectMapper, functionSpecs
        );
    }

    @Bean
    EventRecorder stockPersistentEventRepository(EventApisConfiguration eventApisConfiguration, IUserContext userContext) {
        return new CassandraEventRecorder(
                eventApisConfiguration.getTableNameForEvents("stock"),
                cassandraSession,
                operationContext,
                userContext,
                new ObjectMapper()
        );
    }

    @Bean
    EventRepository stockEventRepository(EventRecorder stockEventRecorder, IOperationRepository operationRepository) {
        return new CompositeRepositoryImpl(stockEventRecorder, new ObjectMapper(), operationRepository);
    }

}
```

and stock service properties for klunge;

```yaml
eventapis:
  baseEventsPackage: com.example.stockservice.event
  storeConfig:
    contactPoints: ${CASSANDRA_HOST:localhost}:${CASSANDRA_PORT:9042}
    keyspaceName: eventapis
    username: cassandra
    password: cassandra
  eventRecords:
    stock: stockevents
  eventBus:
    bootstrapServers: ${KAFKA_HOST:localhost}:${KAFKA_PORT:9092}
    consumer:
      groupId: stock-service-group
```
