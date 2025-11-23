# 🚀 Spring Boot Monitoring Stack (Prometheus + Grafana + Docker)

This project demonstrates how to monitor a Spring Boot 3.x application using:
- 🔍 Prometheus for scraping metrics
- 📊 Grafana for dashboards
- 🐳 Docker Compose for orchestration
- 🧠 Micrometer for metrics collection
- 💬 [Optional] gRPC integration

## 💻 Works on:
✅ Mac M1/M2 (Apple Silicon)  
✅ Intel Linux/Windows  

---

## 🧱 Tech Stack

- Spring Boot 3.x
- Micrometer
- Prometheus
- Grafana
- Docker + Docker Compose
- [Optional] gRPC + Protobuf

---

## 🗂️ Project Structure

```
.
├── src/main/java              # Spring Boot application source code
├── src/main/resources
│   └── application.yml        # Spring Boot configuration
├── prometheus/
│   └── prometheus.yml         # Prometheus config
├── docker-compose.yml         # Prometheus + Grafana containers
├── build.gradle
└── README.md
```

---

## ⚙️ Setup & Run

### 1. Start Spring Boot app

```bash
./gradlew bootRun
```

Or build the JAR and run:

```bash
./gradlew bootJar
java -jar build/libs/your-app.jar
```

### 2. Start Prometheus & Grafana with Docker Compose

```bash
docker-compose up
```

> 🛠️ Mac M1/M2 users: Docker Compose includes `platform: linux/arm64` to avoid architecture errors.

---

## 📈 Metrics Endpoints

- Spring Boot Actuator root: http://localhost:8080/actuator  
- Prometheus scrape endpoint: http://localhost:8080/actuator/prometheus  
- Prometheus UI: http://localhost:9090  
- Grafana UI: http://localhost:3000  

🧪 **Grafana Login**  
Username: `admin`  
Password: `admin`

---

## 📊 Import Dashboard

1. Open Grafana → Dashboards → **Import**  
2. Use Dashboard ID: `4701` (Spring Boot / Micrometer)  
3. Set Prometheus as the data source  
4. Click **Import**

---

## 🔌 Optional: Add gRPC Support

This project can optionally include a gRPC service instrumented with Micrometer metrics.

Example service with a custom timer:

```java
@GrpcService
public class HelloGrpcService extends HelloServiceGrpc.HelloServiceImplBase {

    private final Timer timer;

    public HelloGrpcService(MeterRegistry registry) {
        this.timer = registry.timer("grpc.hello.timer");
    }

    @Override
    public void sayHello(HelloRequest request, StreamObserver<HelloReply> responseObserver) {
        timer.record(() -> {
            HelloReply reply = HelloReply.newBuilder()
                .setMessage("Hello " + request.getName())
                .build();
            responseObserver.onNext(reply);
            responseObserver.onCompleted();
        });
    }
}
```

---

## 🧼 Troubleshooting

### ❌ Prometheus won't start on M1: `exec format error`

➡️ Add `platform: linux/arm64` to the Prometheus service in `docker-compose.yml`.

### ❌ Grafana can't reach Prometheus

➡️ Ensure your Spring Boot app is running and Prometheus `prometheus.yml` uses:

```yaml
static_configs:
  - targets: ['host.docker.internal:8080']
```

---

## 🧪 Sample Custom Metric

```java
@Bean
CommandLineRunner customMetrics(MeterRegistry registry) {
    return args -> {
        Counter.builder("custom.startup.counter")
            .description("Counts how many times app has started")
            .register(registry)
            .increment();
    };
}
```

---

## 🔗 Resources

- [Spring Boot Actuator Docs](https://docs.spring.io/spring-boot/docs/current/actuator-api/html/)
- [Micrometer Docs](https://micrometer.io/docs)
- [Grafana Dashboards](https://grafana.com/grafana/dashboards)
- [Prometheus Docs](https://prometheus.io/docs/introduction/overview/)
- [Project GitHub Repo](https://github.com/viplavfauzdar/springboot-http2-monitoring-grpc-istio-grafana)

---

## 📄 License

MIT — free to use and extend for personal or commercial projects.