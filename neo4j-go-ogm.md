
## Overview

`neo4j-go-ogm` is a Golang object graph mapper for Neo4j. This object graph mapper provides developers a quick way to create, update, load and delete Neo4j database entities represented by Golang objects at runtime.

## Connecting to the database

```
//Set up the Session
var ogm = gogm.New("bolt://localhost:7687", "neo4j", "Pass1234")
var session, err = ogm.OpenSession(true /*AccessModeWrite*/)

if err != nil{
    //handle err
}
```
Since `neo4j-go-ogm` depends on the official Neo4j driver, you can also connect to a cluster. See [Neo4j driver](https://github.com/neo4j/neo4j-go-driver#connecting-to-a-causal-cluster)

## Using `neo4j-go-ogm` methods

All `neo4j-go-ogm` methods which take an `object` as a parameter expects the pointer to the pointer of that object. For example: if `actor` is a pointer to an instance of `Actor`, the `neo4j-go-ogm` methods such as: `Save()`, will expect `&actor` as a parameter. 

```
actor := &Actor{}
session.Save(&actor, nil)
```
If at anytime you're unsure about how to use a method, have a look at the extensive package test.


## Entities

The 2 database entities `Node` and `Relationship` can be represented by a Golang `struct` which embeds the `gogm.Node` and `gogm.Relationship` objects respectively. `gogm.Node` or `gogm.Relationship` **MUST** be embedded directly or indirectly on the first field of the `struct`.

### Nodes:

Nodes are `struct`s that embed `gogm.Node` directly or indirectly on the first field of the `struct`. 

**Labels:** By default, `neo4j-go-ogm` uses the object struct to determine the node labels. For example, `Person` will have a `Person` label while `Actor` will have `Actor:Person` label due to "inheritance".

```
type Person struct {
	gogm.Node
}

type Actor struct {
	Person
}
```

By using the `label` tag on the field embedding `gogm.Node` directly or indirectly, the default label can be overwritten. This tag can be used multiple times on this field. For example,

```
type Star struct {
	Actor `gogm:"label:SUPER,label:RICH"`
}
```

**Runtime managed labels:** Labels can also be managed at runtime. An slice of strings (`[]string`) property tagged with `label` can be used to manage the label of the node at runtime. This slice cannot contain any label which can be found in another node contained within the parent node. For example:

```
type Blog struct {
	gogm.Node
        Author  *Person
	Tags    []string  `gogm:"label"`
}
```

At runtime, on a create or update of an instance of `Blog`, the labels of the struct will be computed and combined with the values in the `Tags` field to form the final labels of the node instance. The `Tags` slice cannot contain a `Person` value at runtime.

### Relationships:

## Properties

### Mapped properties

### Dates

## Persistence events

## Custom queries





