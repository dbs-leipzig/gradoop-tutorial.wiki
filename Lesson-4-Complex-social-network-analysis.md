Have a look at the [Wiki pages of Gradoop](https://github.com/dbs-leipzig/gradoop/wiki/) for further details.

## Test Data Schema
![LDBC Schema](https://github.com/dbs-leipzig/gradoop-tutorial/blob/master/slides/data-schema.png)
> All labels start with a lowercase letter in our dataset, so please use 'person' instead of 'Person' in your tasks.

### Task  - Distribution of male and females students at the given universities.
* Create a graph that show how many males and females are studying at the universities contained in the test data

<details>
  <summary>Solution</summary>

  ```java
   graph = graph.vertexInducedSubgraph(new LabelIsIn<>(
      "person", "university"));

    graph = graph
      .query(
        "MATCH (p1:person)-[:studyAt]->(u:university)")
      .reduce(new ReduceCombination<>());

    // group on vertex and edge labels + count grouped edges
    LogicalGraph groupedGraph  = graph.callForGraph(
      new Grouping.GroupingBuilder()
        .setStrategy(GroupingStrategy.GROUP_COMBINE)
        .addVertexGroupingKey("gender")
        .addVertexGroupingKey("name")
        .useEdgeLabel(true).useVertexLabel(true)
        .addEdgeAggregateFunction(new Count())
        .build());
  ```
How many persons know him? Answer: 2
</details>

### Bonus - Playground
* Play around with the operators Gradoop offers to learn more about the possibilities of distributed graph analytics.
* Execute different Operators and Algorithms on Logical Graphs or Graph Collections.
* Take a look at our [publications](https://dbs.uni-leipzig.de/research/projects/gradoop) about Gradoop