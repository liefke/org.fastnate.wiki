This page shows complex examples for working with Fastnate.

For easier questions you should check the [FAQ](FAQ).

## How to import data with a DataProvider

When using the _fastnate-data_ package it is very easy to create the entities that will result in a `data.sql`:

```
@RequiredArgsConstructor
public class PersonData extends AbstractDataProvider {

	private final OrganisationData organisations;

	@Getter
	private final List<Person> entities = new ArrayList<>();

	/**
	 * Creates the example data.
	 */
	@Override
	public void buildEntities() throws IOException {
		final Person nate = new Person("Nate", "Smith");
		nate.setOrganisation(this.organisations.getByName().get("Fastnate"));
		this.entities.add(nate);

		final Person john = new Person("John", "Doe");
		john.setSupervisor(nate);
	}
}
```

## How to import data from CSV files

Example

```
public class OrganisationData extends AbstractCsvDataProvider<Organisation> {

	public OrganisationData(final File importPath) {
		super(new File(importPath, "organisations.csv"));
	}

}

```

