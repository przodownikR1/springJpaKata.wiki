SQL logs answer on these questions :

1    What are slowest queries being executed?
2    What are the most frequent queries?
3    What is the amount of time spent generating primary keys?
4    Is there some data that could benefit from caching ?

Problem Id's generator: 

network round-trips are made to the database 

use the SEQUENCE strategy instead of AUTO: 

Avoid dirty checking : 
How to avoid dirty-checking?

In Spring business read only method ,  dirty-checking can be turned off like this:
	
@Transactional(readOnly=true)
public void someMethod() {
    ....
}

Problem : 
Operation on single object instead of set of objects 


for( Phone phone : user.getPhone() ) {

    phone.setIsActive(true);
    session.update(phone);
  }
}

Solution one : 
@NamedQueries({ 
  @NamedQuery(name = "markPhoneAsActive", 
  query = "UPDATE phones SET active = true WHERE user_id = :userId")
})
public class User {
}

Problem : Slow insert

Stateless sessions

Ommit first-level and second-level cache 
Collections are ignored when persisting.
Dirty checking is turn off
Hibernate event model not work
