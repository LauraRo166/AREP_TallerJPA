# JPA Workshop

## AWS-CLI Primer Workshop

The AWS-CLI Primer Workshop documentation is located in the "First AWS-CLI Workshop - Logbook.pdf" 
file in this same repository.

## JPA

### Starting with Spring Initializer

1. Navigate to https://start.spring.io. This service pulls in all the dependencies you need for an application and does most of the setup for you.

2. Choose either Maven and the language you want to use.

3. Click Dependencies and select Spring Data JPA and then H2 Database.

4. Click Generate.

Download the resulting ZIP file, which is an archive of a web application that is configured with your choices.

![Spring Initializer](img/img.png)

### Define a Simple Entity
In this example, you store Customer objects, each annotated as a JPA 
entity. The following listing shows the Customer class 
(in src/main/java/com/example/accessingdatajpa/Customer.java):

````java
package com.example.accessingdatajpa;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Customer {

@Id
@GeneratedValue(strategy=GenerationType.AUTO)
private Long id;
private String firstName;
private String lastName;

protected Customer() {}

public Customer(String firstName, String lastName) {
this.firstName = firstName;
this.lastName = lastName;
}

@Override
public String toString() {
return String.format(
"Customer[id=%d, firstName='%s', lastName='%s']",
id, firstName, lastName);
}

public Long getId() {
return id;
}

public String getFirstName() {
return firstName;
}

public String getLastName() {
return lastName;
}
}
````

### Create Simple Queries
Create a repository interface that works with Customer entities as the 
following listing (in src/main/java/com/example/accessingdatajpa/CustomerRepository.java) shows:

````java
package com.example.accessingdatajpa;

import java.util.List;

import org.springframework.data.repository.CrudRepository;

public interface CustomerRepository extends CrudRepository<Customer, Long> {

List<Customer> findByLastName(String lastName);

Customer findById(long id);
}
````

### Create an Application Class
Spring Initializr creates a simple class for the application. The following listing shows the class that Initializr created for this example (in src/main/java/com/example/accessingdatajpa/AccessingDataJpaApplication.java):

````java
package com.example.accessingdatajpa;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class AccessingDataJpaApplication {

public static void main(String[] args) {
SpringApplication.run(AccessingDataJpaApplication.class, args);
}

}
````

Now you need to modify the simple class that the Initializr created 
for you. To get output (to the console, in this example), you need to 
set up a logger. Then you need to set up some data and use it to 
generate output. The following listing shows the finished 
AccessingDataJpaApplication class 
(in src/main/java/com/example/accessingdatajpa/AccessingDataJpaApplication.java):

````java
package com.example.accessingdatajpa;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class AccessingDataJpaApplication {

private static final Logger log = LoggerFactory.getLogger(AccessingDataJpaApplication.class);

public static void main(String[] args) {
SpringApplication.run(AccessingDataJpaApplication.class);
}

@Bean
public CommandLineRunner demo(CustomerRepository repository) {
return (args) -> {
// save a few customers
repository.save(new Customer("Jack", "Bauer"));
repository.save(new Customer("Chloe", "O'Brian"));
repository.save(new Customer("Kim", "Bauer"));
repository.save(new Customer("David", "Palmer"));
repository.save(new Customer("Michelle", "Dessler"));

      // fetch all customers
      log.info("Customers found with findAll():");
      log.info("-------------------------------");
      repository.findAll().forEach(customer -> {
        log.info(customer.toString());
      });
      log.info("");

      // fetch an individual customer by ID
      Customer customer = repository.findById(1L);
      log.info("Customer found with findById(1L):");
      log.info("--------------------------------");
      log.info(customer.toString());
      log.info("");

      // fetch customers by last name
      log.info("Customer found with findByLastName('Bauer'):");
      log.info("--------------------------------------------");
      repository.findByLastName("Bauer").forEach(bauer -> {
        log.info(bauer.toString());
      });
      log.info("");
    };
}

}
````

### Build an executable JAR

You can run the application by using `./mvnw spring-boot:run`

![Runimg.png](img/runimg.png)
