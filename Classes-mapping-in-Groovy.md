### 1. The issue 	
Objects represented with Map can be cast to Groovy classes. There is an issue with such casting: if you put keys to your map which are **NOT** represented with the class fields Groovy does not initialize the object but creates a proxy of the class instead. Also you do not get any errors. For more information: [casting issue](https://stackoverflow.com/questions/59423991/groovy-as-keyword-for-map-class-binding)

E.g.:
Map and class to be cast to:
<br>`//map`</br>
<br>`def bookMap = [id: 1, type: 'Book', state: 'NEW']`
<br>`...`
<br>`//class to be cast to`
<br>`class Book {`
<br>&nbsp; &nbsp; `Long id`
<br>&nbsp; &nbsp; `String type`
<br>`}`

For this case after such casting: `bookMap as Book` the **Book** object is creating but all fields will have **null** values because `state` property is missing in the class.

To avoid this issue the AST annotation can be used above the class: 
[MapConstructor](https://docs.groovy-lang.org/latest/html/documentation/core-metaprogramming.html#xform-MapConstructor): `@MapConstructor`

In case of appearing any keys in the map that are **NOT** represented with the class fields the exception will be thrown:
`error: org.codehaus.groovy.runtime.typehandling.GroovyCastException: Error casting map to groovy.examples.library.Book, Reason: null org.codehaus.groovy.runtime.DefaultGroovyMethods.asType(DefaultGroovyMethods.java:11819)`
	
### 2. Single object mapping
The example of correct mapping:
E.g.: class `BookSpecification` with **data** field:	
<br>`@MapConstructor`
<br>`class BookSpecification {`
<br>&nbsp; &nbsp; `Long id`
<br>&nbsp; &nbsp; `String key`
<br>&nbsp; &nbsp; `String name`
<br>&nbsp; &nbsp; `BookSpecificationData data`
<br>`}`

The same annotation should be set above the class which describes **data** field:
<br>`@MapConstructor`
<br>`class BookSpecificationData {`
<br>&nbsp; &nbsp; `Integer number`
<br>`}`

### 3. Lists of objects mapping
Also `@MapConstructor` annotation helps in casting list of objects with **post** attribute. In such case objects of the list are casting after the other fields. E.g.:
<br>`@MapConstructor(post = {dependencies = args?.dependencies?.collect { it as Dependency})`
<br>`class BookSpecification {`
<br>&nbsp; &nbsp; `Long id`
<br>&nbsp; &nbsp; `String key`
<br>&nbsp; &nbsp; `String name`
<br>&nbsp; &nbsp; `BookSpecificationData data`
<br>&nbsp; &nbsp; `List<Dependency> dependencies`
<br>`}`

where `Dependency`:
<br>`class Dependency {`
<br>&nbsp; &nbsp; `String dependencyType`
<br>&nbsp; &nbsp; `List<Map> dependencyIds`
<br>`}`

Also more complicated list with entities can be mapped and transformed in annotation. It helps to avoid many transformations in code and create new more useful and readable lists with specific or only necessary information. E.g.:
<br>`@MapConstructor(post = { authorInfoList = args?.authorsDetails?.collect { it -> it.info as AuthorInfo} })`
<br>`class BookSpecification`
<br>`......`
<br>`List authorsDetails = null`
<br>`List<AuthorInfo> authorInfoList`