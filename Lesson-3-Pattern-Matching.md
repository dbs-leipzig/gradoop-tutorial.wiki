Have a look at the [Wiki pages of Gradoop - Query](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#keyedgrouping) for further details about this operator. There are several pre-defined [aggregations](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#aggregation) available.

### Task 1 - Friendship Graph
* Find all friends of John Jones (assuming that knowing someone is equal to a friendOf relationship)


<details>
  <summary>Solution</summary>

  ```java
      graph = graph.query(
      // add query string here
      "MATCH (p1:person)-[:knows]->(p2:person) WHERE p1.firstName=\"John\" AND p1.lastName=\"Jones\""
    ).reduce(new ReduceCombination<>());
  ```
</details>

### Task 2 - 


<details>
  <summary>Solution</summary>

  ```java
  graph = graph.callForGraph(
      new KeyedGrouping<>(
        Arrays.asList(GroupingKeys.label(), GroupingKeys.property("gender")),
        Arrays.asList(new Count(), new AverageProperty("age")),
        Arrays.asList(GroupingKeys.label(), GroupingKeys.property("classYear")),
        Arrays.asList(new Count())
      )
    );
  ```
</details>

### Task 3 - 

<details>
  <summary>Solution</summary>

  ```java
  graph = graph.callForGraph(
      new KeyedGrouping<>(
        Arrays.asList(GroupingKeys.label(), new GetYearOfDate<>()),
        Arrays.asList(new Count(), new MinProperty("age"), new MaxProperty("age")),
        Arrays.asList(GroupingKeys.label()),
        Arrays.asList(new Count())
      )
    );
  ```


  ```java
  private static class GetYearOfDate<V extends Vertex> implements KeyFunction<V, String> {

    @Override
    public String getKey(V vertex) {
      String dayOfWeek = "unknown";
      if (vertex.hasProperty("birthday")) {
        dayOfWeek = vertex.getPropertyValue("birthday").getDate().getDayOfWeek().name();
      }
      return dayOfWeek;
    }

   ...
  }
  ```
</details>