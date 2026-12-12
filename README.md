
# Create a Movie Entity and Implement CRUD Operations Using Spring Boot with Hibernate Configuration

## 1. AIM

To create a Movie Entity and implement CRUD (Create, Read, Update, Delete) operations using Spring Boot, Hibernate ORM, Spring Data JPA, and MySQL database.

## 2. SOFTWARE REQUIREMENTS

- Java JDK 17
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL Database
- Maven
- Eclipse / IntelliJ IDEA
- Postman

## 3. ALGORITHM

1. Start the application.
2. Create a Spring Boot project with Spring Web, Spring Data JPA, and MySQL Driver dependencies.
3. Configure the MySQL database connection in the application.properties file.
4. Create a Movie Entity with movie ID, name, director, and rating.
5. Create a MovieRepository interface by extending JpaRepository.
6. Create a MovieController to handle REST API requests.
7. Implement the following CRUD operations:
   - Create: Add a new movie using POST.
   - Read: Retrieve all movies using GET.
   - Update: Modify movie details using PUT.
   - Delete: Remove a movie using DELETE.
8. Run the Spring Boot application.
9. Test all CRUD operations using Postman.
10. Stop the application.

## 4. PROCEDURE

1. Open Spring Initializr (https://start.spring.io/).
2. Select Maven as the project type.
3. Select Java as the programming language.
4. Add the required dependencies:
   - Spring Web
   - Spring Data JPA
   - MySQL Driver
5. Generate and import the project into Eclipse or IntelliJ IDEA.
6. Create a database named `moviedb` in MySQL.
7. Configure the database connection in `application.properties`.
8. Create the Movie Entity class with appropriate annotations.
9. Create the MovieRepository interface.
10. Create the MovieController class to implement CRUD operations.
11. Run the main Spring Boot application.
12. Test the APIs using Postman.

## 5. PROGRAM / CODE

### A. MovieApplication.java

```java
package com.example.movie;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MovieApplication {

    public static void main(String[] args) {
        SpringApplication.run(MovieApplication.class, args);
    }
}
```

### B. Movie.java (Entity)

```java
package com.example.movie.entity;

import jakarta.persistence.*;

@Entity
public class Movie {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    private String name;
    private String director;
    private double rating;

    public Movie() {
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getDirector() {
        return director;
    }

    public void setDirector(String director) {
        this.director = director;
    }

    public double getRating() {
        return rating;
    }

    public void setRating(double rating) {
        this.rating = rating;
    }
}
```

### C. MovieRepository.java

```java
package com.example.movie.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import com.example.movie.entity.Movie;

public interface MovieRepository
        extends JpaRepository<Movie, Integer> {

}
```

### D. MovieController.java

```java
package com.example.movie.controller;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import com.example.movie.entity.Movie;
import com.example.movie.repository.MovieRepository;

@RestController
@RequestMapping("/movies")
public class MovieController {

    @Autowired
    private MovieRepository repository;

    // CREATE
    @PostMapping
    public Movie addMovie(@RequestBody Movie movie) {
        return repository.save(movie);
    }

    // READ
    @GetMapping
    public List<Movie> getMovies() {
        return repository.findAll();
    }

    // READ BY ID
    @GetMapping("/{id}")
    public Movie getMovie(@PathVariable int id) {
        return repository.findById(id).orElse(null);
    }

    // UPDATE
    @PutMapping("/{id}")
    public Movie updateMovie(@PathVariable int id,
                             @RequestBody Movie movie) {

        Movie oldMovie = repository.findById(id).orElse(null);

        if (oldMovie != null) {
            oldMovie.setName(movie.getName());
            oldMovie.setDirector(movie.getDirector());
            oldMovie.setRating(movie.getRating());

            return repository.save(oldMovie);
        }

        return null;
    }

    // DELETE
    @DeleteMapping("/{id}")
    public String deleteMovie(@PathVariable int id) {
        repository.deleteById(id);
        return "Movie Deleted Successfully";
    }
}
```

### E. application.properties

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/moviedb
spring.datasource.username=root
spring.datasource.password=your_password

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

server.port=8080
```

### F. MySQL Database

```sql
CREATE DATABASE moviedb;
```

## 6. INPUT

### A. Create Movie (POST)

URL:
`http://localhost:8080/movies`

JSON Input:

```json
{
    "name": "Leo",
    "director": "Lokesh Kanagaraj",
    "rating": 8.5
}
```

### B. Read Movie (GET)

URL:
`http://localhost:8080/movies`

### C. Update Movie (PUT)

URL:
`http://localhost:8080/movies/1`

JSON Input:

```json
{
    "name": "Master",
    "director": "Lokesh Kanagaraj",
    "rating": 9.0
}
```

### D. Delete Movie (DELETE)

URL:
`http://localhost:8080/movies/1`

## 7. OUTPUT

### A. Create Movie Output

```json
{
    "id": 1,
    "name": "Leo",
    "director": "Lokesh Kanagaraj",
    "rating": 8.5
}
```

### B. Read Movie Output

```json
[
    {
        "id": 1,
        "name": "Leo",
        "director": "Lokesh Kanagaraj",
        "rating": 8.5
    }
]
```

### C. Update Movie Output

```json
{
    "id": 1,
    "name": "Master",
    "director": "Lokesh Kanagaraj",
    "rating": 9.0
}
```

### D. Delete Movie Output

```text
Movie Deleted Successfully
```

## 8. RESULT

Thus, the Movie Entity was successfully created and CRUD (Create, Read, Update, Delete) operations were implemented using Spring Boot, Hibernate Configuration, Spring Data JPA, and MySQL. All operations were tested successfully using Postman.
