# kafka-shop-order-service

Places orders from carts. An order starts as `pending` and becomes validated or refused when the validation result arrives.

Part of **Kafka Shop**, a small e-commerce system made of Spring Boot microservices that talk over HTTP and
Kafka. To run the whole shop with Kafka, the databases and the observability stack, see
[kafka-shop-platform](https://github.com/lukaszmrowka-prog/kafka-shop-platform).

| | |
|---|---|
| Port | 8085 |
| Data store | MySQL |
| Calls over HTTP | cart-service |
| Consumes from Kafka | `orderStatusTopic` |
| Publishes to Kafka | `orderPlacedTopic`, `notificationTopic` |

## Build and run

```bash
mvn -DskipTests package            # Java 17
docker build -t kafka-shop/order-service .
```

Spring Boot 3.1.4, Spring Cloud 2022.0.4. The image includes the OpenTelemetry Java agent; it is enabled
with `JAVA_TOOL_OPTIONS=-javaagent:/otel/opentelemetry-javaagent.jar`.

## Origin

Split out of [Kharzixen/Microservices-Project-With-Kafka](https://github.com/Kharzixen/Microservices-Project-With-Kafka) (module
`Microservices-parent/order-service`), with that module's git history.
