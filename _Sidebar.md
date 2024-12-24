## Features  


- **Task Management**: Add, view, update, and delete tasks.  
- **Spring Boot Integration**: Built on the Spring Boot framework for robust backend support.  
- **MVC Architecture**: Adheres to the Model-View-Controller design pattern.  


## Getting Started  


### Prerequisites  


Ensure you have the following installed:  


- **Java 11 or later**  
- **Maven**  
- **Spring Boot**  

### Installation 


1. Clone the repository:  
   ```bash
   git clone https://github.com/your-username/myfirstwebapp.git
   cd myfirstwebapp
2. Build the project using Maven:
	```bash
	./mvnw clean install
3. Run the application:
	```bash
	./mvnw spring-boot:run

The application should now be running at http://localhost:8080.

## Key Files  
```plaintext

- **`pom.xml`**: Contains project dependencies and configurations.  
- **`application.properties`**: Central configuration file located in the `src/main/resources/` directory.  
- **Controllers and Services**: The business logic and application flow can be found in the `java/com/todlist/springboot/myfirstwebapp/` directory.  
