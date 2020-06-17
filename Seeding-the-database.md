Get the server up and running, go to the GraphQL playground (probably at 0.0.0.0:3003, if you did not change any settings, and run the following queries to seed the database. You will need `apoc` to run these queries, if you are using `docker-compose` it will be included. However if you are using neo4j locally, follow this [answer](https://stackoverflow.com/a/56227465/7588896) to install `apoc`.

The mutations for creating content and pathways is necessarily decoupled. So first create some content. If you get an error check on [#18](https://github.com/dush-t/pathways/pull/18) which is yet to be merged.
```graphql
mutation {
  createUpdateContent (id: "Best", title: "Spirited Away", content: "Chihiro")
  {
    status,
    message,
  }
}
```
Similarly make more content if needed. Now create a pathway with the content.

```graphql
mutation {
  createUpdatePathway(
    id:"Art",
    name:"Ghibli Starter pack",
    steps: [
      {
        id:"Step_0_987",
        name:"Essential",
        time: 3,
        index: 0,
        isPathway:false,
        typeId:"Best"
      }
    ]
  ) {
    status,
    message
  }
}
```
Now create a pathway using the previous pathway as content.

```graphql
mutation {
  createUpdatePathway(
    id:"Art-redefined",
    name:"Ghibli Advanced pack",
    steps: [
      {
        id:"Step_0_123",
        name:"Basics",
        time: 9,
        index: 0,
        isPathway:true,
        typeId:"Art"
      }
    ]
  ) {
    status,
    message
  }
}

```