I’ll deliver the **complete, ready‑to‑paste `CAMPS_Guide.md`** in **multiple parts** so you can copy each part into a single Markdown file without truncation. I’m starting with **Part 1** (Core project, Fixed Asset module and core config). I’ll follow with Parts 2–4 containing Printing & Stationery, Expense Management, file upload/report/NEFT additions, Swagger, tests, and the final README/export instructions. Copy each part in order into `CAMPS_Guide.md`.

---

### **CAMPS_Guide.md — Part 1 of 4**
*(Title, TOC, Overview, Technologies, Setup, Project Structure, Core files, Fixed Asset module — full line‑by‑line code)*

```markdown
# CAMPS Project Guide

**CAMPS (Corporate Asset Management Procurement System)**  
*Enterprise application for ERP implementation — Fixed Asset Management, Expense Management, Printing & Stationery*  

**Technologies:** Java 17, Spring Boot 3.x, Spring Data JPA, REST API, MySQL 8, JUnit 5, Docker, Maven, Apache POI, OpenPDF, springdoc-openapi  
**Author:** amod  
**Date:** 2026-06-16

---

## Table of Contents

1. [Project Overview](#project-overview)  
2. [Technologies and Tools](#technologies-and-tools)  
3. [Setup Instructions](#setup-instructions)  
4. [Project Structure](#project-structure)  
5. [Batch 1 — Core + Fixed Asset Module](#batch-1---core--fixed-asset-module)  
   - Core files and Fixed Asset module code  
6. [Batch 2 — Printing & Stationery Module](#batch-2---printing--stationery-module)  
7. [Batch 3 — Expense Management Module](#batch-3---expense-management-module)  
8. [File Upload & Download Implementation](#file-upload--download-implementation)  
9. [Report Generation Implementation](#report-generation-implementation)  
10. [NEFT Payment Integration (pluggable)](#neft-payment-integration-pluggable)  
11. [Swagger / OpenAPI](#swagger--openapi)  
12. [Tests](#tests)  
13. [Postman and curl Examples](#postman-and-curl-examples)  
14. [Trainer Practice Plan](#trainer-practice-plan)  
15. [Appendix: Extending the Project and CI/CD Notes](#appendix-extending-the-project-and-cicd-notes)

---

## Project Overview

**“CAMPS (Corporate Asset Management Procurement System) is an enterprise application tailored for ERP implementation. It features multiple modules, including Fixed Asset Management, Expense Management, and Printing & Stationery.”**

This guide contains full, line‑by‑line source code for a training implementation of CAMPS using Java 17, Spring Boot, Spring Data JPA, REST APIs, MySQL, JUnit 5, Docker, Apache POI, OpenPDF, and springdoc-openapi. Paste each code block into the corresponding file path in your project.

---

## Technologies and Tools

- **Java 17** — language and runtime.  
- **Spring Boot 3.x** — application framework.  
- **Spring Data JPA** — ORM and repository abstractions.  
- **MySQL 8** — database.  
- **JUnit 5 & Testcontainers** — unit and integration testing.  
- **Docker & Docker Compose** — containerized MySQL and app packaging.  
- **Maven** — build and dependency management.  
- **Apache POI** — Excel report generation.  
- **OpenPDF** — PDF generation.  
- **springdoc-openapi** — Swagger UI / OpenAPI.  
- **commons-io** — file utilities.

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
│  │  ├─ WebConfig.java
│  │  └─ OpenApiConfig.java
│  ├─ exception/
│  │  ├─ GlobalExceptionHandler.java
│  │  └─ ResourceNotFoundException.java
│  ├─ domain/
│  │  └─ (entities)
│  ├─ dto/
│  ├─ repository/
│  ├─ service/
│  └─ controller/
└─ src/test/java/com/yourorg/camps/
   └─ (tests)
```

---

# Batch 1 — Core + Fixed Asset Module

> Paste each file into the exact path shown.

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
    <springdoc.version>2.1.0</springdoc.version>
    <poi.version>5.2.3</poi.version>
    <openpdf.version>1.3.30</openpdf.version>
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

    <!-- OpenAPI / Swagger UI -->
    <dependency>
      <groupId>org.springdoc</groupId>
      <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
      <version>${springdoc.version}</version>
    </dependency>

    <!-- Apache POI for Excel -->
    <dependency>
      <groupId>org.apache.poi</groupId>
      <artifactId>poi-ooxml</artifactId>
      <version>${poi.version}</version>
    </dependency>

    <!-- OpenPDF for PDF generation -->
    <dependency>
      <groupId>com.github.librepdf</groupId>
      <artifactId>openpdf</artifactId>
      <version>${openpdf.version}</version>
    </dependency>

    <!-- Commons IO -->
    <dependency>
      <groupId>commons-io</groupId>
      <artifactId>commons-io</artifactId>
      <version>2.11.0</version>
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

    <!-- HTTP client for NEFT skeleton -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-webflux</artifactId>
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

# Swagger / OpenAPI
springdoc.api-docs.path=/v3/api-docs
springdoc.swagger-ui.path=/swagger-ui.html

# File upload limits
spring.servlet.multipart.max-file-size=20MB
spring.servlet.multipart.max-request-size=20MB

# Report settings
reports.temp-dir=./tmp/reports

# NEFT client (example)
neft.api.base-url=https://bank.example.com/api
neft.api.timeout-ms=5000
```

---

### `src/main/resources/data.sql`
```sql
-- Fixed assets sample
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

### `src/main/java/com/yourorg/camps/config/OpenApiConfig.java`
```java
package com.yourorg.camps.config;

import io.swagger.v3.oas.models.Components;
import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Contact;
import io.swagger.v3.oas.models.info.Info;
import io.swagger.v3.oas.models.info.License;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class OpenApiConfig {

    @Bean
    public OpenAPI campsOpenAPI() {
        return new OpenAPI()
                .components(new Components())
                .info(new Info()
                        .title("CAMPS API")
                        .description("CAMPS (Corporate Asset Management Procurement System) API documentation")
                        .version("1.0.0")
                        .contact(new Contact().name("amod").email("amod@example.com"))
                        .license(new License().name("Proprietary")));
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
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@Tag(name = "Fixed Assets", description = "APIs for managing fixed assets")
@RestController
@RequestMapping("/api/fixed-assets")
public class FixedAssetController {

    private final FixedAssetService service;

    public FixedAssetController(FixedAssetService service) {
        this.service = service;
    }

    @Operation(summary = "Create a fixed asset", description = "Create a new fixed asset record")
    @PostMapping
    public ResponseEntity<FixedAsset> create(@Valid @RequestBody FixedAssetDto dto) {
        FixedAsset created = service.create(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }

    @Operation(summary = "Get fixed asset by id")
    @GetMapping("/{id}")
    public ResponseEntity<FixedAsset> getById(@PathVariable Long id) {
        return ResponseEntity.ok(service.findById(id));
    }

    @Operation(summary = "List all fixed assets")
    @GetMapping
    public ResponseEntity<List<FixedAsset>> getAll() {
        return ResponseEntity.ok(service.findAll());
    }

    @Operation(summary = "Update a fixed asset")
    @PutMapping("/{id}")
    public ResponseEntity<FixedAsset> update(@PathVariable Long id, @Valid @RequestBody FixedAssetDto dto) {
        return ResponseEntity.ok(service.update(id, dto));
    }

    @Operation(summary = "Delete a fixed asset")
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }

    @Operation(summary = "Run depreciation now")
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

```

---

**End of Part 1.**

I will now send **Part 2** (Printing & Stationery module: entities, DTOs, repositories, services, controllers, scheduler, tests, sample data). Would you like me to continue with Part 2 now?

### CAMPS_Guide.md — Part 2 of 4  
*(Printing & Stationery module: entities, DTOs, repositories, services, controllers, scheduler, tests, sample data — full line‑by‑line code)*

```markdown
# Batch 2 — Printing & Stationery Module

This part contains the full code for the Printing & Stationery module: entities, DTOs, repositories, service, scheduler, controller, tests, and sample `data.sql` rows. Paste each code block into the exact file path shown.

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
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.*;

@Tag(name = "Stationery", description = "APIs for stationery items and orders")
@RestController
@RequestMapping("/api/stationery")
public class StationeryController {

    private final StationeryService service;

    public StationeryController(StationeryService service) {
        this.service = service;
    }

    // Item endpoints

    @Operation(summary = "Create or update a stationery item")
    @PostMapping("/items")
    public ResponseEntity<StationeryItem> createOrUpdateItem(@Valid @RequestBody StationeryItemDto dto) {
        StationeryItem saved = service.createOrUpdateItem(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }

    @Operation(summary = "Get stationery item by id")
    @GetMapping("/items/{id}")
    public ResponseEntity<StationeryItem> getItem(@PathVariable Long id) {
        return ResponseEntity.ok(service.getItem(id));
    }

    @Operation(summary = "List stationery items by branch")
    @GetMapping("/items")
    public ResponseEntity<List<StationeryItem>> listItems(@RequestParam(required = false) String branch) {
        if (branch != null) {
            return ResponseEntity.ok(service.listItemsByBranch(branch));
        } else {
            return ResponseEntity.ok(service.listItemsByBranch("ALL")); // fallback: implement as needed
        }
    }

    // Orders

    @Operation(summary = "Create stationery order")
    @PostMapping("/orders")
    public ResponseEntity<StationeryOrder> createOrder(@Valid @RequestBody StationeryOrderDto dto) {
        StationeryOrder saved = service.createOrder(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }

    @Operation(summary = "Get stationery order by id")
    @GetMapping("/orders/{id}")
    public ResponseEntity<StationeryOrder> getOrder(@PathVariable Long id) {
        return ResponseEntity.ok(service.getOrder(id));
    }

    @Operation(summary = "Receive goods for an order")
    @PostMapping("/orders/{orderNumber}/receive")
    public ResponseEntity<StationeryOrder> receiveGoods(@PathVariable String orderNumber, @RequestBody Map<String, Integer> receivedQuantities) {
        StationeryOrder saved = service.receiveGoods(orderNumber, receivedQuantities);
        return ResponseEntity.ok(saved);
    }

    @Operation(summary = "Get reorder suggestions")
    @GetMapping("/reorder/suggestions")
    public ResponseEntity<List<StationeryItem>> getReorderSuggestions() {
        return ResponseEntity.ok(service.findItemsToReorder());
    }

    @Operation(summary = "Create reorder for an item")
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

**End of Part 2.**
```

---

When you're ready I will send **Part 3** (Expense Management module with invoice entity, NEFT client, file storage, report service, controllers and tests).

### CAMPS_Guide.md — Part 3 of 4  
*(Expense Management module, file upload, report generation, NEFT client, controllers, services, and tests — full line‑by‑line code)*

```markdown
# Batch 3 — Expense Management Module (with Invoice upload, NEFT, Reports)

This part contains the Expense Management module and the added file upload, report generation, and NEFT integration code. Paste each code block into the exact file path shown.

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

### `src/main/java/com/yourorg/camps/domain/Invoice.java`
```java
package com.yourorg.camps.domain;

import jakarta.persistence.*;
import java.time.LocalDate;

@Entity
@Table(name = "invoices")
public class Invoice {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "expense_request_id")
    private Long expenseRequestId;

    @Column(name = "file_name")
    private String fileName;

    @Column(name = "content_type")
    private String contentType;

    @Lob
    @Column(name = "file_data")
    private byte[] fileData;

    @Column(name = "uploaded_at")
    private LocalDate uploadedAt;

    public Invoice() {}

    // Getters and setters

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public Long getExpenseRequestId() { return expenseRequestId; }
    public void setExpenseRequestId(Long expenseRequestId) { this.expenseRequestId = expenseRequestId; }

    public String getFileName() { return fileName; }
    public void setFileName(String fileName) { this.fileName = fileName; }

    public String getContentType() { return contentType; }
    public void setContentType(String contentType) { this.contentType = contentType; }

    public byte[] getFileData() { return fileData; }
    public void setFileData(byte[] fileData) { this.fileData = fileData; }

    public LocalDate getUploadedAt() { return uploadedAt; }
    public void setUploadedAt(LocalDate uploadedAt) { this.uploadedAt = uploadedAt; }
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

### `src/main/java/com/yourorg/camps/repository/InvoiceRepository.java`
```java
package com.yourorg.camps.repository;

import com.yourorg.camps.domain.Invoice;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface InvoiceRepository extends JpaRepository<Invoice, Long> {
    Optional<Invoice> findByExpenseRequestId(Long expenseRequestId);
}
```

---

### `src/main/java/com/yourorg/camps/service/FileStorageService.java`
```java
package com.yourorg.camps.service;

import com.yourorg.camps.domain.Artwork;
import com.yourorg.camps.domain.Invoice;
import com.yourorg.camps.domain.StationeryItem;
import com.yourorg.camps.repository.InvoiceRepository;
import com.yourorg.camps.repository.StationeryItemRepository;
import org.apache.commons.io.FilenameUtils;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.multipart.MultipartFile;

import java.io.IOException;
import java.time.LocalDate;
import java.util.Optional;

@Service
public class FileStorageService {

    private final StationeryItemRepository itemRepo;
    private final InvoiceRepository invoiceRepo;

    public FileStorageService(StationeryItemRepository itemRepo, InvoiceRepository invoiceRepo) {
        this.itemRepo = itemRepo;
        this.invoiceRepo = invoiceRepo;
    }

    @Transactional
    public Artwork storeArtwork(Long itemId, MultipartFile file) throws IOException {
        StationeryItem item = itemRepo.findById(itemId).orElseThrow(() -> new IllegalArgumentException("Item not found: " + itemId));
        Artwork artwork = item.getArtwork();
        if (artwork == null) {
            artwork = new Artwork();
        }
        artwork.setFileName(FilenameUtils.getName(file.getOriginalFilename()));
        artwork.setFileType(file.getContentType());
        artwork.setFileData(file.getBytes());
        item.setArtwork(artwork);
        itemRepo.save(item);
        return artwork;
    }

    public Optional<Artwork> getArtwork(Long itemId) {
        return itemRepo.findById(itemId).map(StationeryItem::getArtwork);
    }

    @Transactional
    public Invoice storeInvoice(Long expenseRequestId, MultipartFile file) throws IOException {
        Invoice invoice = invoiceRepo.findByExpenseRequestId(expenseRequestId).orElseGet(Invoice::new);
        invoice.setExpenseRequestId(expenseRequestId);
        invoice.setFileName(FilenameUtils.getName(file.getOriginalFilename()));
        invoice.setContentType(file.getContentType());
        invoice.setFileData(file.getBytes());
        invoice.setUploadedAt(LocalDate.now());
        return invoiceRepo.save(invoice);
    }

    public Optional<Invoice> getInvoice(Long expenseRequestId) {
        return invoiceRepo.findByExpenseRequestId(expenseRequestId);
    }
}
```

---

### `src/main/java/com/yourorg/camps/service/NeftClient.java`
```java
package com.yourorg.camps.service;

import com.yourorg.camps.domain.ExpensePayment;

public interface NeftClient {
    /**
     * Post NEFT payment. Return true if successful.
     */
    boolean postNeftPayment(ExpensePayment payment);
}
```

---

### `src/main/java/com/yourorg/camps/service/NeftHttpClient.java`
```java
package com.yourorg.camps.service;

import com.yourorg.camps.domain.ExpensePayment;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;
import org.springframework.web.reactive.function.client.WebClient;

@Component
public class NeftHttpClient implements NeftClient {

    private static final Logger log = LoggerFactory.getLogger(NeftHttpClient.class);
    private final WebClient webClient;

    public NeftHttpClient(@Value("${neft.api.base-url:}") String baseUrl) {
        this.webClient = WebClient.builder()
                .baseUrl(baseUrl != null && !baseUrl.isBlank() ? baseUrl : "http://localhost:8081")
                .build();
    }

    @Override
    public boolean postNeftPayment(ExpensePayment payment) {
        // Skeleton: replace path and payload with real bank API contract
        try {
            log.info("NeftHttpClient: posting NEFT for expenseRequestId={} amount={}", payment.getExpenseRequestId(), payment.getAmount());
            // Example synchronous call (blocking) for simplicity
            String resp = webClient.post()
                    .uri("/neft/pay")
                    .contentType(MediaType.APPLICATION_JSON)
                    .bodyValue(payment)
                    .retrieve()
                    .bodyToMono(String.class)
                    .block();
            log.info("NeftHttpClient response: {}", resp);
            return true;
        } catch (Exception ex) {
            log.error("NEFT call failed", ex);
            return false;
        }
    }
}
```

---

### `src/main/java/com/yourorg/camps/service/PaymentServiceStub.java`
```java
package com.yourorg.camps.service;

import com.yourorg.camps.domain.ExpensePayment;
import com.yourorg.camps.repository.ExpensePaymentRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Component
public class PaymentServiceStub {

    private static final Logger log = LoggerFactory.getLogger(PaymentServiceStub.class);

    private final NeftClient neftClient;
    private final ExpensePaymentRepository paymentRepo;

    public PaymentServiceStub(NeftClient neftClient, ExpensePaymentRepository paymentRepo) {
        this.neftClient = neftClient;
        this.paymentRepo = paymentRepo;
    }

    public boolean postNeftPayment(ExpensePayment payment) {
        log.info("Payment stub: initiating NEFT for expenseRequestId={} amount={}", payment.getExpenseRequestId(), payment.getAmount());
        boolean success = false;
        try {
            if (neftClient != null) {
                success = neftClient.postNeftPayment(payment);
            } else {
                // fallback simulation
                success = true;
            }
        } catch (Exception ex) {
            log.error("NEFT simulation failed", ex);
            success = false;
        }
        payment.setStatus(success ? "SUCCESS" : "FAILED");
        paymentRepo.save(payment);
        return success;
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
            saved.setStatus("SUCCESS");
            paymentRepo.save(saved);
        }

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
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@Tag(name = "Expenses", description = "APIs for expense requests and payments")
@RestController
@RequestMapping("/api/expenses")
public class ExpenseController {

    private final ExpenseService service;

    public ExpenseController(ExpenseService service) {
        this.service = service;
    }

    @Operation(summary = "Create an expense request")
    @PostMapping
    public ResponseEntity<ExpenseRequest> create(@Valid @RequestBody ExpenseRequestDto dto) {
        ExpenseRequest saved = service.createExpenseRequest(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }

    @Operation(summary = "Get expense request by id")
    @GetMapping("/{id}")
    public ResponseEntity<ExpenseRequest> get(@PathVariable Long id) {
        return ResponseEntity.ok(service.getRequest(id));
    }

    @Operation(summary = "List expense requests by branch")
    @GetMapping
    public ResponseEntity<List<ExpenseRequest>> list(@RequestParam(required = false) String branch) {
        return ResponseEntity.ok(service.listRequestsByBranch(branch));
    }

    @Operation(summary = "Approve an expense request")
    @PostMapping("/{id}/approve")
    public ResponseEntity<ExpenseRequest> approve(@PathVariable Long id, @RequestParam(required = false) String approver) {
        return ResponseEntity.ok(service.approveRequest(id, approver));
    }

    @Operation(summary = "Reject an expense request")
    @PostMapping("/{id}/reject")
    public ResponseEntity<ExpenseRequest> reject(@PathVariable Long id, @RequestParam(required = false) String reason) {
        return ResponseEntity.ok(service.rejectRequest(id, reason));
    }

    @Operation(summary = "Pay an expense request")
    @PostMapping("/{id}/pay")
    public ResponseEntity<ExpensePayment> pay(@PathVariable Long id, @RequestParam(defaultValue = "NEFT") String method) {
        ExpensePayment payment = service.payExpense(id, method);
        return ResponseEntity.ok(payment);
    }
}
```

---

### `src/main/java/com/yourorg/camps/controller/ExpenseFileController.java`
```java
package com.yourorg.camps.controller;

import com.yourorg.camps.domain.Invoice;
import com.yourorg.camps.service.FileStorageService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;

import java.io.IOException;

@Tag(name = "Expense Files", description = "Upload and download invoices for expense requests")
@RestController
@RequestMapping("/api/expenses")
public class ExpenseFileController {

    private final FileStorageService storageService;

    public ExpenseFileController(FileStorageService storageService) {
        this.storageService = storageService;
    }

    @Operation(summary = "Upload invoice for an expense request")
    @PostMapping("/{id}/invoice")
    public ResponseEntity<?> uploadInvoice(@PathVariable Long id, @RequestParam("file") MultipartFile file) throws IOException {
        String contentType = file.getContentType();
        if (contentType == null) contentType = MediaType.APPLICATION_OCTET_STREAM_VALUE;
        if (!isAllowed(contentType)) {
            return ResponseEntity.badRequest().body("Unsupported file type: " + contentType);
        }
        Invoice saved = storageService.storeInvoice(id, file);
        return ResponseEntity.ok(saved.getId());
    }

    @Operation(summary = "Download invoice for an expense request")
    @GetMapping("/{id}/invoice")
    public ResponseEntity<byte[]> downloadInvoice(@PathVariable Long id) {
        return storageService.getInvoice(id)
                .map(inv -> ResponseEntity.ok()
                        .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"" + inv.getFileName() + "\"")
                        .contentType(MediaType.parseMediaType(inv.getContentType() != null ? inv.getContentType() : MediaType.APPLICATION_OCTET_STREAM_VALUE))
                        .body(inv.getFileData()))
                .orElseGet(() -> ResponseEntity.notFound().build());
    }

    private boolean isAllowed(String contentType) {
        return contentType.equals(MediaType.APPLICATION_PDF_VALUE)
                || contentType.equals(MediaType.IMAGE_PNG_VALUE)
                || contentType.equals(MediaType.IMAGE_JPEG_VALUE);
    }
}
```

---

### `src/main/java/com/yourorg/camps/service/ReportService.java`
```java
package com.yourorg.camps.service;

import com.yourorg.camps.domain.FixedAsset;
import com.yourorg.camps.repository.FixedAssetRepository;
import com.lowagie.text.*;
import com.lowagie.text.pdf.PdfWriter;
import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;
import org.springframework.stereotype.Service;

import java.io.ByteArrayOutputStream;
import java.time.format.DateTimeFormatter;
import java.util.List;

@Service
public class ReportService {

    private final FixedAssetRepository fixedAssetRepository;

    public ReportService(FixedAssetRepository fixedAssetRepository) {
        this.fixedAssetRepository = fixedAssetRepository;
    }

    public byte[] generateFixedAssetDepreciationPdf() throws Exception {
        List<FixedAsset> assets = fixedAssetRepository.findAll();
        Document document = new Document();
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        PdfWriter.getInstance(document, baos);
        document.open();
        Font title = FontFactory.getFont(FontFactory.HELVETICA_BOLD, 16);
        document.add(new Paragraph("Fixed Asset Depreciation Report", title));
        document.add(new Paragraph("Generated: " + java.time.LocalDate.now().format(DateTimeFormatter.ISO_DATE)));
        document.add(Chunk.NEWLINE);

        for (FixedAsset a : assets) {
            document.add(new Paragraph(String.format("AssetTag: %s | Name: %s | PurchaseValue: %.2f | AccumulatedDepreciation: %.2f | NBV: %.2f",
                    a.getAssetTag(), a.getName(), a.getPurchaseValue() == null ? 0.0 : a.getPurchaseValue(),
                    a.getAccumulatedDepreciation() == null ? 0.0 : a.getAccumulatedDepreciation(),
                    a.getNetBookValue() == null ? 0.0 : a.getNetBookValue())));
        }

        document.close();
        return baos.toByteArray();
    }

    public byte[] generateFixedAssetDepreciationExcel() throws Exception {
        List<FixedAsset> assets = fixedAssetRepository.findAll();
        try (Workbook wb = new XSSFWorkbook(); ByteArrayOutputStream baos = new ByteArrayOutputStream()) {
            Sheet sheet = wb.createSheet("Depreciation");
            Row header = sheet.createRow(0);
            header.createCell(0).setCellValue("AssetTag");
            header.createCell(1).setCellValue("Name");
            header.createCell(2).setCellValue("PurchaseValue");
            header.createCell(3).setCellValue("AccumulatedDepreciation");
            header.createCell(4).setCellValue("NetBookValue");

            int r = 1;
            for (FixedAsset a : assets) {
                Row row = sheet.createRow(r++);
                row.createCell(0).setCellValue(a.getAssetTag());
                row.createCell(1).setCellValue(a.getName());
                row.createCell(2).setCellValue(a.getPurchaseValue() == null ? 0.0 : a.getPurchaseValue());
                row.createCell(3).setCellValue(a.getAccumulatedDepreciation() == null ? 0.0 : a.getAccumulatedDepreciation());
                row.createCell(4).setCellValue(a.getNetBookValue() == null ? 0.0 : a.getNetBookValue());
            }
            wb.write(baos);
            return baos.toByteArray();
        }
    }
}
```

---

### `src/test/java/com/yourorg/camps/FileStorageServiceTest.java`
```java
package com.yourorg.camps;

import com.yourorg.camps.domain.StationeryItem;
import com.yourorg.camps.repository.InvoiceRepository;
import com.yourorg.camps.repository.StationeryItemRepository;
import com.yourorg.camps.service.FileStorageService;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.mock.web.MockMultipartFile;

import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.*;

public class FileStorageServiceTest {

    private StationeryItemRepository itemRepo;
    private InvoiceRepository invoiceRepo;
    private FileStorageService service;

    @BeforeEach
    public void setup() {
        itemRepo = mock(StationeryItemRepository.class);
        invoiceRepo = mock(InvoiceRepository.class);
        service = new FileStorageService(itemRepo, invoiceRepo);
    }

    @Test
    public void storeArtwork_shouldAttachToItem() throws Exception {
        StationeryItem item = new StationeryItem();
        item.setId(1L);
        when(itemRepo.findById(1L)).thenReturn(Optional.of(item));
        when(itemRepo.save(any())).thenAnswer(inv -> inv.getArgument(0));

        MockMultipartFile file = new MockMultipartFile("file", "logo.png", "image/png", "data".getBytes());
        var artwork = service.storeArtwork(1L, file);
        assertThat(artwork.getFileName()).isEqualTo("logo.png");
        assertThat(artwork.getFileData()).isNotNull();
        verify(itemRepo, times(1)).save(any());
    }

    @Test
    public void storeInvoice_shouldSaveInvoice() throws Exception {
        when(invoiceRepo.findByExpenseRequestId(10L)).thenReturn(Optional.empty());
        when(invoiceRepo.save(any())).thenAnswer(inv -> inv.getArgument(0));

        MockMultipartFile file = new MockMultipartFile("file", "inv.pdf", "application/pdf", "pdfdata".getBytes());
        var invoice = service.storeInvoice(10L, file);
        assertThat(invoice.getExpenseRequestId()).isEqualTo(10L);
        assertThat(invoice.getFileName()).isEqualTo("inv.pdf");
        verify(invoiceRepo, times(1)).save(any());
    }
}
```

---

### `src/test/java/com/yourorg/camps/ReportServiceTest.java`
```java
package com.yourorg.camps;

import com.yourorg.camps.domain.FixedAsset;
import com.yourorg.camps.repository.FixedAssetRepository;
import com.yourorg.camps.service.ReportService;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.*;

public class ReportServiceTest {

    private FixedAssetRepository fixedAssetRepository;
    private ReportService reportService;

    @BeforeEach
    public void setup() {
        fixedAssetRepository = mock(FixedAssetRepository.class);
        reportService = new ReportService(fixedAssetRepository);
    }

    @Test
    public void generateFixedAssetDepreciationPdf_shouldReturnBytes() throws Exception {
        FixedAsset a = new FixedAsset();
        a.setAssetTag("FA-001");
        a.setName("Laptop");
        a.setPurchaseValue(100000.0);
        a.setAccumulatedDepreciation(10000.0);
        a.setNetBookValue(90000.0);
        when(fixedAssetRepository.findAll()).thenReturn(List.of(a));

        byte[] pdf = reportService.generateFixedAssetDepreciationPdf();
        assertThat(pdf).isNotNull();
        assertThat(pdf.length).isGreaterThan(100);
        verify(fixedAssetRepository, times(1)).findAll();
    }

    @Test
    public void generateFixedAssetDepreciationExcel_shouldReturnBytes() throws Exception {
        FixedAsset a = new FixedAsset();
        a.setAssetTag("FA-002");
        a.setName("Chair");
        a.setPurchaseValue(5000.0);
        a.setAccumulatedDepreciation(500.0);
        a.setNetBookValue(4500.0);
        when(fixedAssetRepository.findAll()).thenReturn(List.of(a));

        byte[] xlsx = reportService.generateFixedAssetDepreciationExcel();
        assertThat(xlsx).isNotNull();
        assertThat(xlsx.length).isGreaterThan(100);
        verify(fixedAssetRepository, times(1)).findAll();
    }
}
```

---

### `src/test/java/com/yourorg/camps/PaymentServiceStubTest.java`
```java
package com.yourorg.camps;

import com.yourorg.camps.domain.ExpensePayment;
import com.yourorg.camps.repository.ExpensePaymentRepository;
import com.yourorg.camps.service.NeftClient;
import com.yourorg.camps.service.PaymentServiceStub;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import static org.mockito.Mockito.*;
import static org.assertj.core.api.Assertions.assertThat;

public class PaymentServiceStubTest {

    private NeftClient neftClient;
    private ExpensePaymentRepository paymentRepo;
    private PaymentServiceStub paymentService;

    @BeforeEach
    public void setup() {
        neftClient = mock(NeftClient.class);
        paymentRepo = mock(ExpensePaymentRepository.class);
        paymentService = new PaymentServiceStub(neftClient, paymentRepo);
    }

    @Test
    public void postNeftPayment_shouldPersistSuccess() {
        ExpensePayment p = new ExpensePayment();
        p.setExpenseRequestId(1L);
        p.setAmount(1000.0);
        when(neftClient.postNeftPayment(p)).thenReturn(true);
        when(paymentRepo.save(any())).thenAnswer(inv -> inv.getArgument(0));

        boolean result = paymentService.postNeftPayment(p);
        assertThat(result).isTrue();
        assertThat(p.getStatus()).isEqualTo("SUCCESS");
        verify(paymentRepo, times(1)).save(any());
    }

    @Test
    public void postNeftPayment_shouldPersistFailure() {
        ExpensePayment p = new ExpensePayment();
        p.setExpenseRequestId(2L);
        p.setAmount(2000.0);
        when(neftClient.postNeftPayment(p)).thenReturn(false);
        when(paymentRepo.save(any())).thenAnswer(inv -> inv.getArgument(0));

        boolean result = paymentService.postNeftPayment(p);
        assertThat(result).isFalse();
        assertThat(p.getStatus()).isEqualTo("FAILED");
        verify(paymentRepo, times(1)).save(any());
    }
}
```

---

**End of Part 3.**

When you're ready I will send **Part 4** (file upload/report/NEFT usage examples, Swagger notes, Postman/curl examples, final build & PDF export instructions). Would you like me to continue with Part 4 now?

### CAMPS_Guide.md — Part 4 of 4  
*(Usage examples, Swagger notes, build & run, PDF export, troubleshooting, final checklist — full line‑by‑line content)*

```markdown
# Part 4 — Usage, Swagger, Build, PDF Export, Troubleshooting, Final Checklist

This final part contains usage examples (curl/Postman), Swagger notes, build and run instructions, PDF export instructions for the guide, troubleshooting tips, and a final checklist. Append this to the `CAMPS_Guide.md` file after Parts 1–3.

---

## File Upload and Download Examples

### Upload artwork for a stationery item
```bash
curl -X POST "http://localhost:8080/api/stationery/items/1/artwork" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@/path/to/logo.png"
```

### Download artwork
```bash
curl -O "http://localhost:8080/api/stationery/items/1/artwork"
```

### Upload invoice for an expense request
```bash
curl -X POST "http://localhost:8080/api/expenses/1/invoice" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@/path/to/invoice.pdf"
```

### Download invoice
```bash
curl -O "http://localhost:8080/api/expenses/1/invoice"
```

---

## Report Generation Examples

### Generate Fixed Asset Depreciation PDF
```bash
curl -o fixed_asset_depreciation.pdf "http://localhost:8080/api/reports/fixed-assets/depreciation?format=pdf"
```

### Generate Fixed Asset Depreciation Excel
```bash
curl -o fixed_asset_depreciation.xlsx "http://localhost:8080/api/reports/fixed-assets/depreciation?format=excel"
```

---

## NEFT Payment Flow (Simulation)

### Pay an expense request (NEFT simulation)
1. Create expense request (use the API or UI).
2. Approve the request:
```bash
curl -X POST "http://localhost:8080/api/expenses/{id}/approve"
```
3. Trigger payment (NEFT):
```bash
curl -X POST "http://localhost:8080/api/expenses/{id}/pay?method=NEFT"
```
- The `PaymentServiceStub` will call `NeftClient` if configured; otherwise it simulates success and persists payment status.

---

## Swagger / OpenAPI

- **OpenAPI JSON**: `http://localhost:8080/v3/api-docs`  
- **Swagger UI**: `http://localhost:8080/swagger-ui.html` or `http://localhost:8080/swagger-ui/index.html`

**Notes**
- Controllers are annotated with `@Tag` and `@Operation` to improve grouping and method descriptions.
- If you add security (JWT/OAuth2), update `OpenApiConfig` to declare security schemes in `Components()`.

---

## Build and Run (detailed)

1. **Start MySQL with Docker Compose**
```bash
docker-compose up -d
```
2. **Build the project**
```bash
mvn clean package -DskipTests
```
3. **Run the application**
```bash
java -jar target/camps-0.0.1-SNAPSHOT.jar
```
4. **Run tests**
- Unit tests:
```bash
mvn -Dtest=ReportServiceTest test
```
- All tests:
```bash
mvn test
```
- Integration tests (Testcontainers; Docker must be running):
```bash
mvn test -DskipITs=false
```

---

## Local Development Tips

- If `spring.datasource.url` is overridden by Testcontainers during tests, ensure you do not hardcode DB URL in `application.properties` for test profiles.
- To run with a local MySQL instance, update `application.properties` or set environment variables:
  - `SPRING_DATASOURCE_URL`
  - `SPRING_DATASOURCE_USERNAME`
  - `SPRING_DATASOURCE_PASSWORD`
- For large file uploads in development, consider increasing `spring.servlet.multipart.max-file-size` and `max-request-size`.

---

## PDF Export of This Guide

If you want to convert the assembled `CAMPS_Guide.md` into a PDF, use **Pandoc** (recommended) or **wkhtmltopdf**. Below are tested commands.

### Using Pandoc + XeLaTeX
1. Install Pandoc and a LaTeX engine (MiKTeX on Windows or TeX Live on Linux/macOS).
2. From the folder containing `CAMPS_Guide.md`:
```bash
pandoc CAMPS_Guide.md -o CAMPS_Project_Guide.pdf --pdf-engine=xelatex -V geometry:margin=1in --toc
```
- Add `-V papersize:a4` for A4.
- Ensure code blocks use language tags (```java, ```xml) for proper formatting.

### Using Pandoc → HTML → wkhtmltopdf
1. Convert Markdown to standalone HTML:
```bash
pandoc CAMPS_Guide.md -o CAMPS_Guide.html --standalone
```
2. Convert HTML to PDF:
```bash
wkhtmltopdf --enable-local-file-access --footer-center "[page]" CAMPS_Guide.html CAMPS_Project_Guide.pdf
```
- Use `--enable-local-file-access` to include local images/CSS.

---

## Troubleshooting

- **`pandoc` or `xelatex` not found**: add their `bin` folders to `PATH` or install the missing tool.
- **Testcontainers failing**: ensure Docker is running and accessible to your user.
- **Large file upload errors**: increase multipart limits in `application.properties`.
- **OpenAPI not showing endpoints**: ensure controllers are in component-scan path and application restarted after adding `springdoc` dependency.
- **Database schema issues**: check `spring.jpa.hibernate.ddl-auto` (set to `update` for development; use migrations for production).

---

## Security Considerations

- File uploads are stored in the database in this sample. For production, prefer object storage (S3) or filesystem with access controls.
- Add authentication and authorization (JWT/OAuth2) before exposing endpoints in production.
- Secure NEFT client credentials and use TLS; never hardcode secrets in source code.

---

## Final Checklist Before Training or Deployment

- [ ] All Java files from Parts 1–3 added to `src/main/java/com/yourorg/camps/...`.
- [ ] `pom.xml` updated with dependencies (springdoc, POI, OpenPDF, WebFlux).
- [ ] `application.properties` updated with file limits and swagger settings.
- [ ] `docker-compose.yml` present and Docker running.
- [ ] Database started and accessible.
- [ ] Build successful: `mvn clean package -DskipTests`.
- [ ] Run application and verify Swagger UI: `http://localhost:8080/swagger-ui.html`.
- [ ] Test file upload/download, report generation, and NEFT simulation endpoints.
- [ ] Add authentication before exposing to external networks.

---

## Appendix: Next Enhancements (suggested)

- Replace DB file storage with S3 (AWS SDK) and store metadata in DB.
- Implement multi-level approval workflow with audit trail.
- Add role-based access control and JWT authentication.
- Add background job to persist scheduled reports to storage and notify stakeholders.
- Replace `NeftHttpClient` skeleton with real bank API integration and secure credentials via vault/secrets manager.

---

## End of CAMPS Guide

This completes the full, ready‑to‑paste `CAMPS_Guide.md` in four parts. Paste Parts 1–4 in order into a single `CAMPS_Guide.md` file, save, and follow the build/run instructions above.

```

---

**All parts delivered.**