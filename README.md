# CAMPS Project Guide

**CAMPS (Corporate Asset Management Procurement System)**  
*Enterprise application for ERP implementation — Fixed Asset Management, Expense Management, Printing & Stationery*  

**Technologies:** Java 17, Spring Boot 3.x, Spring Data JPA, REST API, MySQL 8, JUnit 5, Docker, Maven  
**Author:** amod  
**Date:** 2026-06-16

---

## Table of Contents

1. [Project Overview](#project-overview)  
2. [Technologies and Tools](#technologies-and-tools)  
3. [Setup Instructions](#setup-instructions)  
4. [Project Structure](#project-structure)  
5. [Batch 1 — Core + Fixed Asset Module](#batch-1---core--fixed-asset-module)  
   - Files and code blocks for Batch 1  
6. [Batch 2 — Printing & Stationery Module](#batch-2---printing--stationery-module)  
   - Files and code blocks for Batch 2  
7. [Batch 3 — Expense Management Module](#batch-3---expense-management-module)  
   - Files and code blocks for Batch 3  
8. [Postman and curl Examples](#postman-and-curl-examples)  
9. [Trainer Practice Plan](#trainer-practice-plan)  
10. [Appendix: Extending the Project and CI/CD Notes](#appendix-extending-the-project-and-cicd-notes)

---

## Project Overview

**“CAMPS (Corporate Asset Management Procurement System) is an enterprise application tailored for ERP implementation. It features multiple modules, including Fixed Asset Management, Expense Management, and Printing & Stationery.”**

This guide provides a full, line‑by‑line codebase for CAMPS using Java 17, Spring Boot, Spring Data JPA, REST APIs, MySQL, JUnit 5, and Docker. It is organized into three batches (Core + Fixed Asset, Printing & Stationery, Expense Management) with tests and Docker configuration. Use this guide as a trainer-style workbook: copy files into a Maven project, build, run, and practice the exercises.

---

## Technologies and Tools

- **Java 17** — language and runtime.  
- **Spring Boot 3.x** — application framework.  
- **Spring Data JPA** — ORM and repository abstractions.  
- **MySQL 8** — production database.  
- **JUnit 5 & Testcontainers** — unit and integration testing.  
- **Docker & Docker Compose** — containerized MySQL and app packaging.  
- **Maven** — build and dependency management.  
- **Optional:** Pandoc/wkhtmltopdf for PDF export of this guide.

---

## Setup Instructions

**Prerequisites**
- Java 17 JDK installed
- Maven 3.8+
- Docker & Docker Compose installed
- IDE (IntelliJ, VS Code, Eclipse) recommended

**Commands**
1. Start MySQL:
```bash
docker-compose up -d
```
2. Build the app:
```bash
mvn clean package -DskipTests
```
3. Run the app:
```bash
java -jar target/camps-0.0.1-SNAPSHOT.jar
```
4. Run unit tests:
```bash
mvn test -Dtest=FixedAssetServiceTest
```
5. Run integration tests (Testcontainers):
```bash
mvn test -Dtest=FixedAssetControllerIT
```
6. Build Docker image:
```bash
docker build -t camps-app .
```
7. Run Docker image (example):
```bash
docker run -p 8080:8080 --env SPRING_DATASOURCE_URL=jdbc:mysql://host.docker.internal:3306/camps_db --env SPRING_DATASOURCE_USERNAME=camps --env SPRING_DATASOURCE_PASSWORD=camps_pass camps-app
```

---

## Project Structure

```
camps/
├─ pom.xml
├─ Dockerfile
├─ docker-compose.yml
├─ src/main/resources/
│  ├─ application.properties
│  └─ data.sql
├─ src/main/java/com/yourorg/camps/
│  ├─ CampsApplication.java
│  ├─ config/
│  │  └─ WebConfig.java
│  ├─ exception/
│  │  └─ GlobalExceptionHandler.java
│  ├─ domain/
│  │  └─ (entities per module)
│  ├─ dto/
│  │  └─ (DTOs per module)
│  ├─ repository/
│  │  └─ (JpaRepository interfaces)
│  ├─ service/
│  │  └─ (business logic, schedulers, stubs)
│  └─ controller/
│     └─ (REST controllers)
└─ src/test/java/com/yourorg/camps/
   └─ (unit and integration tests)
```

---

# Batch 1 — Core + Fixed Asset Module

> **Files and code blocks**: paste each file into the corresponding path in your project.

---

### `pom.xml`
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.yourorg</groupId>
  <artifactId>camps</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <packaging>jar</packaging>

  <name>camps</name>
  <description>CAMPS - Corporate Asset Management Procurement System</description>

  <properties>
    <java.version>17</java.version>
    <spring.boot.version>3.2.0</spring.boot.version>
    <testcontainers.version>1.19.0</testcontainers.version>
  </properties>

  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-dependencies</artifactId>
        <version>${spring.boot.version}</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>

  <dependencies>
    <!-- Spring Boot starters -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- MySQL driver -->
    <dependency>
      <groupId>com.mysql</groupId>
      <artifactId>mysql-connector-j</artifactId>
      <scope>runtime</scope>
    </dependency>

    <!-- Validation -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

    <!-- Test -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-test</artifactId>
      <scope>test</scope>
    </dependency>

    <!-- Testcontainers for MySQL integration tests -->
    <dependency>
      <groupId>org.testcontainers</groupId>
      <artifactId>mysql</artifactId>
      <version>${testcontainers.version}</version>
      <scope>test</scope>
    </dependency>

    <dependency>
      <groupId>org.testcontainers</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>${testcontainers.version}</version>
      <scope>test</scope>
    </dependency>

    <!-- HTTP client for Finacle stub (optional) -->
    <dependency>
      <groupId>org.springframework</groupId>
      <artifactId>spring-web</artifactId>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <configuration>
          <source>${java.version}</source>
          <target>${java.version}</target>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

---

### `docker-compose.yml`
```yaml
version: '3.8'
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: camps_db
      MYSQL_USER: camps
      MYSQL_PASSWORD: camps_pass
    ports:
      - "3306:3306"
    volumes:
      - db-data:/var/lib/mysql
volumes:
  db-data:
```

---

### `Dockerfile`
```dockerfile
FROM eclipse-temurin:17-jdk-jammy
VOLUME /tmp
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

---

### `src/main/resources/application.properties`
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/camps_db?useSSL=false&allowPublicKeyRetrieval=true
spring.datasource.username=camps
spring.datasource.password=camps_pass
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
server.port=8080

# JPA timezone handling
spring.jpa.properties.hibernate.jdbc.time_zone=UTC

# Scheduler
spring.main.allow-bean-definition-overriding=true
```

---

### `src/main/resources/data.sql` (FixedAsset rows)
```sql
INSERT INTO fixed_assets (id, asset_tag, name, category, purchase_value, purchase_date, depreciation_rate)
VALUES (1, 'FA-IT-0001', 'Dell Laptop', 'IT', 80000.00, '2023-01-15', 20.0);

INSERT INTO fixed_assets (id, asset_tag, name, category, purchase_value, purchase_date, depreciation_rate)
VALUES (2, 'FA-NIT-0001', 'Office Chair', 'NON-IT', 5000.00, '2022-06-10', 10.0);
```

---

### `src/main/java/com/yourorg/camps/CampsApplication.java`
```java
package com.yourorg.camps;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.scheduling.annotation.EnableScheduling;

@SpringBootApplication
@EnableScheduling
public class CampsApplication {
    public static void main(String[] args) {
        SpringApplication.run(CampsApplication.class, args);
    }
}
```

---

### `src/main/java/com/yourorg/camps/config/WebConfig.java`
```java
package com.yourorg.camps.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {
  @Override
  public void addCorsMappings(CorsRegistry registry) {
    registry.addMapping("/**")
            .allowedOrigins("*")
            .allowedMethods("GET","POST","PUT","DELETE","OPTIONS")
            .allowedHeaders("*");
  }
}
```

---

### `src/main/java/com/yourorg/camps/exception/GlobalExceptionHandler.java`
```java
package com.yourorg.camps.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.util.HashMap;
import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<?> handleNotFound(ResourceNotFoundException ex) {
        Map<String, String> err = new HashMap<>();
        err.put("error", ex.getMessage());
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(err);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<?> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(fe -> errors.put(fe.getField(), fe.getDefaultMessage()));
        return ResponseEntity.badRequest().body(errors);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<?> handleGeneric(Exception ex) {
        Map<String, String> err = new HashMap<>();
        err.put("error", ex.getMessage());
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(err);
    }
}
```

---

### `src/main/java/com/yourorg/camps/exception/ResourceNotFoundException.java`
```java
package com.yourorg.camps.exception;

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

---

### `src/main/java/com/yourorg/camps/domain/FixedAsset.java`
```java
package com.yourorg.camps.domain;

import jakarta.persistence.*;
import java.time.LocalDate;

@Entity
@Table(name = "fixed_assets")
public class FixedAsset {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "asset_tag", nullable = false, unique = true)
    private String assetTag;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false)
    private String category; // IT or NON-IT

    @Column(name = "purchase_value")
    private Double purchaseValue;

    @Column(name = "purchase_date")
    private LocalDate purchaseDate;

    @Column(name = "depreciation_rate")
    private Double depreciationRate; // percent per year

    @Column(name = "accumulated_depreciation")
    private Double accumulatedDepreciation = 0.0;

    @Column(name = "net_book_value")
    private Double netBookValue;

    public FixedAsset() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getAssetTag() { return assetTag; }
    public void setAssetTag(String assetTag) { this.assetTag = assetTag; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getCategory() { return category; }
    public void setCategory(String category) { this.category = category; }

    public Double getPurchaseValue() { return purchaseValue; }
    public void setPurchaseValue(Double purchaseValue) { this.purchaseValue = purchaseValue; }

    public LocalDate getPurchaseDate() { return purchaseDate; }
    public void setPurchaseDate(LocalDate purchaseDate) { this.purchaseDate = purchaseDate; }

    public Double getDepreciationRate() { return depreciationRate; }
    public void setDepreciationRate(Double depreciationRate) { this.depreciationRate = depreciationRate; }

    public Double getAccumulatedDepreciation() { return accumulatedDepreciation; }
    public void setAccumulatedDepreciation(Double accumulatedDepreciation) { this.accumulatedDepreciation = accumulatedDepreciation; }

    public Double getNetBookValue() { return netBookValue; }
    public void setNetBookValue(Double netBookValue) { this.netBookValue = netBookValue; }
}
```

---

### `src/main/java/com/yourorg/camps/dto/FixedAssetDto.java`
```java
package com.yourorg.camps.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import java.time.LocalDate;

public class FixedAssetDto {

    private Long id;

    @NotBlank(message = "assetTag is required")
    private String assetTag;

    @NotBlank(message = "name is required")
    private String name;

    @NotBlank(message = "category is required")
    private String category;

    @NotNull(message = "purchaseValue is required")
    private Double purchaseValue;

    @NotNull(message = "purchaseDate is required")
    private LocalDate purchaseDate;

    @NotNull(message = "depreciationRate is required")
    private Double depreciationRate;

    public FixedAssetDto() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getAssetTag() { return assetTag; }
    public void setAssetTag(String assetTag) { this.assetTag = assetTag; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getCategory() { return category; }
    public void setCategory(String category) { this.category = category; }

    public Double getPurchaseValue() { return purchaseValue; }
    public void setPurchaseValue(Double purchaseValue) { this.purchaseValue = purchaseValue; }

    public LocalDate getPurchaseDate() { return purchaseDate; }
    public void setPurchaseDate(LocalDate purchaseDate) { this.purchaseDate = purchaseDate; }

    public Double getDepreciationRate() { return depreciationRate; }
    public void setDepreciationRate(Double depreciationRate) { this.depreciationRate = depreciationRate; }
}
```

---

### `src/main/java/com/yourorg/camps/repository/FixedAssetRepository.java`
```java
package com.yourorg.camps.repository;

import com.yourorg.camps.domain.FixedAsset;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface FixedAssetRepository extends JpaRepository<FixedAsset, Long> {
    Optional<FixedAsset> findByAssetTag(String assetTag);
}
```

---

### `src/main/java/com/yourorg/camps/service/FixedAssetService.java`
```java
package com.yourorg.camps.service;

import com.yourorg.camps.domain.FixedAsset;
import com.yourorg.camps.dto.FixedAssetDto;
import com.yourorg.camps.exception.ResourceNotFoundException;
import com.yourorg.camps.repository.FixedAssetRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Optional;

@Service
public class FixedAssetService {

    private final FixedAssetRepository repository;
    private final FinacleClientStub finacleClient;

    public FixedAssetService(FixedAssetRepository repository, FinacleClientStub finacleClient) {
        this.repository = repository;
        this.finacleClient = finacleClient;
    }

    public FixedAsset create(FixedAssetDto dto) {
        FixedAsset asset = toEntity(dto);
        asset.setAccumulatedDepreciation(0.0);
        asset.setNetBookValue(asset.getPurchaseValue());
        FixedAsset saved = repository.save(asset);
        // Optionally post to Finacle (stub)
        finacleClient.postAssetCreation(saved);
        return saved;
    }

    public FixedAsset update(Long id, FixedAssetDto dto) {
        FixedAsset existing = repository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("FixedAsset not found: " + id));
        existing.setAssetTag(dto.getAssetTag());
        existing.setName(dto.getName());
        existing.setCategory(dto.getCategory());
        existing.setPurchaseValue(dto.getPurchaseValue());
        existing.setPurchaseDate(dto.getPurchaseDate());
        existing.setDepreciationRate(dto.getDepreciationRate());
        existing.setNetBookValue(existing.getPurchaseValue() - existing.getAccumulatedDepreciation());
        return repository.save(existing);
    }

    public FixedAsset findById(Long id) {
        return repository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("FixedAsset not found: " + id));
    }

    public List<FixedAsset> findAll() {
        return repository.findAll();
    }

    public void delete(Long id) {
        FixedAsset existing = repository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("FixedAsset not found: " + id));
        repository.delete(existing);
        finacleClient.postAssetDisposal(existing);
    }

    @Transactional
    public void applyDepreciationForQuarter() {
        List<FixedAsset> assets = repository.findAll();
        for (FixedAsset a : assets) {
            double annualRate = a.getDepreciationRate() != null ? a.getDepreciationRate() : 0.0;
            double quarterlyRate = annualRate / 4.0 / 100.0; // convert percent to fraction
            double depreciation = (a.getPurchaseValue() != null ? a.getPurchaseValue() : 0.0) * quarterlyRate;
            double newAccum = (a.getAccumulatedDepreciation() != null ? a.getAccumulatedDepreciation() : 0.0) + depreciation;
            a.setAccumulatedDepreciation(newAccum);
            double nbv = (a.getPurchaseValue() != null ? a.getPurchaseValue() : 0.0) - newAccum;
            a.setNetBookValue(Math.max(nbv, 0.0));
            repository.save(a);
            // Post depreciation to Finacle (stub)
            finacleClient.postDepreciation(a, depreciation);
        }
    }

    private FixedAsset toEntity(FixedAssetDto dto) {
        FixedAsset a = new FixedAsset();
        a.setAssetTag(dto.getAssetTag());
        a.setName(dto.getName());
        a.setCategory(dto.getCategory());
        a.setPurchaseValue(dto.getPurchaseValue());
        a.setPurchaseDate(dto.getPurchaseDate());
        a.setDepreciationRate(dto.getDepreciationRate());
        return a;
    }
}
```

---

### `src/main/java/com/yourorg/camps/service/DepreciationScheduler.java`
```java
package com.yourorg.camps.service;

import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Component
public class DepreciationScheduler {

    private final FixedAssetService fixedAssetService;

    public DepreciationScheduler(FixedAssetService fixedAssetService) {
        this.fixedAssetService = fixedAssetService;
    }

    /**
     * Run quarterly depreciation job.
     * Cron here runs at 01:00 on the first day of Jan, Apr, Jul, Oct (quarterly).
     */
    @Scheduled(cron = "0 0 1 1 1/3 ?")
    public void runQuarterlyDepreciation() {
        fixedAssetService.applyDepreciationForQuarter();
    }
}
```

---

### `src/main/java/com/yourorg/camps/service/FinacleClientStub.java`
```java
package com.yourorg.camps.service;

import com.yourorg.camps.domain.FixedAsset;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

/**
 * A simple stub that simulates posting values to the core banking system (Finacle).
 * Replace with real HTTP client integration when available.
 */
@Component
public class FinacleClientStub {

    private static final Logger log = LoggerFactory.getLogger(FinacleClientStub.class);

    public void postAssetCreation(FixedAsset asset) {
        log.info("Finacle stub: posting asset creation for assetTag={} name={}", asset.getAssetTag(), asset.getName());
        // Simulate HTTP call or message queue
    }

    public void postDepreciation(FixedAsset asset, double depreciationAmount) {
        log.info("Finacle stub: posting depreciation for assetTag={} amount={}", asset.getAssetTag(), depreciationAmount);
    }

    public void postAssetDisposal(FixedAsset asset) {
        log.info("Finacle stub: posting disposal for assetTag={} name={}", asset.getAssetTag(), asset.getName());
    }
}
```

---

### `src/main/java/com/yourorg/camps/controller/FixedAssetController.java`
```java
package com.yourorg.camps.controller;

import com.yourorg.camps.domain.FixedAsset;
import com.yourorg.camps.dto.FixedAssetDto;
import com.yourorg.camps.service.FixedAssetService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/fixed-assets")
public class FixedAssetController {

    private final FixedAssetService service;

    public FixedAssetController(FixedAssetService service) {
        this.service = service;
    }

    @PostMapping
    public ResponseEntity<FixedAsset> create(@Valid @RequestBody FixedAssetDto dto) {
        FixedAsset created = service.create(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }

    @GetMapping("/{id}")
    public ResponseEntity<FixedAsset> getById(@PathVariable Long id) {
        return ResponseEntity.ok(service.findById(id));
    }

    @GetMapping
    public ResponseEntity<List<FixedAsset>> getAll() {
        return ResponseEntity.ok(service.findAll());
    }

    @PutMapping("/{id}")
    public ResponseEntity<FixedAsset> update(@PathVariable Long id, @Valid @RequestBody FixedAssetDto dto) {
        return ResponseEntity.ok(service.update(id, dto));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }

    @PostMapping("/depreciation/run")
    public ResponseEntity<String> runDepreciationNow() {
        service.applyDepreciationForQuarter();
        return ResponseEntity.ok("Depreciation applied");
    }
}
```

---

### `src/test/java/com/yourorg/camps/FixedAssetServiceTest.java`
```java
package com.yourorg.camps;

import com.yourorg.camps.domain.FixedAsset;
import com.yourorg.camps.dto.FixedAssetDto;
import com.yourorg.camps.repository.FixedAssetRepository;
import com.yourorg.camps.service.FinacleClientStub;
import com.yourorg.camps.service.FixedAssetService;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.ArgumentCaptor;

import java.time.LocalDate;
import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.*;

public class FixedAssetServiceTest {

    private FixedAssetRepository repository;
    private FinacleClientStub finacle;
    private FixedAssetService service;

    @BeforeEach
    public void setup() {
        repository = mock(FixedAssetRepository.class);
        finacle = mock(FinacleClientStub.class);
        service = new FixedAssetService(repository, finacle);
    }

    @Test
    public void create_shouldSaveAssetAndCallFinacle() {
        FixedAssetDto dto = new FixedAssetDto();
        dto.setAssetTag("FA-TEST-1");
        dto.setName("Test Asset");
        dto.setCategory("IT");
        dto.setPurchaseValue(1000.0);
        dto.setPurchaseDate(LocalDate.now());
        dto.setDepreciationRate(10.0);

        when(repository.save(any(FixedAsset.class))).thenAnswer(invocation -> {
            FixedAsset a = invocation.getArgument(0);
            a.setId(1L);
            return a;
        });

        FixedAsset saved = service.create(dto);

        assertThat(saved.getId()).isEqualTo(1L);
        verify(finacle, times(1)).postAssetCreation(any(FixedAsset.class));
        verify(repository, times(1)).save(any(FixedAsset.class));
    }

    @Test
    public void update_shouldThrowWhenNotFound() {
        when(repository.findById(99L)).thenReturn(Optional.empty());
        try {
            service.update(99L, new FixedAssetDto());
        } catch (RuntimeException ex) {
            assertThat(ex.getMessage()).contains("FixedAsset not found");
        }
    }
}
```

---

### `src/test/java/com/yourorg/camps/FixedAssetControllerIT.java`
```java
package com.yourorg.camps;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.yourorg.camps.dto.FixedAssetDto;
import org.junit.jupiter.api.AfterAll;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.server.LocalServerPort;
import org.springframework.http.*;
import org.springframework.web.client.RestTemplate;
import org.testcontainers.containers.MySQLContainer;
import org.testcontainers.junit.jupiter.Testcontainers;

import java.time.LocalDate;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
public class FixedAssetControllerIT {

    private static final MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
            .withDatabaseName("camps_db")
            .withUsername("camps")
            .withPassword("camps_pass");

    @LocalServerPort
    private int port;

    private final RestTemplate rest = new RestTemplate();
    private final ObjectMapper mapper = new ObjectMapper();

    @BeforeAll
    public static void startContainer() {
        mysql.start();
        System.setProperty("spring.datasource.url", mysql.getJdbcUrl());
        System.setProperty("spring.datasource.username", mysql.getUsername());
        System.setProperty("spring.datasource.password", mysql.getPassword());
    }

    @AfterAll
    public static void stopContainer() {
        mysql.stop();
    }

    @Test
    public void createAndGetFixedAsset() throws Exception {
        String base = "http://localhost:" + port + "/api/fixed-assets";

        FixedAssetDto dto = new FixedAssetDto();
        dto.setAssetTag("IT-INT-001");
        dto.setName("Integration Laptop");
        dto.setCategory("IT");
        dto.setPurchaseValue(90000.0);
        dto.setPurchaseDate(LocalDate.now());
        dto.setDepreciationRate(20.0);

        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        HttpEntity<String> req = new HttpEntity<>(mapper.writeValueAsString(dto), headers);

        ResponseEntity<Map> resp = rest.postForEntity(base, req, Map.class);
        assertThat(resp.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        Map body = resp.getBody();
        assertThat(body).containsKey("id");

        Integer id = (Integer) body.get("id");
        ResponseEntity<Map> getResp = rest.getForEntity(base + "/" + id, Map.class);
        assertThat(getResp.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(getResp.getBody()).containsEntry("assetTag", "IT-INT-001");
    }
}
```

---

<div style="page-break-after: always;"></div>

# Batch 2 — Printing & Stationery Module

> **Files and code blocks**: paste each file into the corresponding path in your project.

---

### `src/main/java/com/yourorg/camps/domain/StationeryItem.java`
```java
package com.yourorg.camps.domain;

import jakarta.persistence.*;
import java.time.LocalDate;

@Entity
@Table(name = "stationery_items")
public class StationeryItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "sku", nullable = false, unique = true)
    private String sku;

    @Column(nullable = false)
    private String name;

    @Column(name = "description", length = 1000)
    private String description;

    @Column(name = "branch_code", nullable = false)
    private String branchCode;

    @Column(name = "quantity_on_hand")
    private Integer quantityOnHand = 0;

    @Column(name = "reorder_level")
    private Integer reorderLevel = 0;

    @Column(name = "reorder_quantity")
    private Integer reorderQuantity = 0;

    @Column(name = "unit_price")
    private Double unitPrice;

    @Column(name = "last_received_date")
    private LocalDate lastReceivedDate;

    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "artwork_id")
    private Artwork artwork;

    public StationeryItem() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getSku() { return sku; }
    public void setSku(String sku) { this.sku = sku; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }

    public String getBranchCode() { return branchCode; }
    public void setBranchCode(String branchCode) { this.branchCode = branchCode; }

    public Integer getQuantityOnHand() { return quantityOnHand; }
    public void setQuantityOnHand(Integer quantityOnHand) { this.quantityOnHand = quantityOnHand; }

    public Integer getReorderLevel() { return reorderLevel; }
    public void setReorderLevel(Integer reorderLevel) { this.reorderLevel = reorderLevel; }

    public Integer getReorderQuantity() { return reorderQuantity; }
    public void setReorderQuantity(Integer reorderQuantity) { this.reorderQuantity = reorderQuantity; }

    public Double getUnitPrice() { return unitPrice; }
    public void setUnitPrice(Double unitPrice) { this.unitPrice = unitPrice; }

    public LocalDate getLastReceivedDate() { return lastReceivedDate; }
    public void setLastReceivedDate(LocalDate lastReceivedDate) { this.lastReceivedDate = lastReceivedDate; }

    public Artwork getArtwork() { return artwork; }
    public void setArtwork(Artwork artwork) { this.artwork = artwork; }
}
```

---

### `src/main/java/com/yourorg/camps/domain/Artwork.java`
```java
package com.yourorg.camps.domain;

import jakarta.persistence.*;

@Entity
@Table(name = "artworks")
public class Artwork {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name="file_name")
    private String fileName;

    @Column(name="file_type")
    private String fileType;

    @Lob
    @Column(name="file_data")
    private byte[] fileData;

    public Artwork() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getFileName() { return fileName; }
    public void setFileName(String fileName) { this.fileName = fileName; }

    public String getFileType() { return fileType; }
    public void setFileType(String fileType) { this.fileType = fileType; }

    public byte[] getFileData() { return fileData; }
    public void setFileData(byte[] fileData) { this.fileData = fileData; }
}
```

---

### `src/main/java/com/yourorg/camps/domain/StationeryOrder.java`
```java
package com.yourorg.camps.domain;

import jakarta.persistence.*;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "stationery_orders")
public class StationeryOrder {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "order_number", nullable = false, unique = true)
    private String orderNumber;

    @Column(name = "branch_code", nullable = false)
    private String branchCode;

    @Column(name = "vendor_code")
    private String vendorCode;

    @Column(name = "order_date")
    private LocalDate orderDate;

    @Column(name = "status")
    private String status; // CREATED, APPROVED, ORDERED, RECEIVED, INVOICED, PAID

    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "order_id")
    private List<StationeryOrderLine> lines = new ArrayList<>();

    public StationeryOrder() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getOrderNumber() { return orderNumber; }
    public void setOrderNumber(String orderNumber) { this.orderNumber = orderNumber; }

    public String getBranchCode() { return branchCode; }
    public void setBranchCode(String branchCode) { this.branchCode = branchCode; }

    public String getVendorCode() { return vendorCode; }
    public void setVendorCode(String vendorCode) { this.vendorCode = vendorCode; }

    public LocalDate getOrderDate() { return orderDate; }
    public void setOrderDate(LocalDate orderDate) { this.orderDate = orderDate; }

    public String getStatus() { return status; }
    public void setStatus(String status) { this.status = status; }

    public List<StationeryOrderLine> getLines() { return lines; }
    public void setLines(List<StationeryOrderLine> lines) { this.lines = lines; }
}
```

---

### `src/main/java/com/yourorg/camps/domain/StationeryOrderLine.java`
```java
package com.yourorg.camps.domain;

import jakarta.persistence.*;

@Entity
@Table(name = "stationery_order_lines")
public class StationeryOrderLine {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "sku", nullable = false)
    private String sku;

    @Column(name = "description")
    private String description;

    @Column(name = "quantity")
    private Integer quantity;

    @Column(name = "unit_price")
    private Double unitPrice;

    public StationeryOrderLine() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getSku() { return sku; }
    public void setSku(String sku) { this.sku = sku; }

    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }

    public Integer getQuantity() { return quantity; }
    public void setQuantity(Integer quantity) { this.quantity = quantity; }

    public Double getUnitPrice() { return unitPrice; }
    public void setUnitPrice(Double unitPrice) { this.unitPrice = unitPrice; }
}
```

---

### `src/main/java/com/yourorg/camps/dto/StationeryItemDto.java`
```java
package com.yourorg.camps.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

public class StationeryItemDto {

    private Long id;

    @NotBlank
    private String sku;

    @NotBlank
    private String name;

    private String description;

    @NotBlank
    private String branchCode;

    @NotNull
    private Integer quantityOnHand;

    private Integer reorderLevel;
    private Integer reorderQuantity;
    private Double unitPrice;

    public StationeryItemDto() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getSku() { return sku; }
    public void setSku(String sku) { this.sku = sku; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }

    public String getBranchCode() { return branchCode; }
    public void setBranchCode(String branchCode) { this.branchCode = branchCode; }

    public Integer getQuantityOnHand() { return quantityOnHand; }
    public void setQuantityOnHand(Integer quantityOnHand) { this.quantityOnHand = quantityOnHand; }

    public Integer getReorderLevel() { return reorderLevel; }
    public void setReorderLevel(Integer reorderLevel) { this.reorderLevel = reorderLevel; }

    public Integer getReorderQuantity() { return reorderQuantity; }
    public void setReorderQuantity(Integer reorderQuantity) { this.reorderQuantity = reorderQuantity; }

    public Double getUnitPrice() { return unitPrice; }
    public void setUnitPrice(Double unitPrice) { this.unitPrice = unitPrice; }
}
```

---

### `src/main/java/com/yourorg/camps/dto/StationeryOrderLineDto.java`
```java
package com.yourorg.camps.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

public class StationeryOrderLineDto {

    @NotBlank
    private String sku;

    private String description;

    @NotNull
    private Integer quantity;

    private Double unitPrice;

    public StationeryOrderLineDto() {}

    // Getters and setters

    public String getSku() { return sku; }
    public void setSku(String sku) { this.sku = sku; }

    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }

    public Integer getQuantity() { return quantity; }
    public void setQuantity(Integer quantity) { this.quantity = quantity; }

    public Double getUnitPrice() { return unitPrice; }
    public void setUnitPrice(Double unitPrice) { this.unitPrice = unitPrice; }
}
```

---

### `src/main/java/com/yourorg/camps/dto/StationeryOrderDto.java`
```java
package com.yourorg.camps.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import java.time.LocalDate;
import java.util.List;

public class StationeryOrderDto {

    private Long id;

    @NotBlank
    private String orderNumber;

    @NotBlank
    private String branchCode;

    private String vendorCode;

    private LocalDate orderDate;

    @NotEmpty
    private List<StationeryOrderLineDto> lines;

    public StationeryOrderDto() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getOrderNumber() { return orderNumber; }
    public void setOrderNumber(String orderNumber) { this.orderNumber = orderNumber; }

    public String getBranchCode() { return branchCode; }
    public void setBranchCode(String branchCode) { this.branchCode = branchCode; }

    public String getVendorCode() { return vendorCode; }
    public void setVendorCode(String vendorCode) { this.vendorCode = vendorCode; }

    public LocalDate getOrderDate() { return orderDate; }
    public void setOrderDate(LocalDate orderDate) { this.orderDate = orderDate; }

    public List<StationeryOrderLineDto> getLines() { return lines; }
    public void setLines(List<StationeryOrderLineDto> lines) { this.lines = lines; }
}
```

---

### `src/main/java/com/yourorg/camps/repository/StationeryItemRepository.java`
```java
package com.yourorg.camps.repository;

import com.yourorg.camps.domain.StationeryItem;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;
import java.util.Optional;

public interface StationeryItemRepository extends JpaRepository<StationeryItem, Long> {
    Optional<StationeryItem> findBySkuAndBranchCode(String sku, String branchCode);
    List<StationeryItem> findByBranchCode(String branchCode);
    List<StationeryItem> findByQuantityOnHandLessThanEqual(Integer threshold);
}
```

---

### `src/main/java/com/yourorg/camps/repository/StationeryOrderRepository.java`
```java
package com.yourorg.camps.repository;

import com.yourorg.camps.domain.StationeryOrder;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface StationeryOrderRepository extends JpaRepository<StationeryOrder, Long> {
    Optional<StationeryOrder> findByOrderNumber(String orderNumber);
}
```

---

### `src/main/java/com/yourorg/camps/service/StationeryService.java`
```java
package com.yourorg.camps.service;

import com.yourorg.camps.domain.*;
import com.yourorg.camps.dto.*;
import com.yourorg.camps.exception.ResourceNotFoundException;
import com.yourorg.camps.repository.*;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDate;
import java.util.*;
import java.util.stream.Collectors;

@Service
public class StationeryService {

    private final StationeryItemRepository itemRepo;
    private final StationeryOrderRepository orderRepo;
    private final FinacleClientStub finacleClient;

    public StationeryService(StationeryItemRepository itemRepo,
                             StationeryOrderRepository orderRepo,
                             FinacleClientStub finacleClient) {
        this.itemRepo = itemRepo;
        this.orderRepo = orderRepo;
        this.finacleClient = finacleClient;
    }

    // Item CRUD

    public StationeryItem createOrUpdateItem(StationeryItemDto dto) {
        Optional<StationeryItem> existing = itemRepo.findBySkuAndBranchCode(dto.getSku(), dto.getBranchCode());
        StationeryItem item = existing.orElseGet(StationeryItem::new);
        item.setSku(dto.getSku());
        item.setName(dto.getName());
        item.setDescription(dto.getDescription());
        item.setBranchCode(dto.getBranchCode());
        item.setQuantityOnHand(dto.getQuantityOnHand());
        item.setReorderLevel(dto.getReorderLevel() != null ? dto.getReorderLevel() : 0);
        item.setReorderQuantity(dto.getReorderQuantity() != null ? dto.getReorderQuantity() : 0);
        item.setUnitPrice(dto.getUnitPrice());
        return itemRepo.save(item);
    }

    public StationeryItem getItem(Long id) {
        return itemRepo.findById(id).orElseThrow(() -> new ResourceNotFoundException("StationeryItem not found: " + id));
    }

    public List<StationeryItem> listItemsByBranch(String branchCode) {
        return itemRepo.findByBranchCode(branchCode);
    }

    // Orders

    @Transactional
    public StationeryOrder createOrder(StationeryOrderDto dto) {
        StationeryOrder order = new StationeryOrder();
        order.setOrderNumber(dto.getOrderNumber());
        order.setBranchCode(dto.getBranchCode());
        order.setVendorCode(dto.getVendorCode());
        order.setOrderDate(dto.getOrderDate() != null ? dto.getOrderDate() : LocalDate.now());
        order.setStatus("CREATED");

        List<StationeryOrderLine> lines = dto.getLines().stream().map(l -> {
            StationeryOrderLine line = new StationeryOrderLine();
            line.setSku(l.getSku());
            line.setDescription(l.getDescription());
            line.setQuantity(l.getQuantity());
            line.setUnitPrice(l.getUnitPrice());
            return line;
        }).collect(Collectors.toList());

        order.setLines(lines);
        StationeryOrder saved = orderRepo.save(order);

        // Optionally: auto-generate sequences for continuous items (simple example)
        // For items like Demand Draft forms, you might set a sequence in a separate table.
        return saved;
    }

    public StationeryOrder getOrder(Long id) {
        return orderRepo.findById(id).orElseThrow(() -> new ResourceNotFoundException("StationeryOrder not found: " + id));
    }

    @Transactional
    public StationeryOrder receiveGoods(String orderNumber, Map<String, Integer> receivedQuantities) {
        StationeryOrder order = orderRepo.findByOrderNumber(orderNumber)
                .orElseThrow(() -> new ResourceNotFoundException("Order not found: " + orderNumber));

        // Update inventory for each line
        for (StationeryOrderLine line : order.getLines()) {
            Integer received = receivedQuantities.getOrDefault(line.getSku(), 0);
            if (received <= 0) continue;
            // find or create item for branch
            StationeryItem item = itemRepo.findBySkuAndBranchCode(line.getSku(), order.getBranchCode())
                    .orElseGet(() -> {
                        StationeryItem newItem = new StationeryItem();
                        newItem.setSku(line.getSku());
                        newItem.setName(line.getDescription());
                        newItem.setBranchCode(order.getBranchCode());
                        newItem.setQuantityOnHand(0);
                        return newItem;
                    });
            int newQty = (item.getQuantityOnHand() != null ? item.getQuantityOnHand() : 0) + received;
            item.setQuantityOnHand(newQty);
            item.setLastReceivedDate(LocalDate.now());
            itemRepo.save(item);
        }

        order.setStatus("RECEIVED");
        StationeryOrder saved = orderRepo.save(order);

        // Create invoice/payment flow stub: post to Finacle or payment system
        finacleClient.postStationeryReceipt(order);

        return saved;
    }

    // Reorder check: find items at or below reorder level and create suggested orders
    public List<StationeryItem> findItemsToReorder() {
        List<StationeryItem> low = itemRepo.findByQuantityOnHandLessThanEqual(0); // fallback
        // Better: query by reorderLevel
        List<StationeryItem> all = itemRepo.findAll();
        List<StationeryItem> toReorder = new ArrayList<>();
        for (StationeryItem it : all) {
            Integer q = it.getQuantityOnHand() != null ? it.getQuantityOnHand() : 0;
            Integer rl = it.getReorderLevel() != null ? it.getReorderLevel() : 0;
            if (q <= rl) {
                toReorder.add(it);
            }
        }
        return toReorder;
    }

    // Create automatic reorder orders (simple implementation)
    @Transactional
    public StationeryOrder createReorderForItem(StationeryItem item, String vendorCode) {
        StationeryOrder order = new StationeryOrder();
        order.setOrderNumber("ORD-" + UUID.randomUUID().toString().substring(0,8).toUpperCase());
        order.setBranchCode(item.getBranchCode());
        order.setVendorCode(vendorCode);
        order.setOrderDate(LocalDate.now());
        order.setStatus("ORDERED");

        StationeryOrderLine line = new StationeryOrderLine();
        line.setSku(item.getSku());
        line.setDescription(item.getName());
        int qty = item.getReorderQuantity() != null && item.getReorderQuantity() > 0 ? item.getReorderQuantity() : Math.max(10, (item.getReorderLevel() != null ? item.getReorderLevel() : 10));
        line.setQuantity(qty);
        line.setUnitPrice(item.getUnitPrice());

        order.setLines(Collections.singletonList(line));
        StationeryOrder saved = orderRepo.save(order);

        // Optionally notify vendor or post to Finacle
        finacleClient.postStationeryOrder(saved);

        return saved;
    }
}
```

---

### `src/main/java/com/yourorg/camps/service/StationeryReorderScheduler.java`
```java
package com.yourorg.camps.service;

import com.yourorg.camps.domain.StationeryItem;
import com.yourorg.camps.service.StationeryService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.util.List;

/**
 * Scheduler that checks inventory daily and creates reorder orders for low stock items.
 */
@Component
public class StationeryReorderScheduler {

    private static final Logger log = LoggerFactory.getLogger(StationeryReorderScheduler.class);

    private final StationeryService stationeryService;

    public StationeryReorderScheduler(StationeryService stationeryService) {
        this.stationeryService = stationeryService;
    }

    // Run daily at 02:00
    @Scheduled(cron = "0 0 2 * * ?")
    public void checkAndReorder() {
        List<StationeryItem> toReorder = stationeryService.findItemsToReorder();
        for (StationeryItem item : toReorder) {
            log.info("Reorder needed for SKU={} branch={} qtyOnHand={} reorderLevel={}", item.getSku(), item.getBranchCode(), item.getQuantityOnHand(), item.getReorderLevel());
            // Use a default vendor code for now
            stationeryService.createReorderForItem(item, "DEFAULT_VENDOR");
        }
    }
}
```

---

### `src/main/java/com/yourorg/camps/controller/StationeryController.java`
```java
package com.yourorg.camps.controller;

import com.yourorg.camps.domain.StationeryItem;
import com.yourorg.camps.domain.StationeryOrder;
import com.yourorg.camps.dto.*;
import com.yourorg.camps.service.StationeryService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.*;

@RestController
@RequestMapping("/api/stationery")
public class StationeryController {

    private final StationeryService service;

    public StationeryController(StationeryService service) {
        this.service = service;
    }

    // Item endpoints

    @PostMapping("/items")
    public ResponseEntity<StationeryItem> createOrUpdateItem(@Valid @RequestBody StationeryItemDto dto) {
        StationeryItem saved = service.createOrUpdateItem(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }

    @GetMapping("/items/{id}")
    public ResponseEntity<StationeryItem> getItem(@PathVariable Long id) {
        return ResponseEntity.ok(service.getItem(id));
    }

    @GetMapping("/items")
    public ResponseEntity<List<StationeryItem>> listItems(@RequestParam(required = false) String branch) {
        if (branch != null) {
            return ResponseEntity.ok(service.listItemsByBranch(branch));
        } else {
            return ResponseEntity.ok(service.listItemsByBranch("ALL")); // fallback: implement as needed
        }
    }

    // Orders

    @PostMapping("/orders")
    public ResponseEntity<StationeryOrder> createOrder(@Valid @RequestBody StationeryOrderDto dto) {
        StationeryOrder saved = service.createOrder(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }

    @GetMapping("/orders/{id}")
    public ResponseEntity<StationeryOrder> getOrder(@PathVariable Long id) {
        return ResponseEntity.ok(service.getOrder(id));
    }

    @PostMapping("/orders/{orderNumber}/receive")
    public ResponseEntity<StationeryOrder> receiveGoods(@PathVariable String orderNumber, @RequestBody Map<String, Integer> receivedQuantities) {
        StationeryOrder saved = service.receiveGoods(orderNumber, receivedQuantities);
        return ResponseEntity.ok(saved);
    }

    @GetMapping("/reorder/suggestions")
    public ResponseEntity<List<StationeryItem>> getReorderSuggestions() {
        return ResponseEntity.ok(service.findItemsToReorder());
    }

    @PostMapping("/reorder/{itemId}")
    public ResponseEntity<StationeryOrder> createReorder(@PathVariable Long itemId, @RequestParam(required = false) String vendor) {
        StationeryItem item = service.getItem(itemId);
        StationeryOrder order = service.createReorderForItem(item, vendor != null ? vendor : "DEFAULT_VENDOR");
        return ResponseEntity.status(HttpStatus.CREATED).body(order);
    }
}
```

---

### `src/test/java/com/yourorg/camps/StationeryServiceTest.java`
```java
package com.yourorg.camps;

import com.yourorg.camps.domain.StationeryItem;
import com.yourorg.camps.domain.StationeryOrder;
import com.yourorg.camps.dto.StationeryItemDto;
import com.yourorg.camps.repository.StationeryItemRepository;
import com.yourorg.camps.repository.StationeryOrderRepository;
import com.yourorg.camps.service.FinacleClientStub;
import com.yourorg.camps.service.StationeryService;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.*;

public class StationeryServiceTest {

    private StationeryItemRepository itemRepo;
    private StationeryOrderRepository orderRepo;
    private FinacleClientStub finacle;
    private StationeryService service;

    @BeforeEach
    public void setup() {
        itemRepo = mock(StationeryItemRepository.class);
        orderRepo = mock(StationeryOrderRepository.class);
        finacle = mock(FinacleClientStub.class);
        service = new StationeryService(itemRepo, orderRepo, finacle);
    }

    @Test
    public void createOrUpdateItem_shouldCreateNewWhenNotExists() {
        StationeryItemDto dto = new StationeryItemDto();
        dto.setSku("ST-001");
        dto.setName("A4 Paper");
        dto.setBranchCode("BR001");
        dto.setQuantityOnHand(100);
        dto.setReorderLevel(20);
        dto.setReorderQuantity(200);
        dto.setUnitPrice(50.0);

        when(itemRepo.findBySkuAndBranchCode("ST-001", "BR001")).thenReturn(Optional.empty());
        when(itemRepo.save(any(StationeryItem.class))).thenAnswer(invocation -> {
            StationeryItem i = invocation.getArgument(0);
            i.setId(1L);
            return i;
        });

        StationeryItem saved = service.createOrUpdateItem(dto);
        assertThat(saved.getId()).isEqualTo(1L);
        assertThat(saved.getSku()).isEqualTo("ST-001");
        verify(itemRepo, times(1)).save(any(StationeryItem.class));
    }
}
```

---

### `src/test/java/com/yourorg/camps/StationeryControllerIT.java`
```java
package com.yourorg.camps;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.yourorg.camps.dto.StationeryItemDto;
import org.junit.jupiter.api.AfterAll;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.server.LocalServerPort;
import org.springframework.http.*;
import org.springframework.web.client.RestTemplate;
import org.testcontainers.containers.MySQLContainer;
import org.testcontainers.junit.jupiter.Testcontainers;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
public class StationeryControllerIT {

    private static final MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
            .withDatabaseName("camps_db")
            .withUsername("camps")
            .withPassword("camps_pass");

    @LocalServerPort
    private int port;

    private final RestTemplate rest = new RestTemplate();
    private final ObjectMapper mapper = new ObjectMapper();

    @BeforeAll
    public static void startContainer() {
        mysql.start();
        System.setProperty("spring.datasource.url", mysql.getJdbcUrl());
        System.setProperty("spring.datasource.username", mysql.getUsername());
        System.setProperty("spring.datasource.password", mysql.getPassword());
    }

    @AfterAll
    public static void stopContainer() {
        mysql.stop();
    }

    @Test
    public void createItemAndListByBranch() throws Exception {
        String base = "http://localhost:" + port + "/api/stationery/items";

        StationeryItemDto dto = new StationeryItemDto();
        dto.setSku("ST-IT-100");
        dto.setName("Letterhead");
        dto.setBranchCode("BR001");
        dto.setQuantityOnHand(50);
        dto.setReorderLevel(10);
        dto.setReorderQuantity(100);
        dto.setUnitPrice(5.0);

        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        HttpEntity<String> req = new HttpEntity<>(mapper.writeValueAsString(dto), headers);

        ResponseEntity<String> resp = rest.postForEntity(base, req, String.class);
        assertThat(resp.getStatusCode()).isEqualTo(HttpStatus.CREATED);

        // List by branch (controller currently expects branch param; adjust as needed)
        ResponseEntity<String> listResp = rest.getForEntity("http://localhost:" + port + "/api/stationery/items?branch=BR001", String.class);
        assertThat(listResp.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(listResp.getBody()).contains("ST-IT-100");
    }
}
```

---

### `src/main/resources/data.sql` (append these sample rows)
```sql
-- Stationery items sample
INSERT INTO stationery_items (id, sku, name, description, branch_code, quantity_on_hand, reorder_level, reorder_quantity, unit_price)
VALUES (1, 'ST-A4-001', 'A4 Paper 80gsm', 'Ream of A4 paper', 'BR001', 200, 50, 200, 250.0);

INSERT INTO stationery_items (id, sku, name, description, branch_code, quantity_on_hand, reorder_level, reorder_quantity, unit_price)
VALUES (2, 'ST-DD-001', 'Demand Draft Form', 'Pre-printed DD forms', 'BR001', 100, 20, 200, 2.0);
```

---

<div style="page-break-after: always;"></div>

# Batch 3 — Expense Management Module

> **Files and code blocks**: paste each file into the corresponding path in your project.

---

### `src/main/java/com/yourorg/camps/domain/ExpenseRequest.java`
```java
package com.yourorg.camps.domain;

import jakarta.persistence.*;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "expense_requests")
public class ExpenseRequest {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "request_number", nullable = false, unique = true)
    private String requestNumber;

    @Column(name = "branch_code", nullable = false)
    private String branchCode;

    @Column(name = "requested_by")
    private String requestedBy;

    @Column(name = "event_date")
    private LocalDate eventDate;

    @Column(name = "total_amount")
    private Double totalAmount = 0.0;

    @Column(name = "status")
    private String status; // DRAFT, SUBMITTED, APPROVED, REJECTED, INVOICED, PAID

    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "expense_request_id")
    private List<ExpenseLine> lines = new ArrayList<>();

    @Column(name = "created_at")
    private LocalDate createdAt;

    public ExpenseRequest() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getRequestNumber() { return requestNumber; }
    public void setRequestNumber(String requestNumber) { this.requestNumber = requestNumber; }

    public String getBranchCode() { return branchCode; }
    public void setBranchCode(String branchCode) { this.branchCode = branchCode; }

    public String getRequestedBy() { return requestedBy; }
    public void setRequestedBy(String requestedBy) { this.requestedBy = requestedBy; }

    public LocalDate getEventDate() { return eventDate; }
    public void setEventDate(LocalDate eventDate) { this.eventDate = eventDate; }

    public Double getTotalAmount() { return totalAmount; }
    public void setTotalAmount(Double totalAmount) { this.totalAmount = totalAmount; }

    public String getStatus() { return status; }
    public void setStatus(String status) { this.status = status; }

    public List<ExpenseLine> getLines() { return lines; }
    public void setLines(List<ExpenseLine> lines) { this.lines = lines; }

    public LocalDate getCreatedAt() { return createdAt; }
    public void setCreatedAt(LocalDate createdAt) { this.createdAt = createdAt; }
}
```

---

### `src/main/java/com/yourorg/camps/domain/ExpenseLine.java`
```java
package com.yourorg.camps.domain;

import jakarta.persistence.*;

@Entity
@Table(name = "expense_lines")
public class ExpenseLine {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "expense_type")
    private String expenseType; // e.g., TRAVEL, FOOD, VENUE, PRINTING

    @Column(name = "description", length = 1000)
    private String description;

    @Column(name = "amount")
    private Double amount;

    @Column(name = "campaign_code")
    private String campaignCode;

    public ExpenseLine() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getExpenseType() { return expenseType; }
    public void setExpenseType(String expenseType) { this.expenseType = expenseType; }

    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }

    public Double getAmount() { return amount; }
    public void setAmount(Double amount) { this.amount = amount; }

    public String getCampaignCode() { return campaignCode; }
    public void setCampaignCode(String campaignCode) { this.campaignCode = campaignCode; }
}
```

---

### `src/main/java/com/yourorg/camps/domain/ExpenseMaster.java`
```java
package com.yourorg.camps.domain;

import jakarta.persistence.*;

@Entity
@Table(name = "expense_masters")
public class ExpenseMaster {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "branch_class")
    private String branchClass; // e.g., HEAD_OFFICE, REGIONAL, BRANCH

    @Column(name = "expense_type")
    private String expenseType;

    @Column(name = "per_instance_budget")
    private Double perInstanceBudget;

    @Column(name = "annual_budget")
    private Double annualBudget;

    public ExpenseMaster() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getBranchClass() { return branchClass; }
    public void setBranchClass(String branchClass) { this.branchClass = branchClass; }

    public String getExpenseType() { return expenseType; }
    public void setExpenseType(String expenseType) { this.expenseType = expenseType; }

    public Double getPerInstanceBudget() { return perInstanceBudget; }
    public void setPerInstanceBudget(Double perInstanceBudget) { this.perInstanceBudget = perInstanceBudget; }

    public Double getAnnualBudget() { return annualBudget; }
    public void setAnnualBudget(Double annualBudget) { this.annualBudget = annualBudget; }
}
```

---

### `src/main/java/com/yourorg/camps/domain/CampaignMaster.java`
```java
package com.yourorg.camps.domain;

import jakarta.persistence.*;

@Entity
@Table(name = "campaign_masters")
public class CampaignMaster {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "campaign_code", unique = true)
    private String campaignCode;

    @Column(name = "campaign_name")
    private String campaignName;

    @Column(name = "expense_type")
    private String expenseType;

    public CampaignMaster() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getCampaignCode() { return campaignCode; }
    public void setCampaignCode(String campaignCode) { this.campaignCode = campaignCode; }

    public String getCampaignName() { return campaignName; }
    public void setCampaignName(String campaignName) { this.campaignName = campaignName; }

    public String getExpenseType() { return expenseType; }
    public void setExpenseType(String expenseType) { this.expenseType = expenseType; }
}
```

---

### `src/main/java/com/yourorg/camps/domain/ExpensePayment.java`
```java
package com.yourorg.camps.domain;

import jakarta.persistence.*;
import java.time.LocalDate;

@Entity
@Table(name = "expense_payments")
public class ExpensePayment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "expense_request_id")
    private Long expenseRequestId;

    @Column(name = "payment_date")
    private LocalDate paymentDate;

    @Column(name = "amount")
    private Double amount;

    @Column(name = "payment_method")
    private String paymentMethod; // NEFT, CHEQUE, CASH

    @Column(name = "status")
    private String status; // INITIATED, SUCCESS, FAILED

    public ExpensePayment() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public Long getExpenseRequestId() { return expenseRequestId; }
    public void setExpenseRequestId(Long expenseRequestId) { this.expenseRequestId = expenseRequestId; }

    public LocalDate getPaymentDate() { return paymentDate; }
    public void setPaymentDate(LocalDate paymentDate) { this.paymentDate = paymentDate; }

    public Double getAmount() { return amount; }
    public void setAmount(Double amount) { this.amount = amount; }

    public String getPaymentMethod() { return paymentMethod; }
    public void setPaymentMethod(String paymentMethod) { this.paymentMethod = paymentMethod; }

    public String getStatus() { return status; }
    public void setStatus(String status) { this.status = status; }
}
```

---

### `src/main/java/com/yourorg/camps/dto/ExpenseLineDto.java`
```java
package com.yourorg.camps.dto;

import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.NotBlank;

public class ExpenseLineDto {

    private Long id;

    @NotBlank
    private String expenseType;

    private String description;

    @NotNull
    private Double amount;

    private String campaignCode;

    public ExpenseLineDto() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getExpenseType() { return expenseType; }
    public void setExpenseType(String expenseType) { this.expenseType = expenseType; }

    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }

    public Double getAmount() { return amount; }
    public void setAmount(Double amount) { this.amount = amount; }

    public String getCampaignCode() { return campaignCode; }
    public void setCampaignCode(String campaignCode) { this.campaignCode = campaignCode; }
}
```

---

### `src/main/java/com/yourorg/camps/dto/ExpenseRequestDto.java`
```java
package com.yourorg.camps.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import java.time.LocalDate;
import java.util.List;

public class ExpenseRequestDto {

    private Long id;

    @NotBlank
    private String requestNumber;

    @NotBlank
    private String branchCode;

    private String requestedBy;

    private LocalDate eventDate;

    @NotEmpty
    private List<ExpenseLineDto> lines;

    public ExpenseRequestDto() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getRequestNumber() { return requestNumber; }
    public void setRequestNumber(String requestNumber) { this.requestNumber = requestNumber; }

    public String getBranchCode() { return branchCode; }
    public void setBranchCode(String branchCode) { this.branchCode = branchCode; }

    public String getRequestedBy() { return requestedBy; }
    public void setRequestedBy(String requestedBy) { this.requestedBy = requestedBy; }

    public LocalDate getEventDate() { return eventDate; }
    public void setEventDate(LocalDate eventDate) { this.eventDate = eventDate; }

    public List<ExpenseLineDto> getLines() { return lines; }
    public void setLines(List<ExpenseLineDto> lines) { this.lines = lines; }
}
```

---

### `src/main/java/com/yourorg/camps/repository/ExpenseRequestRepository.java`
```java
package com.yourorg.camps.repository;

import com.yourorg.camps.domain.ExpenseRequest;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface ExpenseRequestRepository extends JpaRepository<ExpenseRequest, Long> {
    Optional<ExpenseRequest> findByRequestNumber(String requestNumber);
}
```

---

### `src/main/java/com/yourorg/camps/repository/ExpenseMasterRepository.java`
```java
package com.yourorg.camps.repository;

import com.yourorg.camps.domain.ExpenseMaster;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface ExpenseMasterRepository extends JpaRepository<ExpenseMaster, Long> {
    Optional<ExpenseMaster> findByBranchClassAndExpenseType(String branchClass, String expenseType);
}
```

---

### `src/main/java/com/yourorg/camps/repository/CampaignMasterRepository.java`
```java
package com.yourorg.camps.repository;

import com.yourorg.camps.domain.CampaignMaster;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface CampaignMasterRepository extends JpaRepository<CampaignMaster, Long> {
    Optional<CampaignMaster> findByCampaignCode(String campaignCode);
}
```

---

### `src/main/java/com/yourorg/camps/repository/ExpensePaymentRepository.java`
```java
package com.yourorg.camps.repository;

import com.yourorg.camps.domain.ExpensePayment;
import org.springframework.data.jpa.repository.JpaRepository;

public interface ExpensePaymentRepository extends JpaRepository<ExpensePayment, Long> {
}
```

---

### `src/main/java/com/yourorg/camps/service/PaymentServiceStub.java`
```java
package com.yourorg.camps.service;

import com.yourorg.camps.domain.ExpensePayment;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

/**
 * Simulates NEFT payment posting. Replace with real bank integration later.
 */
@Component
public class PaymentServiceStub {

    private static final Logger log = LoggerFactory.getLogger(PaymentServiceStub.class);

    public boolean postNeftPayment(ExpensePayment payment) {
        log.info("Payment stub: initiating NEFT for expenseRequestId={} amount={}", payment.getExpenseRequestId(), payment.getAmount());
        // Simulate success
        return true;
    }
}
```

---

### `src/main/java/com/yourorg/camps/service/ExpenseService.java`
```java
package com.yourorg.camps.service;

import com.yourorg.camps.domain.*;
import com.yourorg.camps.dto.*;
import com.yourorg.camps.exception.ResourceNotFoundException;
import com.yourorg.camps.repository.*;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDate;
import java.util.*;
import java.util.stream.Collectors;

@Service
public class ExpenseService {

    private final ExpenseRequestRepository requestRepo;
    private final ExpenseMasterRepository masterRepo;
    private final CampaignMasterRepository campaignRepo;
    private final ExpensePaymentRepository paymentRepo;
    private final PaymentServiceStub paymentStub;

    public ExpenseService(ExpenseRequestRepository requestRepo,
                          ExpenseMasterRepository masterRepo,
                          CampaignMasterRepository campaignRepo,
                          ExpensePaymentRepository paymentRepo,
                          PaymentServiceStub paymentStub) {
        this.requestRepo = requestRepo;
        this.masterRepo = masterRepo;
        this.campaignRepo = campaignRepo;
        this.paymentRepo = paymentRepo;
        this.paymentStub = paymentStub;
    }

    @Transactional
    public ExpenseRequest createExpenseRequest(ExpenseRequestDto dto) {
        ExpenseRequest req = new ExpenseRequest();
        req.setRequestNumber(dto.getRequestNumber());
        req.setBranchCode(dto.getBranchCode());
        req.setRequestedBy(dto.getRequestedBy());
        req.setEventDate(dto.getEventDate());
        req.setStatus("SUBMITTED");
        req.setCreatedAt(LocalDate.now());

        List<ExpenseLine> lines = dto.getLines().stream().map(l -> {
            ExpenseLine el = new ExpenseLine();
            el.setExpenseType(l.getExpenseType());
            el.setDescription(l.getDescription());
            el.setAmount(l.getAmount());
            el.setCampaignCode(l.getCampaignCode());
            return el;
        }).collect(Collectors.toList());

        req.setLines(lines);
        double total = lines.stream().mapToDouble(l -> l.getAmount() != null ? l.getAmount() : 0.0).sum();
        req.setTotalAmount(total);

        // Validate against expense masters (per instance and annual budgets)
        for (ExpenseLine l : lines) {
            Optional<ExpenseMaster> masterOpt = masterRepo.findByBranchClassAndExpenseType(req.getBranchCode(), l.getExpenseType());
            if (masterOpt.isPresent()) {
                ExpenseMaster m = masterOpt.get();
                if (m.getPerInstanceBudget() != null && l.getAmount() > m.getPerInstanceBudget()) {
                    throw new IllegalArgumentException("Line amount exceeds per-instance budget for expense type: " + l.getExpenseType());
                }
            }
            if (l.getCampaignCode() != null) {
                campaignRepo.findByCampaignCode(l.getCampaignCode())
                        .orElseThrow(() -> new IllegalArgumentException("Invalid campaign code: " + l.getCampaignCode()));
            }
        }

        return requestRepo.save(req);
    }

    public ExpenseRequest getRequest(Long id) {
        return requestRepo.findById(id).orElseThrow(() -> new ResourceNotFoundException("ExpenseRequest not found: " + id));
    }

    public List<ExpenseRequest> listRequestsByBranch(String branchCode) {
        if (branchCode == null) return requestRepo.findAll();
        return requestRepo.findAll().stream().filter(r -> branchCode.equals(r.getBranchCode())).collect(Collectors.toList());
    }

    @Transactional
    public ExpensePayment payExpense(Long requestId, String paymentMethod) {
        ExpenseRequest req = requestRepo.findById(requestId).orElseThrow(() -> new ResourceNotFoundException("ExpenseRequest not found: " + requestId));
        if (!"APPROVED".equalsIgnoreCase(req.getStatus()) && !"INVOICED".equalsIgnoreCase(req.getStatus())) {
            throw new IllegalStateException("ExpenseRequest must be APPROVED or INVOICED before payment");
        }

        ExpensePayment payment = new ExpensePayment();
        payment.setExpenseRequestId(requestId);
        payment.setAmount(req.getTotalAmount());
        payment.setPaymentDate(LocalDate.now());
        payment.setPaymentMethod(paymentMethod);
        payment.setStatus("INITIATED");
        ExpensePayment saved = paymentRepo.save(payment);

        boolean success = false;
        if ("NEFT".equalsIgnoreCase(paymentMethod)) {
            success = paymentStub.postNeftPayment(saved);
        } else {
            // Simulate other methods as success
            success = true;
        }

        saved.setStatus(success ? "SUCCESS" : "FAILED");
        paymentRepo.save(saved);

        if (success) {
            req.setStatus("PAID");
            requestRepo.save(req);
        }

        return saved;
    }

    @Transactional
    public ExpenseRequest approveRequest(Long id, String approver) {
        ExpenseRequest req = requestRepo.findById(id).orElseThrow(() -> new ResourceNotFoundException("ExpenseRequest not found: " + id));
        req.setStatus("APPROVED");
        return requestRepo.save(req);
    }

    @Transactional
    public ExpenseRequest rejectRequest(Long id, String reason) {
        ExpenseRequest req = requestRepo.findById(id).orElseThrow(() -> new ResourceNotFoundException("ExpenseRequest not found: " + id));
        req.setStatus("REJECTED");
        return requestRepo.save(req);
    }
}
```

---

### `src/main/java/com/yourorg/camps/service/ExpenseWorkflowScheduler.java`
```java
package com.yourorg.camps.service;

import com.yourorg.camps.domain.ExpenseRequest;
import com.yourorg.camps.service.ExpenseService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.util.List;

/**
 * Scheduler to run periodic checks on expense requests (e.g., auto-escalation, reminders).
 */
@Component
public class ExpenseWorkflowScheduler {

    private static final Logger log = LoggerFactory.getLogger(ExpenseWorkflowScheduler.class);

    private final ExpenseService expenseService;

    public ExpenseWorkflowScheduler(ExpenseService expenseService) {
        this.expenseService = expenseService;
    }

    // Example: daily check for submitted requests older than 7 days (simple log)
    @Scheduled(cron = "0 0 3 * * ?")
    public void checkPendingApprovals() {
        List<ExpenseRequest> all = expenseService.listRequestsByBranch(null);
        for (ExpenseRequest r : all) {
            if ("SUBMITTED".equalsIgnoreCase(r.getStatus())) {
                log.info("Pending approval: requestNumber={} branch={} total={}", r.getRequestNumber(), r.getBranchCode(), r.getTotalAmount());
            }
        }
    }
}
```

---

### `src/main/java/com/yourorg/camps/controller/ExpenseController.java`
```java
package com.yourorg.camps.controller;

import com.yourorg.camps.domain.ExpensePayment;
import com.yourorg.camps.domain.ExpenseRequest;
import com.yourorg.camps.dto.ExpenseRequestDto;
import com.yourorg.camps.service.ExpenseService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/expenses")
public class ExpenseController {

    private final ExpenseService service;

    public ExpenseController(ExpenseService service) {
        this.service = service;
    }

    @PostMapping
    public ResponseEntity<ExpenseRequest> create(@Valid @RequestBody ExpenseRequestDto dto) {
        ExpenseRequest saved = service.createExpenseRequest(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }

    @GetMapping("/{id}")
    public ResponseEntity<ExpenseRequest> get(@PathVariable Long id) {
        return ResponseEntity.ok(service.getRequest(id));
    }

    @GetMapping
    public ResponseEntity<List<ExpenseRequest>> list(@RequestParam(required = false) String branch) {
        return ResponseEntity.ok(service.listRequestsByBranch(branch));
    }

    @PostMapping("/{id}/approve")
    public ResponseEntity<ExpenseRequest> approve(@PathVariable Long id, @RequestParam(required = false) String approver) {
        return ResponseEntity.ok(service.approveRequest(id, approver));
    }

    @PostMapping("/{id}/reject")
    public ResponseEntity<ExpenseRequest> reject(@PathVariable Long id, @RequestParam(required = false) String reason) {
        return ResponseEntity.ok(service.rejectRequest(id, reason));
    }

    @PostMapping("/{id}/pay")
    public ResponseEntity<ExpensePayment> pay(@PathVariable Long id, @RequestParam(defaultValue = "NEFT") String method) {
        ExpensePayment payment = service.payExpense(id, method);
        return ResponseEntity.ok(payment);
    }
}
```

---

### `src/test/java/com/yourorg/camps/ExpenseServiceTest.java`
```java
package com.yourorg.camps;

import com.yourorg.camps.domain.ExpenseMaster;
import com.yourorg.camps.domain.ExpenseRequest;
import com.yourorg.camps.dto.ExpenseLineDto;
import com.yourorg.camps.dto.ExpenseRequestDto;
import com.yourorg.camps.repository.*;
import com.yourorg.camps.service.ExpenseService;
import com.yourorg.camps.service.PaymentServiceStub;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.util.Collections;
import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.Mockito.*;

public class ExpenseServiceTest {

    private ExpenseRequestRepository requestRepo;
    private ExpenseMasterRepository masterRepo;
    private CampaignMasterRepository campaignRepo;
    private ExpensePaymentRepository paymentRepo;
    private PaymentServiceStub paymentStub;
    private ExpenseService service;

    @BeforeEach
    public void setup() {
        requestRepo = mock(ExpenseRequestRepository.class);
        masterRepo = mock(ExpenseMasterRepository.class);
        campaignRepo = mock(CampaignMasterRepository.class);
        paymentRepo = mock(ExpensePaymentRepository.class);
        paymentStub = mock(PaymentServiceStub.class);
        service = new ExpenseService(requestRepo, masterRepo, campaignRepo, paymentRepo, paymentStub);
    }

    @Test
    public void createExpenseRequest_shouldRejectIfLineExceedsPerInstanceBudget() {
        ExpenseRequestDto dto = new ExpenseRequestDto();
        dto.setRequestNumber("REQ-001");
        dto.setBranchCode("BR001");
        dto.setRequestedBy("user1");
        dto.setEventDate(LocalDate.now());

        ExpenseLineDto line = new ExpenseLineDto();
        line.setExpenseType("VENUE");
        line.setAmount(50000.0);
        dto.setLines(Collections.singletonList(line));

        ExpenseMaster master = new ExpenseMaster();
        master.setBranchClass("BR001");
        master.setExpenseType("VENUE");
        master.setPerInstanceBudget(10000.0);

        when(masterRepo.findByBranchClassAndExpenseType("BR001", "VENUE")).thenReturn(Optional.of(master));

        assertThatThrownBy(() -> service.createExpenseRequest(dto))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("exceeds per-instance budget");
    }
}
```

---

### `src/test/java/com/yourorg/camps/ExpenseControllerIT.java`
```java
package com.yourorg.camps;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.yourorg.camps.dto.ExpenseLineDto;
import com.yourorg.camps.dto.ExpenseRequestDto;
import org.junit.jupiter.api.AfterAll;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.server.LocalServerPort;
import org.springframework.http.*;
import org.springframework.web.client.RestTemplate;
import org.testcontainers.containers.MySQLContainer;
import org.testcontainers.junit.jupiter.Testcontainers;

import java.time.LocalDate;
import java.util.Collections;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
public class ExpenseControllerIT {

    private static final MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
            .withDatabaseName("camps_db")
            .withUsername("camps")
            .withPassword("camps_pass");

    @LocalServerPort
    private int port;

    private final RestTemplate rest = new RestTemplate();
    private final ObjectMapper mapper = new ObjectMapper();

    @BeforeAll
    public static void startContainer() {
        mysql.start();
        System.setProperty("spring.datasource.url", mysql.getJdbcUrl());
        System.setProperty("spring.datasource.username", mysql.getUsername());
        System.setProperty("spring.datasource.password", mysql.getPassword());
    }

    @AfterAll
    public static void stopContainer() {
        mysql.stop();
    }

    @Test
    public void createApproveAndPayExpense() throws Exception {
        String base = "http://localhost:" + port + "/api/expenses";

        ExpenseRequestDto dto = new ExpenseRequestDto();
        dto.setRequestNumber("REQ-INT-001");
        dto.setBranchCode("BR001");
        dto.setRequestedBy("tester");
        dto.setEventDate(LocalDate.now());

        ExpenseLineDto line = new ExpenseLineDto();
        line.setExpenseType("FOOD");
        line.setAmount(1000.0);
        dto.setLines(Collections.singletonList(line));

        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        HttpEntity<String> req = new HttpEntity<>(mapper.writeValueAsString(dto), headers);

        ResponseEntity<Map> resp = rest.postForEntity(base, req, Map.class);
        assertThat(resp.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        Map body = resp.getBody();
        Integer id = (Integer) body.get("id");

        // Approve
        ResponseEntity<Map> approveResp = rest.postForEntity(base + "/" + id + "/approve", null, Map.class);
        assertThat(approveResp.getStatusCode()).isEqualTo(HttpStatus.OK);

        // Pay
        ResponseEntity<Map> payResp = rest.postForEntity(base + "/" + id + "/pay?method=NEFT", null, Map.class);
        assertThat(payResp.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(payResp.getBody()).containsEntry("status", "SUCCESS");
    }
}
```

---

### `src/main/resources/data.sql` (append these sample rows)
```sql
-- Expense masters
INSERT INTO expense_masters (id, branch_class, expense_type, per_instance_budget, annual_budget)
VALUES (1, 'BR001', 'FOOD', 5000.0, 50000.0);

INSERT INTO expense_masters (id, branch_class, expense_type, per_instance_budget, annual_budget)
VALUES (2, 'BR001', 'TRAVEL', 20000.0, 200000.0);

-- Campaign masters
INSERT INTO campaign_masters (id, campaign_code, campaign_name, expense_type)
VALUES (1, 'CMP-2024-001', 'Summer Promo 2024', 'PRINTING');
```

---

<div style="page-break-after: always;"></div>

# Postman and curl Examples

Use these examples to exercise endpoints across modules.

## Fixed Asset

**Create asset**
```bash
curl -X POST http://localhost:8080/api/fixed-assets \
  -H "Content-Type: application/json" \
  -d '{
    "assetTag":"FA-CLI-001",
    "name":"Practice Laptop",
    "category":"IT",
    "purchaseValue":75000,
    "purchaseDate":"2024-05-10",
    "depreciationRate":20.0
  }'
```

**List assets**
```bash
curl http://localhost:8080/api/fixed-assets
```

**Run depreciation**
```bash
curl -X POST http://localhost:8080/api/fixed-assets/depreciation/run
```

## Printing & Stationery

**Create item**
```bash
curl -X POST http://localhost:8080/api/stationery/items \
  -H "Content-Type: application/json" \
  -d '{
    "sku":"ST-A4-001",
    "name":"A4 Paper 80gsm",
    "branchCode":"BR001",
    "quantityOnHand":200,
    "reorderLevel":50,
    "reorderQuantity":200,
    "unitPrice":250.0
  }'
```

**Create order**
```bash
curl -X POST http://localhost:8080/api/stationery/orders \
  -H "Content-Type: application/json" \
  -d '{
    "orderNumber":"ORD-001",
    "branchCode":"BR001",
    "vendorCode":"VEND-001",
    "lines":[{"sku":"ST-A4-001","description":"A4 Paper","quantity":100,"unitPrice":250.0}]
  }'
```

**Receive goods**
```bash
curl -X POST http://localhost:8080/api/stationery/orders/ORD-001/receive \
  -H "Content-Type: application/json" \
  -d '{"ST-A4-001":100}'
```

## Expense Management

**Create expense request**
```bash
curl -X POST http://localhost:8080/api/expenses \
  -H "Content-Type: application/json" \
  -d '{
    "requestNumber":"REQ-001",
    "branchCode":"BR001",
    "requestedBy":"user1",
    "eventDate":"2024-06-01",
    "lines":[{"expenseType":"FOOD","description":"Catering","amount":1500.0}]
  }'
```

**Approve**
```bash
curl -X POST http://localhost:8080/api/expenses/1/approve
```

**Pay (NEFT)**
```bash
curl -X POST http://localhost:8080/api/expenses/1/pay?method=NEFT
```

---

# Trainer Practice Plan

**Day 1 — Setup & CRUD**
- Create project skeleton, paste `pom.xml`, `CampsApplication`, `application.properties`.
- Start MySQL via Docker Compose.
- Implement `FixedAsset` entity, repository, DTO, service, controller.
- Build and run; test CRUD with curl/Postman.

**Day 2 — Validation & Error Handling**
- Add `@Valid` DTOs, `GlobalExceptionHandler`.
- Add unit tests for service (Mockito).
- Practice debugging failing tests.

**Day 3 — Depreciation & Finacle stub**
- Implement `DepreciationScheduler` and `FinacleClientStub`.
- Run depreciation endpoint; inspect DB changes.
- Add integration test with Testcontainers.

**Day 4 — Extend & Harden**
- Add pagination, search by assetTag, unique constraint handling.
- Add logging and metrics (optional).
- Add DTO mappers (manual or MapStruct later).

**Day 5 — Dockerize & CI**
- Build Docker image, run app with Docker.
- Add GitHub Actions skeleton to run tests on push.

**Printing & Stationery Exercises**
- Add validation to prevent negative `quantityOnHand` and negative `unitPrice`. Add tests.
- Implement artwork upload endpoint (`multipart/form-data`) and download endpoint.
- Implement sequence generation for continuous stationery items.
- Implement invoice and payment flow: `StationeryInvoice` entity and NEFT stub.

**Expense Management Exercises**
- Implement multi-level approval workflow and approval history.
- Add budget consumption tracking and prevent approvals if budget exceeded.
- Implement campaign-only requisitions for head office.
- Add invoice file upload and link to `ExpenseRequest`.
- Replace `PaymentServiceStub` with real HTTP client integration and add retry/backoff.

---

# Appendix: Extending the Project and CI/CD Notes

**Extending integrations**
- Replace `FinacleClientStub` and `PaymentServiceStub` with `WebClient` or `RestTemplate` calls to real endpoints. Add authentication, retries, and circuit breakers (Resilience4j).
- Add audit fields (`createdBy`, `createdAt`, `updatedBy`, `updatedAt`) using JPA entity listeners or Spring Data `@CreatedDate`/`@LastModifiedDate`.

**CI/CD outline (GitHub Actions)**
- Workflow: `on: [push]` → steps: checkout, set up JDK 17, run `mvn -B -DskipTests package`, run tests, build Docker image, push to registry.
- Use secrets for Docker registry credentials and database credentials for integration tests.

**PDF generation**
- Use Pandoc or wkhtmltopdf to convert this Markdown to PDF. Ensure code blocks use monospaced font and page breaks between major sections.

---

**End of guide.**