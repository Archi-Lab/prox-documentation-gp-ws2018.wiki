Um die Building Blocks von Domain-driven Design (DDD) nach Eric Evans zu implementieren, haben wir kontinuierliche und umfangreiche Recherche zum Thema durchgeführt und aus den gewonnen Erkenntnissen Blueprints entwickelt, um die zukünftige Entwicklung für uns und nachfolgende Studenten zu erleichtern und eine einheitliche Basis zu schaffen.

Für den Einsatz der Blueprints sind die folgenden Frameworks und Libraries erforderlich:
* [Spring Boot](http://spring.io/projects/spring-boot)
* [Spring Data JPA](https://spring.io/projects/spring-data-jpa)
* [Spring Data REST](https://spring.io/projects/spring-data-rest) (optionally: [HAL Browser](https://docs.spring.io/spring-data/rest/docs/current/reference/html/#_the_hal_browser))
* [Project Lombok](https://projectlombok.org/)

Ausschnitt einer möglichen pom.xml:

```xml
  ...
  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.1.1.RELEASE</version>
    <relativePath/> <!-- lookup parent from repository -->
  </parent>
  <properties>
    <java.version>1.8</java.version>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-rest</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.data</groupId>
      <artifactId>spring-data-rest-hal-browser</artifactId>
    </dependency><dependency>
      <groupId>org.projectlombok</groupId>
      <artifactId>lombok</artifactId>
      <optional>true</optional>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-test</artifactId>
      <scope>test</scope>
    </dependency>
  </dependencies>
  ...
```

# Building Blocks

## Entities

Entities sind Objekte innerhalb der Domäne, die eine eindeutige Identität haben, die nicht nur über ihre Attribute bestimmt ist. Beispielsweise kann ein Objekt durch unterschiedliche Repräsentationen dargestellt werden oder über die Zeit seine Attribute ändern, ohne dass sich seine Identität ändert. Dass bedeutet, dass zwei Entities immer dann gleich sind, wenn ihre Identitäten gleich sind, und immer dann unterschiedlich, wenn ihre Identitäten unterschiedlich sind, unabhängig von ihren Attributen.

Spring Data JPA unterstützt die Annotationen der [JPA Specification](https://jcp.org/en/jsr/detail?id=338), für deren Verwendung wir uns entschieden haben, um möglichst unabhängig von der Implementierung des Persistenz-Providers (in unserem Fall [Hibernate](http://hibernate.org/)) zu sein. Laut dieser Spezifikation müssen alle Entities die folgenden für uns relevanten Kriterien erfüllen:
* The entity class must be annotated with the Entity annotation or denoted in the XML descriptor as an
entity.
* The entity class must have a no-arg constructor. The entity class may have other constructors as well.
* The no-arg constructor must be public or protected.
* The entity class must be a top-level class. An enum or interface must not be designated as an entity.
* The entity class must not be final. No methods or persistent instance variables of the entity class may be
final.

Dies hat für uns in Bezug auf DDD zwei Probleme zur Folge:
1. Da zwangsläufig ein No-Arg-Konstruktor vorhanden sein muss, wäre es möglich über diesen Entities zu erzeugen, die aus Sicht der Domäne einen invaliden (uninitialisierten) Zustand erzeugen. Daher haben wir uns für "protected" Konstruktoren entschieden, die niemals im Code verwendet werden dürfen, da dies der höchsten erlaubten Kapselung entspricht. JPA-Provider verwenden [Reflection](https://docs.oracle.com/javase/tutorial/reflect/index.html), um über den No-Arg-Konstruktor Entities zu erzeugen und im Anschluss Attribute zu setzen.
2. Da der "final" Modifier für persistierbare Instanz-Variablen nicht erlaubt ist, muss die laut DDD geforderte Immutability bspw. für IDs oder Value Objects anderweitig gewährleistet werden. Dies haben wir unter anderem dadurch gelöst, dass wir auf Setter prinzipiell verzichten und diese nur dann implementieren, wenn sie aus Domänensicht benötigt werden.

Ein weiteres Problem, was bei der Implementierung von Entities aufgekommen ist, liegt in der Implementierung der [Java Collections](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html):
* Gibt man die Referenz einer Collection bspw. über einen Getter nach außen, so ist es möglich, die Collection zu verändern, indem man darauf Methoden ausführt (add, remove, clear, ...). Um dies zu verhindern, haben wir uns entschieden, für Collections einen Getter zu implementieren, der eine unveränderbare Sicht auf die eigentliche Collection zurückliefert (siehe [Collections](https://docs.oracle.com/javase/8/docs/api/?java/util/Collections.html)) und Business-Methoden für die Operationen zu schreiben, die aus Domänensicht gewünscht sind.

Um unnötigen Boilerplate-Code zu vermeiden wurden Lombok Annotationen verwendet um bspw. Standard-Getter, To-String-Methoden, etc. zu generieren. Hier ist ein generisches Beispiel, wie die Implementierung einer Entity nach unserer Empfehlung aussehen sollte:

```java
@Entity
@Getter
@ToString
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class SomeEntity {

  @Id
  @GeneratedValue
  @JsonIgnore
  private UUID id;
  
  private SomeValueObject someValueObject;

  private List<SomeOtherValueObject> someOtherValueObjects = new ArrayList<>();

  public SomeEntity(SomeValueObject someValueObject) {
    this.someValueObject = someValueObject;
  }

  public getSomeOtherValueObjects() {
    return Collections.unmodifiableList(this.someOtherValueObjects);
  }

  public addSomeOtherValueObject(SomeOtherValueObject someOtherValueObject) {
    this.someOtherValueObjects.add(someOtherValueObject);
  }

  public removeSomeOtherValueObject(SomeOtherValueObject someOtherValueObject) {
    this.someOtherValueObjects.remove(someOtherValueObject);
  }
}
```

## Value Objects

Value Objects sind Objekte der Domäne, die lediglich der Beschreibung von Entities dienen. Sie haben keine eigene Identität und sind allein über ihre Attribute bestimmt. Da es laut Eric Evans theoretisch möglich wäre, dass sich zwei unterschiedliche Entities dasselbe Value Object teilen (z. B. zwei Personen mit der selben Adresse), müssen Value Objects zwingend immutable sein, da eine Änderung des Value Objects sonst Einfluss auf alle referenzierenden Entities hätte (z. B. Adressänderung einer der beiden Personen).

Das Äquivalent zu Value Objects innerhalb der JPA-Spezifikation lautet Embeddable. Für Embeddables gelten die selben Kriterien wie für Entities, mit dem Unterschied, dass die Entity-Annotation durch die Embeddable-Annotation ersetzt wird.

Da Value Objects rein über die Werte ihrer Attribute bestimmt sind, ist es erforderlich, die Equals- und Hashcode-Methoden zu überschreiben, da die standardmäßig von jedem Java-Objekt geerbten Implementierungen auf der Objekt-Identität beruhen. Die [Data-Annotation](https://projectlombok.org/features/Data) von Lombok generiert unter anderem diese beiden Methoden auf Basis der Attribute einer Klasse. Dies entspricht genau dem gewünschten Verhalten. Da diese Annotation jedoch standarmäßig auch Setter generiert und Value Objects zwingend immutable sein müssen, wird dies zusätzlich über die [Setter-Annotation](https://projectlombok.org/features/GetterSetter) mit "AccessLevel.NONE" verhindert.

Hier ist ein generisches Beispiel, wie die Implementierung eines Value Objects nach unserer Empfehlung aussehen sollte:

```java
@Embeddable
@Data
@Setter(AccessLevel.NONE)
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class SomeValueObject {

  private String value;

  public SomeValueObject(String value) {
    this.value = value;
  }
}
```