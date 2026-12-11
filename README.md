# Exp-04-Spring-Boot-with-REST-API-and-Hibernate-Integration

## AIM:
To develop a Spring Boot application to store and retrieve data from a Movies database using Object Relational Mapping (ORM) with Hibernate and expose it via REST APIs.

## ALGORITHM:
Create Spring Boot project with dependencies:

Spring Web

Spring Data JPA

H2 or MySQL Database

Configure application.properties with DB connection and JPA settings.

Create Movie entity with fields like id, title, genre, rating, and year.

Create MovieRepository interface extending JpaRepository.

Create MovieController to define REST endpoints for CRUD operations:

GET /movies

GET /movies/{id}

POST /movies

PUT /movies/{id}

DELETE /movies/{id}


## PROGRAM CODE (Main Files):
### application.properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
### Movie.java

@Entity
public class Movie {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
    private String genre;
    private int year;
    private double rating;

    // Getters and Setters
}
### MovieRepository.java
java
Copy
Edit
public interface MovieRepository extends JpaRepository<Movie, Long> {}
### MovieController.java
@RestController
@RequestMapping("/movies")
public class MovieController {
    @Autowired
    private MovieRepository repo;
```java
    @GetMapping
    public List<Movie> getAllMovies() {
        return repo.findAll();
    }

    @GetMapping("/{id}")
    public ResponseEntity<Movie> getMovieById(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    @PostMapping
    public Movie addMovie(@RequestBody Movie movie) {
        return repo.save(movie);
    }

    @PutMapping("/{id}")
    public ResponseEntity<Movie> updateMovie(@PathVariable Long id, @RequestBody Movie movieDetails) {
        return repo.findById(id).map(movie -> {
            movie.setTitle(movieDetails.getTitle());
            movie.setGenre(movieDetails.getGenre());
            movie.setYear(movieDetails.getYear());
            movie.setRating(movieDetails.getRating());
            return ResponseEntity.ok(repo.save(movie));
        }).orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteMovie(@PathVariable Long id) {
        return repo.findById(id).map(movie -> {
            repo.delete(movie);
            return ResponseEntity.ok().build();
        }).orElse(ResponseEntity.notFound().build());
    }
}

```

<img width="1414" height="751" alt="596627867-a4811106-56f1-4f5e-80b6-f9a309a95aa7" src="https://github.com/user-attachments/assets/86130851-c810-4b2d-b903-0ae1a51bcb1d" />

<img width="1397" height="825" alt="596628046-17cfeed4-9e5c-4492-a613-5e8b9f44a37e" src="https://github.com/user-attachments/assets/41798a37-40a8-482b-b36f-82bdf45e5209" />

<img width="1421" height="754" alt="596628233-b378b8d2-63ba-486e-8a5e-0644634cf9f7" src="https://github.com/user-attachments/assets/b4737e4b-6c5b-45e0-9e22-140591c40ff4" />

<img width="1425" height="730" alt="596628347-1b56a013-cde3-4a4e-ae7d-5ecbea292858" src="https://github.com/user-attachments/assets/8afd8086-907d-478c-8086-28fe062b7923" />


#RESULT

Thus, the Spring Boot application using Hibernate and REST APIs was successfully developed and executed for performing CRUD operations on the Movies database. The application successfully stores, retrieves, updates, and deletes movie records using Spring Data JPA and H2/MySQL database

