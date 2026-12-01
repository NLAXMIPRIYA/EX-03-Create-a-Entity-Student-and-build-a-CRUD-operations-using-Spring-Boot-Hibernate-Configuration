# EXPERIMENT 3

## Title
Implementation of Student Entity and CRUD Operations Using Spring Boot, Hibernate, and MySQL

## Aim
To develop a Spring Boot application that performs CRUD (Create, Read, Update, and Delete) operations on student records using Spring Data JPA, Hibernate, and MySQL database.

## Software Requirements
- Java JDK 17
- IntelliJ IDEA
- Spring Boot
- MySQL Server
- MySQL Workbench
- Postman
- Maven

## Theory

**Spring Boot:** Spring Boot is a Java-based framework used to develop stand-alone and production-ready applications with minimal configuration.

**Hibernate:** Hibernate is an Object Relational Mapping (ORM) framework that maps Java objects to database tables and simplifies database operations.

**Spring Data JPA:** It simplifies database access by providing repository interfaces that perform common database operations without requiring extensive SQL code.

**MySQL:** MySQL is a relational database management system used to store and manage student records.

**CRUD Operations:**
1. Create – Insert a new student record.
2. Read – Retrieve existing student records.
3. Update – Modify an existing student record.
4. Delete – Remove a student record.

## Procedure

### Step 1: Create the MySQL Database

1. Open MySQL Workbench.
2. Connect to the local MySQL server.
3. Execute the following SQL commands:

```sql
CREATE DATABASE student_db;
USE student_db;
SHOW DATABASES;
```

### Step 2: Create the Spring Boot Project

1. Open Spring Initializr.
2. Configure the project using Maven and Java 17.
3. Set the project name as `student-crud`.
4. Add the following dependencies:
   - Spring Web
   - Spring Data JPA
   - MySQL Driver
5. Generate and open the project in IntelliJ IDEA.

### Step 3: Configure MySQL Connection

Add the following configuration to `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

Replace `YOUR_MYSQL_PASSWORD` with the local MySQL password.

### Step 4: Create the Student Entity

Create a package named `model` and a Java class named `Student.java`.

```java
package com.example.demo.model;

import jakarta.persistence.*;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String department;
    private int age;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getDepartment() {
        return department;
    }

    public void setDepartment(String department) {
        this.department = department;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }
}
```

The `@Entity` annotation identifies the class as a database entity. The `@Id` annotation specifies the primary key, and `@GeneratedValue` automatically generates unique IDs.

### Step 5: Create the Repository

Create a package named `repository` and an interface named `StudentRepository.java`.

```java
package com.example.demo.repository;

import com.example.demo.model.Student;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {
}
```

The repository extends `JpaRepository`, which provides built-in methods such as `save()`, `findAll()`, `findById()`, and `deleteById()`.

### Step 6: Create the REST Controller

Create a package named `controller` and a Java class named `StudentController.java`.

```java
package com.example.demo.controller;

import com.example.demo.model.Student;
import com.example.demo.repository.StudentRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Optional;

@RestController
@RequestMapping("/students")
public class StudentController {

    @Autowired
    private StudentRepository studentRepository;

    // CREATE
    @PostMapping
    public Student addStudent(@RequestBody Student student) {
        return studentRepository.save(student);
    }

    // READ ALL
    @GetMapping
    public List<Student> getAllStudents() {
        return studentRepository.findAll();
    }

    // READ BY ID
    @GetMapping("/{id}")
    public Optional<Student> getStudent(@PathVariable Long id) {
        return studentRepository.findById(id);
    }

    // UPDATE
    @PutMapping("/{id}")
    public Student updateStudent(@PathVariable Long id,
                                 @RequestBody Student studentDetails) {
        Student student = studentRepository.findById(id).orElseThrow();

        student.setName(studentDetails.getName());
        student.setAge(studentDetails.getAge());
        student.setDepartment(studentDetails.getDepartment());

        return studentRepository.save(student);
    }

    // DELETE
    @DeleteMapping("/{id}")
    public String deleteStudent(@PathVariable Long id) {
        studentRepository.deleteById(id);
        return "Student with ID " + id + " deleted successfully!";
    }
}
```

The REST controller handles HTTP requests and communicates with the repository to perform database operations.

### Step 7: Run the Application

1. Open the main Spring Boot application class.
2. Run the application.
3. Verify that the application starts successfully.
4. Hibernate automatically creates or updates the student table in MySQL because `ddl-auto` is configured as `update`.

### Step 8: Test CRUD Operations Using Postman

**1. Create a Student**

- Method: POST
- URL: `http://localhost:8080/students`
- Body → raw → JSON:

```json
{
    "name": "Priya",
    "department": "CSE",
    "age": 20
}
```


<img width="959" height="461" alt="image" src="https://github.com/user-attachments/assets/ac412035-8143-4869-a16e-2b6596d9aee9" />


**2. Retrieve All Students**

- Method: GET
- URL: `http://localhost:8080/students`



<img width="959" height="455" alt="image" src="https://github.com/user-attachments/assets/54f93550-f925-40b1-9d8d-a3f3850c332e" />


**3. Retrieve Student by ID**

- Method: GET
- URL: `http://localhost:8080/students/1`

<img width="959" height="437" alt="image" src="https://github.com/user-attachments/assets/40ad013f-65f5-4718-8239-31f2eda1c6d7" />


**4. Update Student Details**

- Method: PUT
- URL: `http://localhost:8080/students/1`
- Body → raw → JSON:

```json
{
    "name": "Priya",
    "department": "IT",
    "age": 21
}
```

<img width="954" height="461" alt="image" src="https://github.com/user-attachments/assets/80841c09-6b74-4fdd-9f98-321be413ef31" />


**5. Delete a Student**

- Method: DELETE
- URL: `http://localhost:8080/students/1`


<img width="959" height="429" alt="image" src="https://github.com/user-attachments/assets/67494be3-246a-449b-ac04-05267624ca04" />


### Step 9: Verify the Database

Open MySQL Workbench and execute:

```sql
USE student_db;
SELECT * FROM student;
```

The table displays the student records stored in the MySQL database.

<img width="616" height="129" alt="image" src="https://github.com/user-attachments/assets/65e4686e-1a83-4144-941e-480ff19d1354" />


## Result

Thus, a Spring Boot application was successfully developed to perform Create, Read, Update, and Delete (CRUD) operations on student records using Hibernate, Spring Data JPA, and MySQL. The operations were tested using Postman, and the records were verified in MySQL Workbench.
