### The issue 	
Objects represented with Map can be cast to Groovy classes. There is an issue with such casting: if you put entries to your map which are NOT represented with the class fields, Groovy does not initialize the object but creates a proxy of the class instead. For more information:

[httptackoverflow.com/questions/59423991/groovy-as-keyword-for-map-class-binding](https://stackoverflow.com/questions/59423991/groovy-as-keyword-for-map-class-binding)
	E.g.:
 	Map and class to be cast to:
//map
def bookMap = [id: 1, type: 'Book', state: 'NEW']
//class to be cast to
class Book {
    Long id
    String type
}
	In such case after such casting: `bookMap as Book` the **Book** object will be created but all fields will have **null** values, because `state` property is missing in the class.
	To avoid this issue the AST annotation can be used above the class: 
[MapConstructor](https://docs.groovy-lang.org/latest/html/documentation/core-metaprogramming.html#xform-MapConstructor)
`@MapConstructor`
	In case of appearing the entries in the map that are NOT represented with the class fields, the exception will be thrown:
`error: org.codehaus.groovy.runtime.typehandling.GroovyCastException: Error casting map to groovy.examples.library.Book, Reason: null org.codehaus.groovy.runtime.DefaultGroovyMethods.asType(DefaultGroovyMethods.java:11819)`
	
### Single object mapping
E.g.: class   BookSpecification with "data" field:	
@MapConstructor
class BookSpecification {
    Long id = null
    String key = null
    String name = null
    BookSpecificationData data = null
}
	The same annotation should be set above the class which describes "data" field:
@MapConstructor
class BookSpecificationData {
    Severity severity = null
}

Lists of objects mapping:

	Also  @MapConstructor annotation helps in casting list of objects with post attribute. In such case objects of the list are casting in the end of the constructor:
	E.g.
@MapConstructor(post = {involvedEntities = args?.involvedEntities?.collect { it as InvolvedEntity})
where InvolvedEntity:
class InvolvedEntity {
    String entityType
    List<Map> entityIds
}

	Also XM entities targets can be mapped and transformed in annotation. It helps to avoid many targets transformations and create new more useful and readable lists like children:
@MapConstructor(post = {
    children = args?.targets?.findAll { it.typeKey == 'SPEC.BI.NOTIFICATION.CHILDREN' }
            ?.collect { link -> link.targetas SpecBiNotification}
})
class SpecBiNotification
......
List targets = null
List<SpecBiNotification> children = null