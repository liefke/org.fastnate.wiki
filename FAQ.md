# FAQ

You can find here frequently asked questions about Fastnate.

### What type of databases are supported?
For a complete list see the implementation of GeneratorDialect [here](https://github.com/liefke/org.fastnate/tree/master/fastnate-generator/src/main/java/org/fastnate/generator/dialect). But you can always write your own dialect!

### Why isn't the import-data task recreating my SQL file, I've changed something relevant?
The Fastnate _import-data_ maven task is an incremental task. This means that it only starts the SQL generation, if something relevant has changed. How does it know that a relevant change exists? It tries to guess from the following:

* The settings have changed.
* The output file is missing.
* One of the pre-/postfix files has changed.
* One of the files from the configured _data_ folder has changed.
* One of the changed Java files is a _DataProvider_, _Entity_, _Embeddable_ or _MappedSuperclass_

If you have other Java files which are relevant for generation, you will have to implement and [configure ](http://api.fastnate.org/latest/fastnate-maven-plugin/import-data-mojo.html#changeDetector) a [DataChangeDetector](http://api.fastnate.org/latest/fastnate-data/apidocs/org/fastnate/data/DataChangeDetector.html).

### I'm missing a feature in Fastnate. What can I do about it?
You can either create an [issue](/liefke/org.fastnate/issues). Or you implement that feature yourself and create a [pull request](https://help.github.com/articles/using-pull-requests/).