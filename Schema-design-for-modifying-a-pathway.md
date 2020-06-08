The `modifyPathwaySteps` defines an easy way to modify the steps of an existing pathway through three logical operations,
1. Create new steps
2. Change properties of existing steps
3. Delete steps

These operations are performed by the same API, but our mutually exclusive. The API can be used to perform only one of these operations at one time. It checks `createSteps`, `updateSteps`, `deleteSteps` in that order and tries to perform whichever is the first non-empty argument.

```graphql
    modifyPathwaySteps(
        id: String
        createSteps: [StepPayload]!
        updateSteps: [StepPayload]!
        deleteSteps: [StepPayload]!
    ): StatusMessage
```
***

After [Seeding the database](https://github.com/dush-t/pathways/wiki/Seeding-the-database) you can try out the following queries. Remember to change the `PATHWAY_ID` and `STEP_ID`.

### Add new steps
```graphql
mutation {
  modifyPathwaySteps(
    id:"<PATHWAY_ID>",
    createSteps:[
      {
        name: "Step 4",
        difficulty: 1,
        index: 4,
        isPathway: false,
        content: "step 1 content right here bruh"
      },
      {
        name: "Step 5",
        difficulty: 3,
        index: 5,
        isPathway: false,
        content: "step 2 content right here bruh"
      }
    ],
    updateSteps: [],
    deleteSteps: [],
  ) {
    status,
    message
  }
}
```
***

### Modify existing steps
```graphql
mutation {
  modifyPathwaySteps(
    id:"<PATHWAY_ID>",
    createSteps: [],
    updateSteps:[
      {
        id: "<STEP_ID>",
        name: "Step 4 -> 11",
        difficulty: 1,
        index: 10,
        isPathway: false,
        content: "step 1 content right here bruh"
      },
      {
        id:"<STEP_ID>",
        name: "Step 5 -> 13",
        difficulty: 3,
        index: 11,
        isPathway: false,
        content: "step 2 content right here bruh"
      }
    ],
    deleteSteps: [],
  ) {
    status,
    message
  }
}
```
***

### Delete existing steps
```graphql
mutation {
  modifyPathwaySteps(
    id:"<PATHWAY_ID>",
    createSteps: [],
    updateSteps: [],
    deleteSteps:[
      {
        id: "<STEP_ID>",
        name: "Step 4 -> 11",
        difficulty: 1,
        index: 10,
        isPathway: false,
        content: "step 1 content right here bruh"
      },
    ],
  ) {
    status,
    message
  }
}
```