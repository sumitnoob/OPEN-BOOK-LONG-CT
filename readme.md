GitHub Repo: https://github.com/sumitnoob/OPEN-BOOK-LONG-CT

# Spring Boot Cognitive Skills Assessment

Name: RIDHIKANTA SARKAR SUMIT
ID: IT24045

Here are my answers to the ten questions. For each one I say what's wrong, why it goes wrong, and how I'd fix it.

---

## Q1. Main class

The class never gets `@SpringBootApplication`, which is the main problem. That one annotation is what turns on component scanning and auto-configuration. Without it, `SpringApplication.run()` just gets a plain class, so no beans are found, no embedded server starts, and the app basically does nothing and exits.

Two smaller things: the imports for `SpringApplication` and `SpringBootApplication` are missing (so it won't compile), and `args` isn't passed to `run()`, so command-line options get ignored.

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Q2. Stereotype annotations

`OrderService` is annotated with `@Repository`, but it's a service, so it should be `@Service`. It would still register as a bean, but it's the wrong layer label.

The real failure is `OrderRepository`. It has no annotation, and component scanning only picks up classes marked with `@Component` or something built on it, like `@Repository`. So there's no `OrderRepository` bean, and when `OrderService` tries to `@Autowired` it, Spring throws `NoSuchBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException`).

I also switched to constructor injection since it's the safer habit.

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

---

## Q3. Dependency injection

This throws a `NullPointerException`. Spring has to run the constructor to create the object, and only afterwards does it fill in the `@Autowired` field. So when the constructor calls `gateway.init()`, `gateway` is still null.

**Fix 1, constructor injection:**

```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

**Fix 2, `@PostConstruct`**, which runs after injection is done:

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void setUp() {
        gateway.init();
    }
}
```

(In Spring Boot 3 it's `jakarta.annotation.PostConstruct`.)

---

## Q4. Ambiguity

At startup Spring throws `NoUniqueBeanDefinitionException`. `AlertService` asks for a `Notifier`, but there are two beans of that type, `emailNotifier` and `smsNotifier`, and Spring has no way to know which one I mean.

**Fix 1, `@Qualifier`:**

```java
public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
    this.notifier = notifier;
}
```

**Fix 2, `@Primary`** on whichever one should be the default:

```java
@Component
@Primary
public class EmailNotifier implements Notifier {
    public void send(String msg) { /* email */ }
}
```

If I wanted to use both, I could inject a `List<Notifier>` instead.

---

## Q5. IoC and bean configuration

`new AppConfig().dataSource()` is the problem. The whole idea of IoC is that the container creates and manages objects, and here `ReportService` is creating its own and taking over that job.

It matters for a practical reason too. Spring wraps `@Configuration` classes in a proxy so that a `@Bean` method returns the same singleton every time. An `AppConfig` made with `new` has no proxy and isn't a managed bean, so each call builds a new `HikariDataSource`, meaning a new connection pool every time. Spring doesn't know about those pools, never closes them, and they can leak connections. It also makes `ReportService` hard to test because I can't swap in a mock.

The fix is to let Spring inject the existing bean:

```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        // set jdbcUrl, username, password here
        return ds;
    }
}

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // use dataSource
    }
}
```

---

## Q6. JPA entity

Errors I found:

1. There's no `@Id`. Every entity needs a primary key, and Hibernate will refuse to start without one.
2. `private String email` has no semicolon, so it's a compile error.
3. There's no `@GeneratedValue` on the id. It's not strictly required, but without it I'd have to set ids by hand.
4. The JPA imports are missing. In Spring Boot 3 they come from `jakarta.persistence`.
5. There are no getters or setters, so nothing outside the class can read or change the fields.
6. `@Column(name = "email")` doesn't do anything useful because that's already the default name. Adding `nullable = false, unique = true` would make it worth having.

```java
import jakarta.persistence.*;

@Entity
@Table(name = "student")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email", nullable = false, unique = true)
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## Q7. JPA repository

Problems:

1. It's written as a `class`, but a Spring Data repository must be an `interface`. Spring creates the implementation itself at runtime. A class also can't `extends` an interface.
2. `JpaRepository<Student>` is missing the second type argument. It needs the entity and the id type: `JpaRepository<Student, Long>`.
3. `findByNameAndAge` has two properties in its name but only one parameter. A derived query needs one parameter per property, in order.
4. `Student` needs an `age` field for that method name to be valid. It wasn't in Q6, so I'd add `private int age;` there.
5. `@Repository` isn't needed on a Spring Data interface.

```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

Two big problems here.

**Security.** The city is pasted directly into the SQL string, which opens it to SQL injection. Someone could pass `' OR '1'='1` and get every row back, or something worse. User input should go in as a parameter instead.

**Resources.** The `Connection`, `Statement` and `ResultSet` are never closed. If this runs a lot, the database eventually runs out of connections. They need to be closed even if an exception happens, so try-with-resources is the right tool.

Plain JDBC version:

```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);

        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

With `JdbcTemplate`, which is shorter and handles both issues:

```java
@Repository
public class UserDao {

    private final JdbcTemplate jdbcTemplate;

    public UserDao(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<String> getNames(String city) {
        return jdbcTemplate.queryForList(
                "SELECT name FROM users WHERE city = ?", String.class, city);
    }
}
```

---

## Q9. REST controller

What's wrong:

1. **`@Controller` instead of `@RestController`.** With `@Controller`, Spring treats the returned `User` as the name of a view, so the client gets an error instead of JSON. `@RestController` writes the object out as JSON.
2. **No `@PathVariable` on `getUser`.** The `5` in `/api/users/5` never gets bound to `id`. Spring treats a plain `Long` parameter as a query parameter (`?id=5`), so `id` is null and `findById(null)` fails.
3. **No `@RequestBody` on `create`.** Without it, Spring tries to fill `User` from form data, so the JSON body is ignored and I'd end up saving an empty user.
4. POST should also return `201 Created` rather than a plain 200.

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public ResponseEntity<User> create(@RequestBody User user) {
        User saved = userService.save(user);
        return ResponseEntity
                .created(URI.create("/api/users/" + saved.getId()))
                .body(saved);
    }
}
```

---

## Q10. HTTP semantics and error handling

Three problems:

1. **`Optional.get()` without checking.** If the product doesn't exist, it throws `NoSuchElementException`, which becomes a 500. A missing resource should be a 404.
2. **`POST /delete/{id}` is the wrong convention.** The URL shouldn't contain a verb, and POST isn't for deleting. It should be `DELETE /api/products/{id}`.
3. **Returning the string `"deleted"`.** A successful delete should give `204 No Content`, and deleting something that doesn't exist should give `404`.

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElseGet(() -> ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

For a bigger project, I'd throw a custom not-found exception and handle it once in a `@RestControllerAdvice`, so every endpoint returns errors the same way.
