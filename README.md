# Bookstore — Spring Boot Coursework

Academic bookstore application with a Java 17 Spring Boot backend, database scripts and a separate app directory.

**Repository:** `bookstore-spring-boot-coursework`  
**Technology:** Java 17, Spring Boot 3.1.2, JPA, MySQL, OpenAPI, Maven Wrapper; separate app submodule  
**Visibility:** Public  

**Project status:** Course project.

## Scope and learning outcomes

- Java 17 Spring Boot API, data validation, JPA and OpenAPI; database scripts and separate frontend submodule pointer.

## Project workflow

Backend API → validation/service → JPA/database → response; separate frontend pointer.

## Repository structure

- [`DTPM/pom.xml`](DTPM/pom.xml)
- [`DTPM/src`](DTPM/src)
- [`DTPM/sql`](DTPM/sql)
- [`App/bookstore`](App/bookstore)

## Getting started

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

Install JDK 17, choose the `DTPM` Maven project, review SQL/configuration, and use its Maven Wrapper in a local test environment. Inspect the separate app's manifest before starting it.

### Backend

```bash
cd DTPM
./mvnw validate
./mvnw test
```

Use `mvnw.cmd` on Windows. After configuring a disposable MySQL database, use the Maven Wrapper's `spring-boot:run` goal. `App/bookstore` is a Git submodule pointer, so confirm its intended remote and permissions before initializing it.

## Maintenance and limitations

The backend includes web, validation, JPA, MySQL, and OpenAPI dependencies. Do not use real customer records.

## Verification checklist

Use disposable DB and reviewed SQL scripts. Run backend tests and verify OpenAPI/API endpoints. App/bookstore is a Git submodule; confirm access before attempting initialization.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
