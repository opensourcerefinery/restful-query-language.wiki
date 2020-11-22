Welcome to the restful-query-language wiki!

### Usage

Ability to build up complex queries that are still readable and work within the url context

### Example

Let say you need to build a restful endpoint for "birds" that you would like it to have defined acceptable filters.

The "birds" will have maybe a name, a color and a size. But the user of your api doesn't know the exact name, maybe its color and that it could be 1 of 2 sizes.

The bird you are looking for is an "American Robin", a red, Medium sized birder, found in North America

* Color: "Bue"
* Name: American Robin
* Size: Medium

`https://example.com/birds?name={"co":"American","ew":"Robin"}&size={"in":["medium","small"]}&pagination={"start":1,"limit":5}`




```
ParameterBag::fromArray(['page' => ['limit' => 2, 'start' => 1]])
```