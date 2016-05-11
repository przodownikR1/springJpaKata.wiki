**Mapping on entity:**
`_ @NamedNativeQuery(name = "findPersonByfistName", query = "select * from Person where firstname = :firstName")_`

results error like :

`java.lang.ClassCastException: [Ljava.lang.Object; cannot be cast to pl.java.scalatech.domain.fetching.Person`
	`at pl.java.scalatech.exercise.nativeQuery.JpaNativeTest.shouldSqlQueryNativeNamedByFirstNameWork(JpaNativeTest.java:86)`

**solution :** 
**added to mapping statement** : _resultClass = Person.class_
	