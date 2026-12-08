# MyProjectJava

A small Java console application for managing customers and service requests.

## Project structure

- `src/Customer.java` — customer data and phone validation
- `src/Request.java` — service request data and status transitions
- `src/Main.java` — application entry point and demonstration

## Run

Compile the source files:

```bash
javac -d out src/*.java
```

Run the application:

```bash
java -cp out Main
```

Requires a JDK that supports `String.isBlank()` and `String.strip()` (Java 11 or newer).
