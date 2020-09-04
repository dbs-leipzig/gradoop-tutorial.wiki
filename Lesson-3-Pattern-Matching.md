Have a look at the [Wiki pages of Gradoop - Query](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#gdl-pattern-matching-with-query) for further details about this operator.

## Test Data Schema
![LDBC Schema](https://github.com/dbs-leipzig/gradoop-tutorial/blob/master/slides/data-schema.png)
> All labels start with a lowercase letter in our dataset, so please use 'person' instead of 'Person' in your tasks.

### Task 1 - Friendship Graph
* Find all persons that know "John Jones".

<details>
  <summary>Solution</summary>

  ```java
    "MATCH (p1:person)-[:knows]->(p2:person) WHERE p2.firstName=\"John\" AND p2.lastName=\"Jones\""
  ```
How many persons know him? Answer: 2
</details>

### Task 2 - Locations
* Find all entities that are located in Bangkok

<details>
  <summary>Solution</summary>

  ```java
    "MATCH ()-[:isLocatedIn]->(c:city) WHERE c.name=\"Bangkok\""
  ```
</details>

### Task 3 - Construct
* Find all Persons that are creators of Posts located in "Senegal"
* Posts should not be in the result set (use construct pattern)
* See the documentation about construct pattern [here](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#construct-example) 

<details>
  <summary>Solution</summary>

  ```java
      "MATCH (p:person)<-[:hasCreator]-(:post)-[:isLocatedIn]->(co:country) WHERE co.name=\"Senegal\"",
      "(p)-[e_new:isLocatedIn]->(co)"
  ```
</details>