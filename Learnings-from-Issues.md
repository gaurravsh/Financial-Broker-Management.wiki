## Welcome to the Financial-Broker-Management wiki!

As I progressed towards building this project, I faced issues and learnt new things. They all are enlisted below.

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

7. H2 db initialization is not trivial. It comes with its own configuration, as on [this](https://docs.spring.io/spring-boot/docs/2.1.6.RELEASE/reference/html/howto-database-initialization.html) page. Once you start overriding the auto-config, `@GeneratedValue` stops working because now Spring does not create the sequence generator automatically for you.

8. JSON response was sent to a jsp page and was then iterated through `<c:forEach>` loop to display it in form of a table.

9. If a URI (like `/addUser`) has both `@GetMapping` and `@RequestMappping`, the `@GetMapping` would override the other one if a GET request is made. More than one `@GetMapping`, `@PostMapping` or such for same URI would throw error because of ambiguity.

10. `UserDetails` and `BrokerDetails` have a *many-to-one* relationship (many *users* can have the same *broker*). This was implemented by `@ManyToOne`.  
Now I want to delete a *broker* and all *users* added by him in a cascading manner. This was not allowed because `@ManyToOne` was having a unidirectional relationship from *UserDetails* to *BrokerDetails*. To achieve this, one has to do a similar mapping in *BrokerDetails* table too, to refer all the associated *UserDetails*. `@OneToMany` mapping helps in this case.

11. AWS : Security Groups are tricky. Learn and implement them with care. I was connecting to RDS (MySQL) using MySQL Workbench of my local machine, and then I learnt about it.

12. Default schema can be provided by appending it at the end of Jdbc connection URL as 
`spring.datasource.url=jdbc:mysql://database-mysql.rds.amazonaws.com:3306/fin-broker` for the schema *fin-broker*.

13. Learnt how loggers work with Spring. [Stackify](https://stackify.com/logging-logback/) has given good insight. `logback.xml` should have only one `root` element.

14. Setting up *java8* on AWS EC2 instance. There was *java7* installed by default and there were configuration changes to install *java8*.