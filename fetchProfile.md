@Entity
@FetchProfile(name = "all", 
fetchOverrides = {
@FetchProfile.FetchOverride(
entity = Customer.class, 
association = "orders", 
mode = FetchMode.JOIN)
@FetchProfile.FetchOverride(
entity = Order.class, 
association = "country", 
mode = FetchMode.JOIN)
})
public class Customer {
   @Id @GeneratedValue private long id;
private String name;
   private long customerNumber;
   @OneToMany private Set<Order> orders;
   // standard getter/setter
}

public class Customer {
   @Id @GeneratedValue private long id;
private String name;
   private long customerNumber;
   @OneToMany private Set<Order> orders;
   // standard getter/setter
}
Session session = ...;
session.enableFetchProfile( "all" );  // name matches @FetchProfile name