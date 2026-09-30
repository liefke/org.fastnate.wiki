# First steps with Fastnate

Fastnate currently provides four different parts:
* The generator itself in _fastnate-generator_, which takes any JPA annotated entities and generates a SQL file on the fly. Use this one if you want to have full control over the generated SQL file or if you have really a big amount of data that you want to import. We call that the _push API_, as you have to push your data into Fastnate.
* The entity importer in _fastnate-data_, which finds all creators of entities automatically, collects all data and writes the SQL file in the end. Use this if the amount of created entities is small enough to fit into memory at ones and if you would like to start immediately. Thats why we will demonstrate that one first. We call this the _pull API_, as it asks every provider for the data.
* The part that is specific to your JPA provider, either _fastnate-hibernate_ or (still in development) _fastnate-eclipselink_
* Last but not least we've got the _fastnate-maven-plugin_, which makes it easy to use the entity importer in Maven or Eclipse.

This page will show you a short introduction for using _fastnate-data_ and _fastnate-maven-plugin_.

## Before we can start

We assume that you've got a JPA project already. If you don't - you could use [fastnate-examples](/liefke/org.fastnate/tree/master/fastnate-examples) as blueprint. But remember that this one contains most of the steps already which we will do in the following chapters.

We are using [Lombok](http://projectlombok.org/) for generating obvious code snippets like getters, setters and constructors. Even if you don't know Lombok (until now), the used annotations should be self explaining - and you can look up any of them in the [feature overview of Lombok](http://projectlombok.org/features/index.html). You can replace the annotations with [Delombok](https://projectlombok.org/features/delombok.html) if you feel that it helps to understand the code. 

## 1. Attach Fastnate to your compile path

Either download and add `fastnate-data`, `fastnate-hibernate` and `fastnate-generator` manually or attach `fastnate-data` and `fastnate-hibernate` to your Maven project - both is described on our [download page](http://fastnate.org/#download).

Here is the example of embedding it in your Maven pom.xml:

```
<dependencies>
	<dependency>
		<groupId>org.fastnate</groupId>
		<artifactId>fastnate-data</artifactId>
		<version>2.0.0</version>
	</dependency>
	<dependency>
		<groupId>org.fastnate</groupId>
		<artifactId>fastnate-hibernate</artifactId>
		<version>2.0.0</version>
	</dependency>
</dependencies>
```

## 2. Define your entity classes

If you haven't created an entity class up to now, here is an example:

```java
package org.fastnate.examples.data;

@Entity
@Getter
@Setter
@NoArgsConstructor
public class Person {

	@Id
	@GeneratedValue
	private Long id;

	private String firstName;

	private String lastName;

	public Person(final String firstName, final String lastName) {
		this.firstName = firstName;
		this.lastName = lastName;
	}
}
```

## 3. Build your test data

Implement _org.fastnate.data.DataProvider_ and create you example entities:

```java
package org.fastnate.examples.data;

public class PersonData extends AbstractDataProvider {

	@Getter
	private final List<Person> entities = new ArrayList<>();

	@Override
	public void buildEntities() throws IOException {
		this.entities.add(new Person("Nate", "Smith"));
		this.entities.add(new Person("Natalie", "Smith"));
	}
}
```

## 4. Start the generation

Run _org.fastnate.data.EntityImporter_. Either with a "hand made" classpath or with Maven:

```xml
<build>
	<plugins>
		<plugin>
			<groupId>org.fastnate</groupId>
			<artifactId>fastnate-maven-plugin</artifactId>
			<version>2.0.0</version>
			<executions>
				<execution>
					<goals>
						<goal>import-data</goal>
					</goals>
					<configuration>
						<packages>org.fastnate.examples.data</packages>
					</configuration>
				</execution>
			</executions>
		</plugin>
	</plugins>
</build>
```

Further configuration parameters can be found in the [documentation of the maven plugin](http://api.fastnate.org/latest/fastnate-maven-plugin/import-data-mojo.html).

Please note that the plugin is bound to the `process-classes` phase, because Fastnate needs the compiled classes to run. So `mvn compile` won't trigger the generation, while `mvn process-classes` or any later phase like `mvn test` or `mvn package` will do. You can even invoke the plugin directly (if your classes are already compiled) with `mvn org.fastnate:fastnate-maven-plugin:import-data`.

## 5. Finished

If everything succeeds you will find a new file _data.sql_ - either in your target/classes directory (in Maven) or in your working directory (if you started the EntityImporter manually):

```sql
INSERT INTO Person (firstName, lastName) VALUES ('Nate', 'Smith');
INSERT INTO Person (firstName, lastName) VALUES ('Natalie', 'Smith'); 
```

To go on further read the [How-tos](HOWTO) or [FAQs](FAQ).
