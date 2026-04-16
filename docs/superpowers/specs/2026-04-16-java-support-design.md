# Java Support Design Spec for CodeFlow

## Overview

Add comprehensive Java support (Java 8-25) to CodeFlow using tree-sitter WASM for AST-based parsing, bringing Java to the same quality level as JS/TS (Babel+Acorn) and Python (tree-sitter).

**Scope:** Parser extraction, call detection, security scanning, pattern detection, layer detection, dead code filtering, and syntax highlighting.

**Approach:** tree-sitter WASM (`tree-sitter-java.wasm`) loaded async from CDN.

**Key divergence from Python:** Python uses tree-sitter only for `findCalls()` (extraction is regex-based). Java will use tree-sitter for **both** `extract()` and `findCalls()`, making it the first language with full AST-based support in both phases. This is justified because Java's syntax (generics, annotations, modifiers) makes regex-based extraction unreliable.

---

## 1. tree-sitter Java Parser Integration

### 1.1 Loading (in `initTreeSitter()`)

Load `tree-sitter-java.wasm` in parallel with the existing Python WASM, from the same CDN:

```
CDN: https://cdn.jsdelivr.net/npm/tree-sitter-wasms@0.1.13/out/tree-sitter-java.wasm
```

**Architecture:** Create a second `new TreeSitter()` parser instance for Java. `TreeSitter.init()` is already called once before the Python parser is created — it is idempotent, so the Java parser creation just calls `new TreeSitter()` and `parser.setLanguage(Java)` without re-initializing.

Store as `Parser._tsJavaParser` (separate from `Parser._tsParser` for Python). Both parsers are independent and can be used without switching languages.

**WASM verification:** Before implementation, verify that `tree-sitter-java.wasm` exists at `tree-sitter-wasms@0.1.13` and supports Java 17+ constructs (sealed classes, records, pattern matching). If the bundled grammar is outdated, use a newer version of `tree-sitter-wasms` or load the WASM from the `tree-sitter-java` npm package directly.

The loading is async and happens during `finishAnalysis()` Phase 1. If loading fails, fall back to existing regex in `extractOtherLanguages()`.

### 1.2 File Detection

Add `isJava` detection in `extract()` and `findCalls()`:

```javascript
var isJava = ext.endsWith('.java');
```

This goes as a new branch before the `else` (other languages) fallback, after Python.

### 1.3 Function/Entity Extraction (`extract()`)

Walk the tree-sitter AST and extract the following node types:

| tree-sitter node type | Extracted as | `type` field | Notes |
|---|---|---|---|
| `class_declaration` | Entity | `class` | Track modifiers: `abstract`, `final`, `sealed`, `non-sealed` |
| `interface_declaration` | Entity | `interface` | Including `sealed interface` |
| `enum_declaration` | Entity | `enum` | Including enums with methods in `enum_body` |
| `record_declaration` | Entity | `record` | Java 16+ |
| `annotation_type_declaration` | Entity | `annotation_type` | Custom annotations (`@interface`). Elements inside (`annotation_type_element_declaration`) are NOT extracted — they are annotation attributes, not callable methods |
| `module_declaration` | Entity | `module` | `module-info.java` (Java 9+) |
| `method_declaration` | Function | `method`, `static_method`, `abstract_method`, `default_method` | `default` methods in interfaces are detected via `default` modifier on a `method_declaration` node (not a separate node type) |
| `constructor_declaration` | Function | `constructor` | Regular constructors |
| `compact_constructor_declaration` | Function | `compact_constructor` | Record compact constructors (Java 16+) |
| `static_initializer` | Function | `static_initializer` | `static { ... }` blocks |
| `lambda_expression` | (Not extracted) | -- | Too granular; tracked for call detection only |

### 1.4 Metadata Extracted Per Entity

For each extracted function/entity:

- **`name`**: `ClassName.methodName` for methods (like Python does with classes), plain name for top-level types
- **`isExported`**: `true` if `public` modifier present. Package-private (no modifier) is NOT considered exported, consistent with how JS `export` works — only explicit public API.
- **`isClassMethod`**: `true` if the entity is a method inside a class/interface/enum body (consistent with existing codebase semantics at line 2539 where `isClassMethod` means "called via instance"). **NOT** used for `static` — staticness is tracked via the `type` field (`static_method`).
- **`isTopLevel`**: `true` if directly under `program` node (not nested)
- **`decorators`**: list of annotation names (e.g., `["Override", "GetMapping"]`). Uses the `decorators` field name for **compatibility with existing dead code filter** which checks `stats.decorators` (line 2543). This is the same field Python uses for `@decorator` names.
- **`type`**: one of the types listed in the table above
- **`className`**: parent class/interface name for methods
- **`modifiers`**: list of modifiers (e.g., `["public", "static", "final"]`)

### 1.5 How AST Walking Works

```
Parse Java source with tree-sitter
    -> Walk root node children
    -> For each class_declaration/interface_declaration/enum_declaration/record_declaration:
        -> Extract entity with modifiers and annotations
        -> Walk class_body children:
            -> For each method_declaration: extract method with modifiers and annotations
            -> For each constructor_declaration: extract constructor
            -> For each compact_constructor_declaration: extract compact constructor
            -> For each static_initializer: extract as static_initializer
            -> For nested types: recurse
    -> For module_declaration: extract module info
```

Annotations are found by checking `modifiers` children for `marker_annotation` and `annotation` node types.

### 1.6 Parse Tree Caching

To avoid parsing the same file twice (once in `extract()`, once in `findCalls()`), the `extract()` function caches the parsed calls during the AST walk. During the entity extraction walk, also count `method_invocation`, `object_creation_expression`, and `identifier` references. Store the call counts in a cache keyed by file path (`Parser._javaCallCache`). When `findCalls()` processes a Java file, check the cache first.

After all files are processed, clear the cache. Always call `tree.delete()` after parsing to free WASM memory (consistent with Python at line 1593).

### 1.7 Java 21+ Language Constructs

The following modern Java constructs are handled:

| Construct | Java Version | Handling |
|---|---|---|
| Switch expressions | 14+ | Identifiers inside `switch_expression` are tracked for call detection |
| Pattern matching `instanceof` | 16+ | Pattern variables (`if (obj instanceof String s)`) — `s` is excluded from call detection as a binding |
| Record patterns | 21+ | `case Point(int x, int y)` — component names excluded from call detection |
| Unnamed patterns/variables | 22+ | `_` identifiers excluded from call detection (not a function name) |
| Implicitly declared classes | 21+ preview | `void main()` (without `String[] args`, without class) — still skipped in dead code |
| `when` guards | 21+ | Identifiers inside `when` clauses ARE tracked as references (calls) |

---

## 2. Call Detection (`findCalls()`)

### 2.1 AST-Based Detection

Add `isJava` branch in `findCalls()`. First check `Parser._javaCallCache` for cached results from `extract()`. If cache miss (e.g., tree-sitter wasn't available during extract), parse with `Parser._tsJavaParser`.

**Count as calls:**
- `method_invocation` nodes where the method name matches a known function
- `object_creation_expression` (`new ClassName(...)`) matching known class/record names
- `identifier` nodes referencing known function names that are NOT definitions
- Identifiers inside `when` guard clauses

**Exclude (not calls):**
- Identifiers in `import_declaration` nodes
- Identifiers in `annotation` / `marker_annotation` nodes (handled separately in dead code)
- Identifiers in type positions (`type_identifier` nodes — e.g., `List<MyClass>`)
- Identifiers that are the `name` field of a declaration (method name being defined)
- Identifiers in `package_declaration`
- Identifiers inside `formal_parameter` type positions
- Pattern variable bindings in `instanceof` and `switch` patterns
- Unnamed pattern `_` identifiers

Always call `tree.delete()` after parsing.

### 2.2 Fallback

If tree-sitter is not loaded, fall through to the existing generic regex fallback (lines 1759-1807).

---

## 3. Security Scanning (`detectSecurity()`)

Add `isJavaFile` block after the existing Python block (line 901-945), following the same pattern. All security checks are regex-based and work independently of tree-sitter.

### 3.1 High Severity

| ID | Vulnerability | Detection Pattern |
|---|---|---|
| S1 | Unsafe Deserialization | `ObjectInputStream` + `readObject()` or `readUnshared()` |
| S2 | JNDI Injection | `InitialContext.lookup(` or `ctx.lookup(` with string concatenation |
| S3 | XXE (XML External Entity) | File contains `DocumentBuilderFactory` or `SAXParserFactory` or `XMLInputFactory` AND does NOT contain `DISALLOW_DOCTYPE_DECL` or `EXTERNAL_GENERAL_ENTITIES` (file-level check, not proximity) |
| S4 | SQL Injection (JDBC) | `Statement.execute` or `Statement.executeQuery` or `Statement.executeUpdate` with `+` string concatenation on same line (not `PreparedStatement`) |
| S5 | Command Injection | `Runtime.getRuntime().exec(` or `new ProcessBuilder(` with `+` string concatenation |
| S6 | Path Traversal | `new File(` or `Paths.get(` with string concatenation from variables (not literal strings) |
| S7 | Native Query Injection | `@Query` annotation containing `+` string concatenation instead of `:param` or `?1` |
| S8 | SSRF | `new URL(` or `RestTemplate` or `WebClient` with string concatenation in URL parameter |

### 3.2 Medium Severity

| ID | Vulnerability | Detection Pattern |
|---|---|---|
| S9 | Insecure Random | `new Random()` or `java.util.Random` (should use `SecureRandom`). Skip test files. |
| S10 | Weak Cryptography | `"DES"`, `"DESede"`, `"MD5"`, `"SHA-1"`, `"ECB"`, `"Blowfish"` as string literals in `Cipher.getInstance`, `MessageDigest.getInstance`, or similar crypto API calls |
| S11 | Insecure SSL | `TrustAllCertificates`, `ALLOW_ALL_HOSTNAME_VERIFIER`, `setHostnameVerifier`, or `X509TrustManager` with empty `checkServerTrusted` |
| S12 | Open CORS | `@CrossOrigin("*")` or `allowedOrigins("*")` or `allowedOriginPatterns("*")` |
| S13 | Log Injection | `logger\.(info\|warn\|error\|debug)\(.*\+` (string concatenation in log calls — should use parameterized `{}` placeholders) |
| S14 | Insecure Cookie | `setSecure(false)` or cookie creation without `setHttpOnly(true)` |
| S15 | Reflection with User Input | `Class.forName(` with string concatenation (not literal class name). Standalone `Method.invoke()` is NOT flagged — it's legitimate framework usage. |

### 3.3 Low Severity

| ID | Vulnerability | Detection Pattern |
|---|---|---|
| S16 | System.out in Production | `System.out.println`, `System.err.println`, `e.printStackTrace()` (skip test files) |
| S17 | Empty Catch Block | `catch\s*\([^)]+\)\s*\{\s*\}` (catch with empty body) |
| S18 | TODO/FIXME | Already handled by generic detection (line 897) |

---

## 4. Pattern Detection (`detectPatterns()`)

Add Java-specific patterns after the existing generic patterns.

### 4.1 Design Patterns (severity: info)

| Pattern | Detection Logic |
|---|---|
| **Singleton** | Existing `getInstance` detection + enhance: `private` constructor + `private static` field of same type |
| **Builder** | Class name ends with `Builder` OR inner class named `Builder` + method returning `this` + `build()` method |
| **Factory Method** | `static` method returning interface/abstract type, or methods named `create*`, `of`, `valueOf`, `newInstance`, `getInstance` |
| **Dependency Injection** | Files containing `@Autowired`, `@Inject`, `@Value`, or constructor with injected dependencies |
| **Spring Controller** | `@RestController`, `@Controller` + `@RequestMapping`/`@GetMapping`/`@PostMapping`/`@PutMapping`/`@DeleteMapping`/`@PatchMapping` |
| **Spring Service Layer** | `@Service`, `@Component`, `@Repository`, `@Configuration` |
| **Observer/Event** | `implements.*Listener`, `@EventListener`, `@KafkaListener`, `ApplicationListener` |
| **Immutable/Value Object** | `record` declarations OR class with all `final` fields + no setters |
| **Module System** | `module-info.java` with `exports`, `requires`, `provides`, `opens`, `uses` |
| **Transaction Management** | `@Transactional`, `TransactionTemplate`, `PlatformTransactionManager` |

**Removed from original design:** Strategy and Template Method patterns — these require cross-file analysis (mapping interface-to-implementors, tracing abstract-to-concrete calls) which is significantly more complex than the per-file regex approach used by existing patterns. Can be added in a future iteration if we build an interface-implementor index.

### 4.2 Persistence Patterns (severity: info)

| Pattern | Detection Logic |
|---|---|
| **Spring Data Repository** | `extends JpaRepository`, `extends CrudRepository`, `extends PagingAndSortingRepository`, `extends ReactiveCrudRepository`, `@Repository` |
| **DAO Pattern** | Class name `*Dao` or `*DAO` + methods named `find*`, `save*`, `delete*`, `update*`, `get*` |
| **JPA Entity** | `@Entity`, `@Table`, `@Column`, `@Id`, `@GeneratedValue` |
| **MyBatis Mapper** | `@Mapper`, `@Select`, `@Insert`, `@Update`, `@Delete` |
| **JDBC Template** | Usage of `JdbcTemplate`, `NamedParameterJdbcTemplate` |

### 4.3 Android Patterns (severity: info)

| Pattern | Detection Logic |
|---|---|
| **Activity/Fragment** | `extends Activity`, `extends AppCompatActivity`, `extends Fragment`, lifecycle method overrides |
| **ViewModel (MVVM)** | `extends ViewModel`, `extends AndroidViewModel`, `LiveData`, `MutableLiveData`, `StateFlow` |
| **Room Database** | `@Database`, `@Dao`, `@Entity` (Room), `@Query` (Room) |
| **Retrofit Service** | `interface` with `@GET`, `@POST`, `@PUT`, `@DELETE`, `@PATCH`, `@HTTP` (Retrofit annotations) |

### 4.4 Anti-Patterns (severity: warning)

| Pattern | Detection Logic |
|---|---|
| **God Class** | Java file with 20+ methods OR 500+ lines. For `.java` files, this replaces the generic God Object check (15+ functions at line 2566) to use a Java-appropriate threshold. |
| **Excessive Inheritance** | More than 3 levels of `extends` chain visible in the codebase |
| **Utility Class Anti-pattern** | Class with only `static` methods and no `private` constructor |
| **N+1 Query Risk** | Entity class with 3+ `FetchType.EAGER` annotations (moved here from security — it's a performance anti-pattern, not a security issue) |

---

## 5. Dead Code Filtering

Add Java-aware rules to the `deadFns` filter (lines 2534-2563). Check the `decorators` field (which stores Java annotations — see section 1.4).

### 5.1 Skip Rules (function should NOT be flagged as dead)

#### Framework Annotations (check `decorators` array)

| Annotation(s) | Reason |
|---|---|
| `@Override` | Called via polymorphism/interface contract |
| `@Bean`, `@PostConstruct`, `@PreDestroy` | Called by Spring container |
| `@Test`, `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll`, `@ParameterizedTest`, `@RepeatedTest` | Called by JUnit |
| `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PatchMapping` | HTTP endpoints (Spring) |
| `@GET`, `@POST`, `@PUT`, `@DELETE`, `@PATCH`, `@Path` | HTTP endpoints (JAX-RS / Jakarta EE) |
| `@Scheduled`, `@EventListener`, `@KafkaListener`, `@RabbitListener`, `@JmsListener` | Framework-invoked via reflection |
| `@ExceptionHandler`, `@InitBinder`, `@ModelAttribute` | Spring MVC lifecycle |
| `@Async` | Spring async proxy invocation |
| `@Provides`, `@Binds`, `@BindsInstance` | Dagger/Hilt DI (Android) |
| Any annotation (if `decorators.length > 0` on a method) | Conservative: annotated methods are likely framework-managed. This matches Python behavior (line 2543) |

#### Type-Based Rules (check `type` field)

| Type | Reason |
|---|---|
| `constructor`, `compact_constructor` | Instantiated via `new` or DI/reflection |
| `static_initializer` | Executed by classloader automatically |
| `class`, `interface`, `enum`, `record`, `annotation_type`, `module` | Types are instantiated/referenced, not "called" — same as Python skips classes (line 2545) |
| `default_method` | Called via implementing classes |

#### Name-Based Rules (check function name)

| Name Pattern | Reason |
|---|---|
| `main` (any signature) | Application entry point. Covers both `main(String[] args)` and `void main()` (Java 21+ implicit classes) |
| `equals`, `hashCode`, `toString`, `compareTo`, `compare`, `clone`, `finalize` | JVM/Object contracts |
| `readObject`, `writeObject`, `readResolve`, `writeReplace` | Serialization protocol |
| `serialVersionUID` (field, not method) | Serialization protocol |
| `onCreate`, `onStart`, `onResume`, `onPause`, `onStop`, `onDestroy`, `onCreateView`, `onViewCreated`, `onActivityResult`, `onRequestPermissionsResult`, `onReceive`, `onBind` | Android lifecycle methods |

#### File-Based Rules

| Rule | Reason |
|---|---|
| Methods in test files (`*Test.java`, `*Tests.java`, `*Spec.java`, `src/test/`) | Test infrastructure |
| Methods inside `enum` bodies (`type` is `method` and `className` is an enum) | Called via enum instances |
| `public` methods in `public` classes | Part of the API contract — may be called by external consumers. Consistent with JS exported functions being skipped (line 2559). |

---

## 6. Layer Detection (`detectLayer()`)

Add Java-specific path patterns to the existing `detectLayer()` function.

### 6.1 New Path Patterns

| Path Pattern | Layer | Notes |
|---|---|---|
| `/repository/`, `/repositories/` | `data` | Spring Data repositories |
| `/dao/`, `/daos/` | `data` | Data Access Objects |
| `/entity/`, `/entities/` | `data` | JPA entities |
| `/dto/`, `/dtos/` | `data` | Data Transfer Objects |
| `/domain/` | `data` | Domain model |
| `/mapper/`, `/mappers/` | `data` | Object mappers (MapStruct, MyBatis) |
| `/persistence/`, `/jpa/`, `/hibernate/`, `/jdbc/` | `data` | Persistence layer |
| `/mybatis/` | `data` | MyBatis mappers |
| `/migration/`, `/flyway/`, `/liquibase/` | `data` | Database migrations |
| `/projection/`, `/projections/` | `data` | Spring Data projections |
| `/specification/`, `/specifications/` | `data` | Spring Data specifications |
| `/converter/`, `/converters/` | `data` | Type converters |
| `/exception/`, `/advice/` | `utils` | Exception handling |
| `src/test/java/`, `src/test/` | `test` | Maven/Gradle test source |
| `src/main/resources/` | `config` | Application resources |
| `/resource/`, `/resources/` (in Java paths) | `config` | REST resources vs config: if path also contains `/api/` or `/rest/`, treat as `services` |

### 6.2 Annotation-Based Layer Detection (Enhancement)

For Java files, also detect layers by annotations found in the file content (regex-based, works without tree-sitter):

| Annotation | Layer |
|---|---|
| `@RestController`, `@Controller` | `services` |
| `@Service`, `@Component` | `services` |
| `@Repository` | `data` |
| `@Configuration` | `config` |
| `@Entity` | `data` |
| `@Mapper` (MyBatis) | `data` |

**Precedence order:** annotation-based > path-based > default (`utils`).

If a file has multiple layer-significant annotations (e.g., `@Entity` + `@Repository`), the first match in the table above wins (annotations are checked in order).

---

## 7. Syntax Highlighting (`highlightSyntax()`)

### 7.1 Separate `isJava` from Other Languages

Currently `isJava` is grouped with Kotlin, Scala, C#, Go (line 2952). Split:

```javascript
var isJava = ext === 'java';
var isKotlinScalaCSGo = ['kt','kts','scala','cs','go'].includes(ext);
```

Keep the old `isJava` variable renamed to `isKotlinScalaCSGo` for those languages, which retain their existing keyword list.

### 7.2 Expanded Java Keywords (line 2978)

Replace the current `isJava` keyword list with:

```
public, private, protected, static, final, abstract, synchronized, volatile,
transient, native, strictfp, void, class, interface, enum, record, sealed,
non-sealed, permits, extends, implements, return, if, else, for, while, do,
switch, case, break, continue, try, catch, finally, throw, throws, new,
import, package, this, super, null, true, false, default, instanceof, var,
yield, assert, module, exports, requires, provides, opens, uses, to, with,
when
```

### 7.3 Annotation Highlighting

Add `@Annotation` highlighting for Java (same as Python line 2975):

```javascript
if(isJava) escaped = escaped.replace(/(@\w+)/g, '<span class="syn-fn">$1</span>');
```

---

## 8. Implementation Notes

### 8.1 File Changes

All changes are in `index.html` (single-file architecture).

**IMPORTANT: Dual `finishAnalysis()`**: The codebase has TWO copies of analysis logic — one for GitHub repos (line ~2467) and one for local file analysis (line ~2739). ALL changes to the analysis pipeline (tree-sitter init, dead code filtering, call detection) must be applied to BOTH copies.

| Section | Lines (approx) | Change |
|---|---|---|
| CDN scripts | N/A | No new `<script>` tags — tree-sitter-java.wasm is loaded dynamically |
| `Parser.initTreeSitter()` | 440-462 | Add Java WASM loading with second `new TreeSitter()` instance |
| `Parser.extract()` | 977-1303 | Add `isJava` branch with tree-sitter AST walking + call caching |
| `Parser.findCalls()` | 1527-1807 | Add `isJava` branch, check cache first |
| `Parser.detectSecurity()` | 845-948 | Add `isJavaFile` block with 18 rules |
| `Parser.detectPatterns()` | 504-548 | Add Java-specific patterns including Android |
| `Parser.detectLayer()` | 475-503 | Add Java path patterns + annotation-based detection |
| Dead code filter (GitHub) | 2534-2563 | Add Java skip rules |
| Dead code filter (local) | ~2739+ | Same Java skip rules (second copy) |
| `highlightSyntax()` | 2947-2991 | Split `isJava`, expand keywords, add annotation highlighting |

### 8.2 Performance Considerations

- tree-sitter-java.wasm is loaded async in parallel with Python — no impact on load time for non-Java repos
- Single-pass extraction + call caching avoids double-parsing each file
- `tree.delete()` called after every parse to free WASM memory
- Java AST walking is O(n) over the AST

### 8.3 Fallback Strategy

If tree-sitter Java fails to load:
- `extract()` falls back to `extractOtherLanguages()` (existing regex)
- `findCalls()` falls back to generic regex fallback
- Security, patterns, layer detection, and dead code rules work regardless (regex-based)

### 8.4 Testing Strategy

Manual testing with well-known Java repos:
- **Spring Boot app** (e.g., `spring-projects/spring-petclinic`) — validates Spring annotations, DI, controllers, repositories, security rules
- **Plain Java** (e.g., `iluwatar/java-design-patterns`) — validates design pattern detection, Singleton/Builder/Factory
- **Java 21+ features** — test with a repo using records, sealed classes, pattern matching, switch expressions
- **Android project** — validates Activity/Fragment detection, ViewModel, Room, Retrofit patterns, lifecycle dead code skip
- **Jakarta EE / JAX-RS** — validates JAX-RS annotation dead code skip

For each test repo, verify:
1. Functions/classes are correctly extracted (check sidebar tree)
2. Dependencies are correctly detected (check graph connections)
3. Security issues are found (check security tab)
4. Patterns are detected (check patterns tab)
5. Dead code is not over-reported (check issues tab)
6. Layer colors are correct (check layer visualization mode)
7. Syntax highlighting renders correctly (check file preview)
