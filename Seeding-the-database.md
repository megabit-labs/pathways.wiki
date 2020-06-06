Get the server up and running, go to the GraphQL playground (probably at 0.0.0.0:3003, if you did not change any settings, and run the following queries to seed the database - 

Run this command to create a simple Pathway for Nodejs, which has only simple steps (as in, no step is a Pathway itself)

```graphql
mutation {
  makePathway(
    name: "Nodejs",
    steps: [
      {
        name: "Step 1",
        difficulty: 1,
        index: 1,
        isPathway: false,
        content: "step 1 content right here bruh"
      },
      {
        name: "Step 2",
        difficulty: 3,
        index: 2,
        isPathway: false,
        content: "step 2 content right here bruh"
      }
    ]
  ) {
    status
    message
  }
}
```

Use the following query to find the `id` of the inserted pathway. Keep a note of this as you will need it to insert steps into the pathway.

```graphql
query {
  Pathway {
    id
  }
}
```

Next, run this query to create a ReactJS pathway, in which the first step is the Nodejs Pathway. Make sure you replace the `[NODE_PATHWAY_ID_HERE]` with the pathway ID of the Nodejs Pathway.

```graphql
mutation {
  makePathway(
    name: "React",
    steps: [
      {
        name: "Learn Nodejs",
        difficulty: 2,
        index: 1,
        isPathway: true,
        pathwayId: "[NODE_PATHWAY_ID_HERE]"
      },
      {
        name: "Learn JSX",
        difficulty: 3,
        index: 2,
        isPathway: false,
        content: "Some content about how to learn JSX"
      }
    ]
  ) {
    status
    message
  }
}
```

You can check out how to query your data [here](https://github.com/dush-t/pathways/wiki/Sample-Query).