Um die Building Blocks von Domain-Driven Design (DDD) nach Eric Evans zu implementieren, haben wir kontinuierliche und umfangreiche Recherche zum Thema durchgeführt und aus den gewonnen Erkenntnissen Blueprints entwickelt, um die zukünftige Entwicklung für uns und nachfolgende Studenten zu erleichtern und eine einheitliche Basis für qualitativ hochwertigen Code zu schaffen.

Die Blueprints sollten dabei die folgenden Eigenschaften erfüllen:
* Möglichst generisch und somit vielfältig einsetzbar
* Einfach zu verstehen
* Wenig Coding-Aufwand

Für den Einsatz der Blueprints sind die folgenden Frameworks und Libraries erforderlich:
* [Spring Boot](http://spring.io/projects/spring-boot)
* [Spring Data JPA](https://spring.io/projects/spring-data-jpa)
* [Spring Data REST](https://spring.io/projects/spring-data-rest) (optional: [HAL Browser](https://docs.spring.io/spring-data/rest/docs/current/reference/html/#_the_hal_browser))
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
1. Da zwangsläufig ein No-Arg-Konstruktor vorhanden sein muss, wäre es möglich über diesen Entities zu erzeugen, die aus Sicht der Domäne einen invaliden (uninitialisierten) Zustand erzeugen. Daher haben wir uns für "protected" Konstruktoren entschieden, die niemals im Code verwendet werden dürfen, da dies der höchsten erlaubten Kapselung entspricht. Persistenz-Provider verwenden [Reflection](https://docs.oracle.com/javase/tutorial/reflect/index.html), um über den No-Arg-Konstruktor Entities zu erzeugen und im Anschluss Attribute zu setzen.
2. Da der "final" Modifier für persistierbare Instanz-Variablen nicht erlaubt ist, muss die laut DDD geforderte Immutability bspw. für IDs oder Value Objects anderweitig gewährleistet werden. Dies haben wir unter anderem dadurch gelöst, dass wir auf Setter prinzipiell verzichten und diese nur dann implementieren, wenn sie aus Domänensicht benötigt werden.

Ein weiteres Problem, was bei der Implementierung von Entities aufgekommen ist, liegt in der Implementierung der [Java Collections](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html):
* Gibt man die Referenz einer Collection bspw. über einen Getter nach außen, so ist es möglich, die Collection zu verändern, indem man darauf Methoden ausführt (add, remove, clear, ...). Um dies zu verhindern, haben wir uns entschieden, für Collections einen Getter zu implementieren, der eine unveränderbare Sicht auf die eigentliche Collection zurückliefert (siehe [Collections](https://docs.oracle.com/javase/8/docs/api/?java/util/Collections.html)) und Business-Methoden für die Operationen zu schreiben, die aus Domänensicht gewünscht sind.

Um unnötigen Boilerplate-Code zu vermeiden wurden Lombok-Annotationen verwendet um bspw. Getter-/Setter-, ToString-, Equals- und HashCode-Methoden, etc. zu generieren. Außerdem wurde eine abstrakte Basisklasse "AbstractEntity" implementiert, die jede Entity erweitern sollte:

```java
@MappedSuperclass
@Data
@Setter(AccessLevel.NONE)
public abstract class AbstractEntity {

  @Id
  @JsonIgnore
  private UUID id;

  protected AbstractEntity() {
    this.id = UUID.randomUUID();
  }
}
```

Wie man sieht enthält die Klasse ein ID-Attribut vom Typ UUID (Universally Unique Identifier). Dieser Datentyp hat den Vorteil, dass er falls er mit Standard-Methoden erzeugt wird (vgl. [RFC 4122](https://www.ietf.org/rfc/rfc4122.txt)) immer einzigartig ist, ohne dass zusätzliche Informationen benötigt werden, wie bspw. der Zähler einer Datenbanksequenz. Somit könnte sie auch beispielsweise trotz einer fehlerhaften Netzwerkverbindung zum Backend bereits im Frontend erzeugt werden. Diese ID ist außerdem mit der JPA-Annotation [@Id](https://docs.oracle.com/javaee/7/api/javax/persistence/Id.html) als Primary Key gekennzeichnet und mit der [Jackson](https://github.com/FasterXML/jackson)-Annotation [@JsonIgnore](https://fasterxml.github.io/jackson-annotations/javadoc/2.5/com/fasterxml/jackson/annotation/JsonIgnore.html) von der JSON-Serialisierung ausgeschlossen, damit sie im Body der JSON-Objekte innerhalb der REST-API nicht als Attribut auftaucht. Die JPA-Annotation [@MappedSuperClass](https://docs.oracle.com/javaee/7/api/javax/persistence/MappedSuperclass.html) sorgt dafür, dass die Superklasse einer Entity im zugrundeliegenden Datenbankschema überhaupt nicht auftaucht. Für jede Subklasse existiert eine eigene Tabelle mit allen Attributen der Super- und Subklasse. Damit sind polymorphische Datenbankanfragen auf Basis der Superklasse nicht möglich, aber in unserem Fall auch nicht gewünscht, da die Klasse lediglich der Reduzierung von Code dient. Die Lombok-Annotation [@Data](https://projectlombok.org/features/Data) (Kurzform für [@ToString](https://projectlombok.org/features/ToString), [@EqualsAndHashCode](https://projectlombok.org/features/EqualsAndHashCode), [@Getter und @Setter](https://projectlombok.org/features/GetterSetter)) sorgt dafür, dass die Klasse zur Kompilierzeit um eine ToString-, eine Equals-, eine HashCode- und Getter-/Setter-Methoden basierend auf all ihren Attributen (in diesem Fall nur der ID) ergänzt wird. @Setter(AccessLevel.NONE) verhindert die Generierung der Setter, um die ID immutable zu machen. Eine Veränderung der ID hätte aus konzeptueller Sicht zur Folge, dass das Java-Objekt nicht mehr dieselbe Entity verkörpert, was für die Entwickler zu verwirrenden Seiteneffekten führen könnte, daher wurde dies unterbunden. Weiterhin wurde entschieden, dass die ID bereits bei der Erzeugung (im No-Arg-Konstruktor) generiert wird. Die sehr gebrächliche Alternative der [@GeneratedValue](https://docs.oracle.com/javaee/7/api/javax/persistence/GeneratedValue.html) ID hat nämlich den großen Nachteil, dass sie erst bei der ersten Persistierung generiert wird. Somit ist die Entity vor der ersten Persistierung in einem konzeptuell invaliden Zustand, da sie keine ID besitzt. Das kann unter Umständen zu unvorhersehbarem Verhalten führen, dessen Ursache ohne entsprechendes Hintergrundwissen schwer auszumachen ist. Ein Beispiel für ein solches Verhalten ist das Hinzufügen von zwei oder mehr unpersistierten Entities zu einem [Set](https://docs.oracle.com/javase/7/docs/api/java/util/Set.html). Da ihre IDs vor der Persistierung gleich sind (null) und somit der Vergleich mit der Equals-Methode "true" zurückliefert, würde nur die erste Entity zum Set hinzugefügt werden, da ein Set jedes Element nur ein einziges Mal enthalten darf. Ein weiterer Vorteil der ID-Erzeugung im No-Arg-Konstruktor der abstrakten Superklasse ist, dass in Java jeder Konstruktor implizit als erstes den No-Arg-Konstruktor der Superklasse aufruft, falls nicht explizit ein anderer Super-Konstruktor aufgerufen wird (ohne explizite Klassenerweiterung wird der No-Arg-Konstruktor der [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)-Klasse aufgerufen). Damit muss sich in den Konstruktoren der Entity-Subklassen nicht ausdrücklich um die ID-Generierung gekümmert werden.

Hier ist ein generisches Beispiel, wie die Implementierung einer Entity nach unserer Empfehlung aussehen sollte:

```java
@Entity
@Getter
@ToString(callSuper = true)
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class SomeEntity extends AbstractEntity {
  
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

Die Entity erweitert die AbstractEntity-Klasse und wird über die [@Entity](https://docs.oracle.com/javaee/7/api/javax/persistence/Entity.html)-Annotation als JPA-Entity gekennzeichnet. Da Lombok-Annotationen nicht vererbt werden, sondern nur der durch die Annotationen generierte Code, müssen @ToString- und @Getter-Annotationen erneut verwendet werden. Die ToString-Methode soll gleichzeitig die Methode der Superklasse berücksichtigen (callSuper = true), damit auch die ID enthalten ist. Konstruktoren werden in Java ebenfalls nicht vererbt, daher wird der benötigte protected No-Arg-Konstruktor über die Lombok-Annotation [@NoArgsConstructor(access = AccessLevel.PROTECTED)](https://projectlombok.org/features/constructor) erzeugt.

## Value Objects

Value Objects sind Objekte der Domäne, die lediglich der Beschreibung von Entities dienen. Sie haben keine eigene Identität und sind allein über ihre Attribute bestimmt. Da es laut Eric Evans theoretisch möglich wäre, dass sich zwei unterschiedliche Entities dasselbe Value Object teilen (z. B. zwei Personen mit der selben Adresse), müssen Value Objects zwingend immutable sein, da eine Änderung des Value Objects sonst Einfluss auf alle referenzierenden Entities hätte (z. B. Adressänderung einer der beiden Personen).

Das Äquivalent zu Value Objects innerhalb der JPA-Spezifikation lautet Embeddable. Für Embeddables gelten die selben Kriterien wie für Entities, mit dem Unterschied, dass die @Entity-Annotation durch die [@Embeddable](https://docs.oracle.com/javaee/7/api/javax/persistence/Embeddable.html)-Annotation ersetzt wird.

Da Value Objects rein über die Werte ihrer Attribute bestimmt sind, ist es erforderlich, die Equals- und HashCode-Methoden zu überschreiben, da die standardmäßig von jedem Java-Objekt geerbten Implementierungen auf der Objekt-Identität beruhen. Die @Data-Annotation von Lombok generiert wie bereits erwähnt unter anderem diese beiden Methoden auf Basis der Attribute einer Klasse. Dies entspricht genau dem gewünschten Verhalten. Da diese Annotation jedoch standarmäßig auch Setter generiert und Value Objects zwingend immutable sein müssen, wird dies wieder zusätzlich über die Setter-Annotation mit "AccessLevel.NONE" verhindert.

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

Die verwendeten Annotationen sollten bereits aus dem Abschnitt über Entities bekannt sein.

## Aggregates

Aggregates sind Cluster von Entities und Value Objects die zur Einhaltung von Invarianzen vom Rest der Applikation abgegrenzt werden sollen. Dabei wird eine Entity als sogenannte Aggregate Root ausgewählt. Andere Entities und Value Objects innerhalb des Aggregates dürfen niemals direkt von außen referenziert werden, sondern nur über die Aggregate Root.

In der Java-Enterprise-Welt existiert kein direktes Äquivalent zu den Aggregates. Zur Umsetzung ist es lediglich erforderlich die Prüfung der Invarianzen des Aggregates an geeigneter Stelle zu implementieren, also entweder in der Aggregate Root selbst oder in einem Spring [Validator](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/validation/Validator.html).

Hier ist ein generisches Beispiel für ein Value Object inkl. Validator zur Überprüfung der maximalen Namenslänge von 255 Zeichen:

```java
@Embeddable
@Data
@Setter(AccessLevel.NONE)
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class SomeName {

  private String name;

  public SomeName(String name) {
    this.name = name;
  }
}
```

```java
public class SomeNameValidator implements Validator {

  private static final int MAX_LENGTH = 255;

  @Override
  public boolean supports(Class clazz) {
    return SomeName.class.equals(clazz);
  }

  @Override
  public void validate(Object target, Errors errors) {
    ValidationUtils.rejectIfEmptyOrWhitespace(errors, "name", "name.empty");
    SomeName someName = (someName) target;
    if (someName.getName().length() > SomeNameValidator.MAX_LENGTH) {
      errors.rejectValue("name", "name.too.long");
    }
  }
}
```

Aus Zeitgründen wurde noch nicht abschließend geklärt, wie die Validierung in Spring letztendlich am sinnvollsten konfiguriert wird. An dieser Stelle sei auf [Spring Boot Documentation - Validation](https://docs.spring.io/spring-boot/docs/2.1.3.RELEASE/reference/htmlsingle/#boot-features-validation) und [Spring Framework Documentation - Validation, Data Binding, and Type Conversion](https://docs.spring.io/spring/docs/5.1.5.RELEASE/spring-framework-reference/core.html#validation) verwiesen.

## Repositories

Repositories bilden die Schnittstelle für CRUD-Operationen auf Aggregates. Sie erzeugen aus Sicht eines Software-Entwicklers die Illusion einer In-Memory-Collection. Somit kann man ein Repository eines bestimmten Typs im Code sehr ähnlich verwenden wie eine Liste dieses Typs, ohne sich über die darunterliegende Speichertechnologie (bspw. eine SQL-Datenbank) Gedanken zu machen. Die Komplexität wird an dieser Stelle drastisch reduziert, da der Infrastruktur-Code komplett von der eigentlichen Anwendung (bzw. dem Domain Layer) entkoppelt ist.

Spring Data JPA bietet extrem komfortable [Repository](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/repository/Repository.html)-Interfaces, die den Entwicklern fast die gesamte Implementierung von Repositories abnehmen. Dazu reicht es bereits aus ein Interface zu definieren, welches eines der Repository-Interfaces (bspw. das [CrudRepository](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/repository/CrudRepository.html)) erweitert und die generischen Typen durch die Entity-Klasse und den ID-Typen zu ersetzen:

```java
public interface SomeEntityRepository extends CrudRepository<SomeEntity, UUID> {}
```

Das führt dazu, dass Spring Boot automatisch eine Bean des jeweiligen Repositories erzeugt, für die dann wie bei jeder anderen Bean auch über Dependency Injection eine Referenz injiziert werden kann, um das Repository an beliebiger Stelle zu verwenden.

```java
public interface CrudRepository<T, ID> extends Repository<T, ID> {
  <S extends T> S save(S entity);	
  <S extends T> Iterable<S> saveAll(Iterable<S> entities);
  Optional<T> findById(ID id);
  boolean existsById(ID id);
  Iterable<T> findAll();
  Iterable<T> findAllById(Iterable<ID> ids);
  long count();
  void deleteById(ID id);
  void delete(T entity);
  void deleteAll(Iterable<? extends T> entities);
  void deleteAll();
}
```

