## Welcome to the Financial-Broker-Management wiki!

1. When to annotate a method (like `call()`) with `@ResponseBody` and when not.
This annotation returns a JSON response. When not present, the method `call()` tends to search for a webpage.

2. Spring security auto configuration can be skipped by `@SpringBootApplication(exclude = SecurityAutoConfiguration.class)`.

3. Spring JPA has implemented a few methods by itself, like `findAll()`, `findOne()`, `delete()` etc. They can be invoked once the repository is created by extending `JpaRepository` or `CrudRepository` or the like.  
Sample code as below :  
`public interface BrokerRepo extends JpaRepository<BrokerDetails, Long>{`  
    `     public BrokerDetails findByBrokerId(String brokerId);`   
`}`

4. If the methods provided as above do not serve the purpose, derived/custom/user-defined methods can be created in an easy fashion. Refer [this](https://www.baeldung.com/spring-data-derived-queries) page at baeldung.

5. `@SequenceGenerator` merely creates a sequence generator with specified name, but does not implement it. For implementation, it must be referred by the name given in previous step. [This](https://stackoverflow.com/a/2595194/1407752) answer gives more detail.

6. `@Formula` is only for transient values and is read-only. It can only be used to read values from an entity based on a formula and can't be used to write the value of a column based on other columns. Refer [this](https://vladmihalcea.com/how-to-map-calculated-properties-with-jpa-and-hibernate-formula-annotation/).