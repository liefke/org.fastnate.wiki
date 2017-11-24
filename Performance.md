# Comparing performance of Hibernate and Fastnate

We've have written a [small test](https://github.com/liefke/org.fastnate/blob/master/fastnate-generator/src/test/java/org/fastnate/generator/test/performance/PerformanceTest.java) to demonstrate the performance boost you can achieve when using Fastnate.

The results are quite impressive:

![Comparison chart](performance.png "Comparison chart")

|Mode                |    H2|PostgreSQL|Oracle|  MySQL|
|--------------------|-----:|---------:|-----:|------:|
|Hibernate           |28.03s|    85.38s|85.98s|559.38s|
|Fastnate / SQL      | 5.61s|    45.01s|67.44s| 22.24s|
|Fastnate / Connected| 4.47s|    36.70s|30.40s| 24.11s|
|Fastnate / Bulk*    |      |     5.15s|      |       |

_*_ The Bulk mode is currently only available for PostgreSQL.

The results were measured on a Intel Core i7 2620M with a Samsung SSD 840 Pro. Hibernate 5.0.7, Fastnate 1.4.0 and the following parameters were used:

    -Dfastnate.test.performance.max.depth=6 -Dfastnate.test.performance.size=100 -Dfastnate.test.performance.rounds=50
    
Hibernate was run "standalone", without any second level cache or other transaction features. In an JEE application server like WildFly the difference between Hibernate and Fastnate is even much higher.

Fastnate had to write about 265,000 SQL statements (depending on the dialect), which should be a good measurement for your projects.

