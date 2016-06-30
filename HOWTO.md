This page shows complex examples for working with Fastnate.

For easier questions you should check the [FAQ](FAQ).

## How to import data with a DataProvider

When using the _fastnate-data_ package it is very easy to create the entities that will result in a `data.sql`.

## How to import data from CSV files

Example

```
public class OrganisationData extends AbstractCsvDataProvider<Organisation> {

	public OrganisationData(final File importPath) {
		super(new File(importPath, "organisations.csv"));
	}

}

```

