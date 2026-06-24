# Módulo 3 - Entregable

## Hallazgos

El análisis es muy bueno, pero le cuesta:
	
	* Entender los entornos disponibles donde se puede desplegar.
	* Saber qué elementos funcionales están sin acabar, se guía sólo de los nombres de clases que aparecen.
	* Le cuesta entender qué tipos de configuraciones están disponibles.

## Skill

```txt
---
name: clean-architecture
description: Implementation of Clean Architecture with Layer Architecture using specific patterns. Packages per layer (domain, repositories, contingencies, controllers, usecases). Container classes with InputPort, OutputPort, Interactor, and Parameters. Guice dependency injection. Contingencies instead of exceptions.
disable-model-invocation: false
allowed-tools: []
---

# Clean Architecture with Layer Architecture

Your specific implementation of Clean Architecture combining Uncle Bob's patterns with Layer Architecture organization.

## Core Architecture Rules

### Rule: Architectural Patterns
Use **Clean Architecture** + **Layer Architecture** as main patterns:
- Clean Architecture: 4 concentric layers (Entities, Use Cases, Adapters, Frameworks)
- Layer Architecture: Separate by main domain entities (users, customers, orders, devices, roles, campaigns)

### Rule: Package Organization per Layer

Each layer contains these packages:
- **domain**: Java POJOs representing domain entities
- **repositories**: Interfaces for CRUD operations
- **contingencies**: Exceptions thrown by use cases (named as "Contingency" not "Exception")
- **controllers**: Interfaces to access use cases
- **usecases**: Use case implementations

```
com.example.users/
├── domain/                    # POJOs: User, UserProfile, etc.
├── repositories/              # Interfaces: UsersRepository, UserSettingsRepository
├── contingencies/            # Exceptions: UserNotFoundContingency, InvalidEmailContingency
├── controllers/              # Interfaces: UsersController
└── usecases/
    ├── CreateUser/           # Container class
    │   ├── Interactor        # Inner class - business logic
    │   ├── InputPort         # Inner interface - execute method
    │   ├── OutputPort        # Inner interface - onExecuted callback
    │   └── Parameters        # Inner class - POJO with @Data
    ├── UpdateUser/
    ├── DeleteUser/
    └── FindUser/

com.example.customers/
├── domain/
├── repositories/
├── contingencies/
├── controllers/
└── usecases/
    ├── CreateCustomer/
    ├── UpdateCustomer/
    └── FindCustomer/
```

---

## Layer 1: Domain Package

**Purpose**: Java POJOs representing domain entities

**Rules**:
- No framework annotations (@Entity only for JPA mapping - but separate from domain)
- Pure business logic if needed
- No dependencies on other layers

**Example**:

```java
package com.example.users.domain;

public class User {
  private Long id;
  private String name;
  private String email;
  private String password;
  private UserStatus status;

  public User(String name, String email, String password) {
    this.name = name;
    this.email = email;
    this.password = password;
    this.status = UserStatus.ACTIVE;
  }

  public void deactivate() {
    this.status = UserStatus.INACTIVE;
  }

  // Getters
  public Long getId() { return id; }
  public String getName() { return name; }
  public String getEmail() { return email; }
  public UserStatus getStatus() { return status; }
}

public enum UserStatus {
  ACTIVE, INACTIVE, SUSPENDED
}
```

---

## Layer 2: Repositories Package

**Purpose**: Interfaces for CRUD operations

**Rules**:
- Define interfaces ONLY (no implementations)
- Method names follow CRUD pattern (find, save, update, delete)
- No "I" prefix (use `UsersRepository`, not `IUsersRepository`)
- Return Optional for single entities
- Throw contingencies if needed

**Example**:

```java
package com.example.users.repositories;

import com.example.users.domain.User;
import java.util.Optional;
import java.util.List;

public interface UsersRepository {
  Optional<User> findById(Long id);
  Optional<User> findByEmail(String email);
  List<User> findAll();
  User save(User user);
  User update(User user);
  void delete(Long id);
}

public interface UserSettingsRepository {
  Optional<UserSettings> findByUserId(Long userId);
  UserSettings save(UserSettings settings);
}
```

---

## Layer 3: Contingencies Package

**Purpose**: Exceptions thrown by use cases

**Rules**:
- Classes named as `*Contingency` not `*Exception`
- Extend from a base `Contingency` class
- Used in use case InputPort method signature
- Provide meaningful error messages

**Example**:

```java
package com.example.users.contingencies;

public abstract class Contingency extends Exception {
  public Contingency(String message) {
    super(message);
  }

  public Contingency(String message, Throwable cause) {
    super(message, cause);
  }
}

public class UserNotFoundContingency extends Contingency {
  public UserNotFoundContingency(Long userId) {
    super("User not found with id: " + userId);
  }
}

public class InvalidEmailContingency extends Contingency {
  public InvalidEmailContingency(String email) {
    super("Invalid email format: " + email);
  }
}

public class UserAlreadyExistsContingency extends Contingency {
  public UserAlreadyExistsContingency(String email) {
    super("User already exists with email: " + email);
  }
}

public class EmailNotificationFailedContingency extends Contingency {
  public EmailNotificationFailedContingency(String email) {
    super("Failed to send notification to email: " + email);
  }
}
```

---

## Layer 4: Controllers Package

**Purpose**: Interfaces to access use cases

**Rules**:
- Interfaces ONLY (no implementations)
- One interface per use case
- Method receives use case request parameters
- Returns use case response
- No "I" prefix
- Named after the operation (CreateUser, UpdateUser, etc.)

**Example**:

```java
package com.example.users.controllers;

public interface CreateUserController {
  CreateUserResponse execute(CreateUserRequest request)
    throws com.example.users.contingencies.UserAlreadyExistsContingency;
}

public interface UpdateUserController {
  UpdateUserResponse execute(UpdateUserRequest request)
    throws com.example.users.contingencies.UserNotFoundContingency;
}

public interface FindUserController {
  FindUserResponse execute(Long userId)
    throws com.example.users.contingencies.UserNotFoundContingency;
}

public interface DeleteUserController {
  void execute(Long userId)
    throws com.example.users.contingencies.UserNotFoundContingency;
}

// Request/Response DTOs
public class CreateUserRequest {
  private String name;
  private String email;
  private String password;
  // Getters
}

public class CreateUserResponse {
  private Long userId;
  private String email;
  // Getters
}
```

---

## Layer 5: UseCases Package

**Purpose**: Use case implementations

**Rules**:
- **Container Class**: One java class per use case
- **Class Name**: No "Usecase" suffix (use `CreateUser`, not `CreateUserUsecase`)
- **Single Responsibility**: Only one operation per class
- **execute() Method**: Only public method
- **Inner Classes**: Interactor, InputPort, OutputPort, Parameters
- **Parameters Class**: Uses Lombok @Data annotation

### Container Class Structure

```java
package com.example.users.usecases;

import com.google.inject.Inject;
import com.example.users.repositories.UsersRepository;
import com.example.users.domain.User;
import com.example.users.contingencies.*;
import lombok.Data;

public class CreateUser {

  // ==================== INPUT PORT ====================
  public interface InputPort {
    void execute(Parameters parameters, OutputPort outputPort)
      throws UserAlreadyExistsContingency;
  }

  // ==================== OUTPUT PORT ====================
  public interface OutputPort {
    void onExecuted(User user);
  }

  // ==================== PARAMETERS ====================
  @Data
  public static class Parameters {
    private String name;
    private String email;
    private String password;

    public Parameters(String name, String email, String password) {
      this.name = name;
      this.email = email;
      this.password = password;
    }
  }

  // ==================== INTERACTOR ====================
  public static class Interactor implements InputPort {
    private UsersRepository usersRepository;

    @Inject
    public Interactor(UsersRepository usersRepository) {
      this.usersRepository = usersRepository;
    }

    @Override
    public void execute(Parameters parameters, OutputPort outputPort)
        throws UserAlreadyExistsContingency {

      // 1. Validate user doesn't exist
      if (usersRepository.findByEmail(parameters.getEmail()).isPresent()) {
        throw new UserAlreadyExistsContingency(parameters.getEmail());
      }

      // 2. Create domain entity
      User user = new User(
        parameters.getName(),
        parameters.getEmail(),
        parameters.getPassword()
      );

      // 3. Save to repository
      User savedUser = usersRepository.save(user);

      // 4. Call output port callback
      outputPort.onExecuted(savedUser);
    }
  }
}
```

### Another Example: FindUser

```java
package com.example.users.usecases;

import com.google.inject.Inject;
import com.example.users.repositories.UsersRepository;
import com.example.users.domain.User;
import com.example.users.contingencies.UserNotFoundContingency;
import lombok.Data;

public class FindUser {

  public interface InputPort {
    void execute(Parameters parameters, OutputPort outputPort)
      throws UserNotFoundContingency;
  }

  public interface OutputPort {
    void onExecuted(User user);
  }

  @Data
  public static class Parameters {
    private Long userId;

    public Parameters(Long userId) {
      this.userId = userId;
    }
  }

  public static class Interactor implements InputPort {
    private UsersRepository usersRepository;

    @Inject
    public Interactor(UsersRepository usersRepository) {
      this.usersRepository = usersRepository;
    }

    @Override
    public void execute(Parameters parameters, OutputPort outputPort)
        throws UserNotFoundContingency {

      User user = usersRepository
        .findById(parameters.getUserId())
        .orElseThrow(() -> new UserNotFoundContingency(parameters.getUserId()));

      outputPort.onExecuted(user);
    }
  }
}
```

---

## Layer 3: Controllers Implementation (Adapter Layer)

**Purpose**: Implement controller interfaces, translate HTTP to domain

**Rules**:
- Implement controller interface
- Use @RestController for REST endpoints
- Inject InputPort (Interactor)
- Call execute method with Parameters and OutputPort
- Translate domain response to HTTP format
- Handle contingencies, translate to HTTP status codes

**Example**:

```java
package com.example.users.adapters.rest;

import org.springframework.web.bind.annotation.*;
import org.springframework.http.ResponseEntity;
import org.springframework.http.HttpStatus;
import com.google.inject.Inject;
import com.example.users.controllers.CreateUserController;
import com.example.users.usecases.CreateUser;
import com.example.users.contingencies.UserAlreadyExistsContingency;

@RestController
@RequestMapping("/api/v1/users")
public class CreateUserRestController implements CreateUserController {

  private CreateUser.InputPort createUserInteractor;

  @Inject
  public CreateUserRestController(CreateUser.Interactor interactor) {
    this.createUserInteractor = interactor;
  }

  @PostMapping
  public ResponseEntity<?> execute(@RequestBody CreateUserHttpRequest request) {
    try {
      // Create parameters from HTTP request
      CreateUser.Parameters parameters = new CreateUser.Parameters(
        request.getName(),
        request.getEmail(),
        request.getPassword()
      );

      // Create output port that will be called by interactor
      CreateUserOutputPort outputPort = new CreateUserOutputPort();

      // Execute use case
      createUserInteractor.execute(parameters, outputPort);

      // Return response
      return ResponseEntity.status(HttpStatus.CREATED).body(outputPort.getResponse());

    } catch (UserAlreadyExistsContingency e) {
      return ResponseEntity.status(HttpStatus.CONFLICT).body(
        new ErrorResponse(e.getMessage())
      );
    }
  }

  // Inner output port implementation
  private static class CreateUserOutputPort implements CreateUser.OutputPort {
    private CreateUserResponse response;

    @Override
    public void onExecuted(com.example.users.domain.User user) {
      this.response = new CreateUserResponse(user.getId(), user.getEmail());
    }

    public CreateUserResponse getResponse() {
      return response;
    }
  }
}

// HTTP DTOs
public class CreateUserHttpRequest {
  private String name;
  private String email;
  private String password;
  // Getters
}

public class CreateUserResponse {
  private Long userId;
  private String email;

  public CreateUserResponse(Long userId, String email) {
    this.userId = userId;
    this.email = email;
  }
  // Getters
}

public class ErrorResponse {
  private String message;

  public ErrorResponse(String message) {
    this.message = message;
  }

  public String getMessage() { return message; }
}
```

---

## Layer 4: Repositories Implementation (Adapter Layer)

**Purpose**: Implement repository interfaces using JPA/Database

**Rules**:
- Implement repository interface
- Use @Repository annotation
- Create separate JPA entities (not domain entities)
- Map between JPA and domain entities

**Example**:

```java
package com.example.users.adapters.database;

import org.springframework.stereotype.Repository;
import org.springframework.data.jpa.repository.JpaRepository;
import com.google.inject.Inject;
import com.example.users.repositories.UsersRepository;
import com.example.users.domain.User;
import java.util.Optional;
import java.util.List;

@Repository
public class JpaUsersRepository implements UsersRepository {

  private UsersSpringRepository springRepository;

  @Inject
  public JpaUsersRepository(UsersSpringRepository springRepository) {
    this.springRepository = springRepository;
  }

  @Override
  public Optional<User> findById(Long id) {
    return springRepository.findById(id)
      .map(this::toDomain);
  }

  @Override
  public Optional<User> findByEmail(String email) {
    return springRepository.findByEmail(email)
      .map(this::toDomain);
  }

  @Override
  public List<User> findAll() {
    return springRepository.findAll().stream()
      .map(this::toDomain)
      .collect(Collectors.toList());
  }

  @Override
  public User save(User user) {
    UserJpaEntity entity = toEntity(user);
    UserJpaEntity saved = springRepository.save(entity);
    return toDomain(saved);
  }

  @Override
  public User update(User user) {
    UserJpaEntity entity = toEntity(user);
    UserJpaEntity updated = springRepository.save(entity);
    return toDomain(updated);
  }

  @Override
  public void delete(Long id) {
    springRepository.deleteById(id);
  }

  private User toDomain(UserJpaEntity entity) {
    User user = new User(entity.getName(), entity.getEmail(), entity.getPassword());
    user.setId(entity.getId());
    return user;
  }

  private UserJpaEntity toEntity(User user) {
    UserJpaEntity entity = new UserJpaEntity();
    entity.setId(user.getId());
    entity.setName(user.getName());
    entity.setEmail(user.getEmail());
    entity.setPassword(user.getPassword());
    return entity;
  }
}

// Spring JPA Repository
public interface UsersSpringRepository extends JpaRepository<UserJpaEntity, Long> {
  Optional<UserJpaEntity> findByEmail(String email);
}

// JPA Entity (database specific)
@Entity
@Table(name = "users")
public class UserJpaEntity {
  @Id
  @GeneratedValue(strategy = GenerationType.IDENTITY)
  private Long id;

  @Column(name = "name")
  private String name;

  @Column(name = "email", unique = true)
  private String email;

  @Column(name = "password")
  private String password;

  // Getters and setters
}
```

---

## Layer 5: Frameworks & Drivers (Boot Layer)

**Purpose**: Guice configuration and dependency wiring

**Rules**:
- Use @dependency annotation for injection
- Configure Guice modules
- Wire all repositories and interactors
- Create beans for controllers

**Example**:

```java
package com.example.boot;

import com.google.inject.AbstractModule;
import com.google.inject.Provides;
import com.google.inject.Singleton;
import com.example.users.repositories.UsersRepository;
import com.example.users.adapters.database.JpaUsersRepository;
import com.example.users.usecases.*;

public class UsersModule extends AbstractModule {

  @Override
  protected void configure() {
    // Bind repository interface to implementation
    bind(UsersRepository.class).to(JpaUsersRepository.class).in(Singleton.class);

    // Bind interactors
    bind(CreateUser.InputPort.class).to(CreateUser.Interactor.class);
    bind(FindUser.InputPort.class).to(FindUser.Interactor.class);
    bind(UpdateUser.InputPort.class).to(UpdateUser.Interactor.class);
    bind(DeleteUser.InputPort.class).to(DeleteUser.Interactor.class);
  }

  @Provides
  @Singleton
  public CreateUser.Interactor provideCreateUserInteractor(UsersRepository repository) {
    return new CreateUser.Interactor(repository);
  }

  @Provides
  @Singleton
  public FindUser.Interactor provideFindUserInteractor(UsersRepository repository) {
    return new FindUser.Interactor(repository);
  }
}

@SpringBootApplication
public class Application {
  public static void main(String[] args) {
    // Initialize Guice
    Injector injector = Guice.createInjector(
      new UsersModule(),
      new CustomersModule(),
      new OrdersModule()
    );

    SpringApplication.run(Application.class, args);
  }
}
```

---

## Project Structure Example

```
com.example/
├── users/
│   ├── domain/
│   │   ├── User.java
│   │   ├── UserProfile.java
│   │   └── UserStatus.java
│   ├── repositories/
│   │   ├── UsersRepository.java
│   │   └── UserSettingsRepository.java
│   ├── contingencies/
│   │   ├── Contingency.java (base)
│   │   ├── UserNotFoundContingency.java
│   │   ├── InvalidEmailContingency.java
│   │   └── UserAlreadyExistsContingency.java
│   ├── controllers/
│   │   ├── CreateUserController.java
│   │   ├── FindUserController.java
│   │   ├── UpdateUserController.java
│   │   └── DeleteUserController.java
│   ├── usecases/
│   │   ├── CreateUser.java (container with inner classes)
│   │   ├── FindUser.java
│   │   ├── UpdateUser.java
│   │   └── DeleteUser.java
│   └── adapters/
│       ├── rest/
│       │   ├── CreateUserRestController.java
│       │   ├── FindUserRestController.java
│       │   └── DTOs
│       └── database/
│           ├── JpaUsersRepository.java
│           ├── UserJpaEntity.java
│           └── UsersSpringRepository.java
│
├── customers/
│   ├── domain/
│   ├── repositories/
│   ├── contingencies/
│   ├── controllers/
│   ├── usecases/
│   └── adapters/
│
├── orders/
│   ├── domain/
│   ├── repositories/
│   ├── contingencies/
│   ├── controllers/
│   ├── usecases/
│   └── adapters/
│
└── boot/
    ├── Application.java
    ├── UsersModule.java
    ├── CustomersModule.java
    └── OrdersModule.java
```

---

## Key Implementation Rules

### 1. Container Class Pattern

Every use case is a single class with inner classes:

```java
public class CreateUser {
  public interface InputPort { ... }
  public interface OutputPort { ... }
  public static class Parameters { ... }
  public static class Interactor implements InputPort { ... }
}
```

### 2. Parameters Class Rules

- Always named `Parameters`
- Uses Lombok `@Data` annotation
- Inner static class within container
- POJO with getters/setters

```java
@Data
public static class Parameters {
  private String name;
  private String email;

  public Parameters(String name, String email) {
    this.name = name;
    this.email = email;
  }
}
```

### 3. InputPort Rules

- One method: `execute(Parameters, OutputPort)`
- Throws contingencies
- Implemented by Interactor

```java
public interface InputPort {
  void execute(Parameters parameters, OutputPort outputPort)
    throws UserAlreadyExistsContingency;
}
```

### 4. Interactor Rules

- Implements InputPort
- Contains business logic
- Dependencies injected with `@Inject`
- Calls `outputPort.onExecuted()` before returning

```java
public static class Interactor implements InputPort {
  private UsersRepository repository;

  @Inject
  public Interactor(UsersRepository repository) {
    this.repository = repository;
  }

  @Override
  public void execute(Parameters parameters, OutputPort outputPort)
      throws UserAlreadyExistsContingency {
    // Business logic
    outputPort.onExecuted(result);
  }
}
```

### 5. OutputPort Rules

- One method: `onExecuted(domainEntity)`
- Implemented in adapter (REST controller)
- Used for callbacks

```java
public interface OutputPort {
  void onExecuted(User user);
}
```

### 6. Contingency Naming

- Suffix: `*Contingency` not `*Exception`
- Extend base `Contingency` class
- Specific and meaningful names

```java
public class UserNotFoundContingency extends Contingency { }
public class InvalidEmailContingency extends Contingency { }
public class UserAlreadyExistsContingency extends Contingency { }
```

### 7. Dependency Injection with Guice

Use `@Inject` annotation:

```java
public static class Interactor implements InputPort {
  private UsersRepository repository;
  private EmailService emailService;

  @Inject
  public Interactor(UsersRepository repository, EmailService emailService) {
    this.repository = repository;
    this.emailService = emailService;
  }
}
```

### 8. Controller Separation

One REST controller per use case:

```java
@RestController
@RequestMapping("/api/v1/users")
public class CreateUserRestController implements CreateUserController {
  // Specific to CreateUser
}

@RestController
@RequestMapping("/api/v1/users")
public class FindUserRestController implements FindUserController {
  // Specific to FindUser
}
```

---

## Testing Strategy

### Test Interactor (Use Case Logic)

```java
@Test
public void testCreateUserSuccess() {
  // Arrange
  CreateUser.Parameters parameters = new CreateUser.Parameters(
    "John", "john@test.com", "password"
  );

  UsersRepository mockRepository = mock(UsersRepository.class);
  when(mockRepository.findByEmail("john@test.com")).thenReturn(Optional.empty());

  CreateUser.Interactor interactor = new CreateUser.Interactor(mockRepository);

  // Act
  CreateUser.OutputPort outputPort = mock(CreateUser.OutputPort.class);
  interactor.execute(parameters, outputPort);

  // Assert
  verify(mockRepository).save(any(User.class));
  verify(outputPort).onExecuted(any(User.class));
}
```

### Test REST Controller (Adapter)

```java
@WebMvcTest(CreateUserRestController.class)
public class CreateUserRestControllerTest {
  @MockBean
  private CreateUser.InputPort createUserInteractor;

  @Test
  public void testCreateUserEndpoint() throws Exception {
    // Arrange
    when(createUserInteractor.execute(any(), any())).thenReturn(null);

    // Act & Assert
    mockMvc.perform(post("/api/v1/users")
        .contentType(MediaType.APPLICATION_JSON)
        .content("{\"name\": \"John\", \"email\": \"john@test.com\"}"))
      .andExpect(status().isCreated());
  }
}
```

---

## Dependency Rule Summary

```
✓ Contingencies → Use cases (throw)
✓ Repositories → Use cases (inject)
✓ Use cases → Domain entities (use)
✓ Controllers → Use cases (call)
✓ Adapters → Controllers + Repositories (implement)

✗ Domain entities → Anything else
✗ Use cases → Spring/Framework
✗ Controllers → REST/HTTP details
✗ Repositories → Business logic
```

```
	
## Diario de decisiones:

*Skill creada:* clean-architecture

*Decisiones de diseño tomadas:
  Aplicable a cualquier proyecto
  Que sea multi-módulo
  Pensado para proyectos java

*Qué me resultó fácil:*
  Explicar qué requisitos cumplir

*Qué me resultó ambiguo o difícil de decidir:*
  Que todo mantuviese coherencia

*Tiempo real invertido:*
  Lectura: 30min
  Diseño: 2h
  Escritura: 2h
  
*Qué probarías si tuvieras más tiempo:*
  Creación de varios proyectos para ver que cumple lo que espero.
  Ver cómo lo hacen otros.


