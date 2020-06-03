After seeding the database, try running this query - 
```graphql
query {
  Pathway(name: "React") {
    id
    name
    steps {
      id
      name
      isPathway
      pathway {
        id
        steps {
          name
        }
      }
    }
  }
}
```
Play around with it a bit. You can check the schema and the docs on the playground page itself.