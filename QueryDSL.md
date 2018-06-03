In order to be able to properly use QueryDSL, just after cloning this repo (or pulling branch after QueryDSL has been implemented), You have to perform following steps (assuming You're using JetBrains IntelliJ).

1. Clone repo (or pull newest branch)
2. Open `pom.xml` in IntelliJ as a Project
3. In maven console type following command: `mvn -X generate-sources`
4. After maven finish its job, verify that maven generated directory target\generated-source\...  where instead of `...` You should find appropriate directory structure reflecting Your entities packages
5. Go to IntelliJ top navigation bar and navigate to `File > Project Structure > Modules`. In the middle of the screen pane, drill down `target > generated-sources` (make sure, you've clicked exactly on the `generated-sources` and click `Mark as: Source` like on the screen below.
[[resources/images/queryDslManualScreen1.png]]  
6. To save changes click `OK` in IntelliJ.
---
From that moment all querydsl specific products (i.e. QEmployeeEntity.class) should not be considered by IntelliJ as non existent, as they were generated.

---
Implementation of QueryDSL in our Project has been done based on:
* [DZone QueryDSL Tutorial](https://dzone.com/articles/spring-data-series-part-3-typesafe-query)
* [Official QueryDSL site](http://www.querydsl.com)