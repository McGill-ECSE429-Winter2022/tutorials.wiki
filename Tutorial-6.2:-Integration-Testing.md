# 1. Introduction to Spring Boot

**1. Spring Framework**

* The Spring framework provides comprehensive support for developing Java applications.
* Provides the plumbing
* OOP best practices built-in
* DRY Principle


**2. Why Spring Boot:**
* Supports rapid development 
* Removes boilerplate of application setup
* Many uses
* Cloud-native support, but also traditional
<br>

[Reference](https://spring.io/guides/gs/spring-boot/) to explore more on this topic. 

# 2. Integration Testing

The meaning of Integration testing is quite straightforward- Integrate/combine the unit tested module one by one and test the behaviour as a combined unit. The main function or goal of this testing is to test the interfaces between the units/modules.


### Testing Approaches:

**1. Bottom Up:** 

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/BottomUp.png" height="300">
</kbd>

**2. Top Down:**

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Top down.png" height="300">
</kbd>

# Integration Testing Against a Real Database

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Testing aginst Real db.png" height="350">
</kbd>


# 3. Integration Testing Against Services with Caching Support

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/TestingServices.png" height="370">
</kbd>

**Why Service Layer:**
* Separation of concern
* Loose coupling
* Orchestration
* Caching 

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/TestingCache.png" height="400">
</kbd>

# 4. IntegrationTesting Against a Web Controller 
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/TestingWebController.png" height="350">
</kbd>

**e.g: Steps for rest controller:**
* URL Mapping 
* Deserialize Input 
* Validate Input 
* Bussiness Logic
* Serialize Onput 
* Translate Exceptions
# 5. Integration Testing For a Client App
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/TestingWebClient.png" height="350">
</kbd>

# 6. Demo (Writing Integration Tests for Rest Service)

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/directory.png" height="400">
</kbd>

### Overview
Following is the order we do things in this guide:
<br>
* Bootstrap a project using Spring Initializr.
* Implement a Business Service for our API - StudentService.
* Implement the API - using StudentController. First, we implement the GET methods and then the POST methods.
* Write Integration Tests for our API.

### 1. Creating REST Services Application with Spring Initializr
Spring Initializr _[http://start.spring.io/](http://start.spring.io/)_ is great tool to bootstrap your Spring Boot projects.
<br>
<kbd>
_**image for spring analyzer**_
</kbd>
<br>
As shown in the image above, the following steps have to be done
<br>
* Launch Spring Initializr and choose the following:
  * Choose com.ECSE429.springboot as Group
  * Choose student services as Artifact
  * Choose the following dependencies
    * Web
    * Actuator
    * DevTools
* Click Generate Project.
* Import the project into Eclipse.

Please update your POM file with this sample [POM file](https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/pom-integration.xml).

### 2. Implementing Business Service for your Application
All applications need data. Instead of talking to a real database, we will use an ArrayList - kind of an in-memory data store.
<br>
A student can take multiple courses. A course has an id, name, description and a list of steps you need to complete to finish the course. A student has an id, name, description and a list of courses he/she is currently registered for. We have StudentService exposing methods to
<br>
* **public List<Student> retrieveAllStudents()** - Retrieve details for all students
* **public Student retrieveStudent(String studentId)** - Retrieve a specific student details
* **public List<Course> retrieveCourses(String studentId)** - Retrieve all courses a student is registered for
* **public Course retrieveCourse(String studentId, String courseId)** - Retrieve details of a specific course a student is registered for
* **public Course addCourse(String studentId, Course course)** - Add a course to an existing student

Refer to these files at the bottom of the article for exact implementation of the Service <kbd>StudentService</kbd> and the model classes <kbd> Course </kbd> and <kbd>Student</kbd>.
<br>
* src/main/java/com/ECSE429/springboot/model/Course.java
* src/main/java/com/ECSE429/springboot/model/Student.java
* src/main/java/com/ECSE429/springboot/service/StudentService.java

[github](https://github.com/neeraj587/Integration-Test) for the source code.

### 3. Adding a Couple of GET Rest Services

The Rest Service <kbd>StudentController</kbd> exposes a couple of get services.

* <kbd>@Autowired private StudentService studentService</kbd> : We are using Spring Autowiring to wire the student service into the StudentController.
* <kbd>@GetMapping("/students/{studentId}/courses")</kbd>: Exposing a Get Service with studentId as a path variable
* <kbd>@GetMapping("/students/{studentId}/courses/{courseId}")</kbd>: Exposing a Get Service for retrieving specific course of a student.
* <kbd>@PathVariable String studentId </kbd>: Value of studentId from the uri will be mapped to this parameter.

[github](https://github.com/neeraj587/Integration-Test) for the source code.

### 4. Integration Testing the Get Rest Service

When we are writing an integration test for a rest service, we would want to launch the entire spring context.

* <kbd>@SpringBootTest(classes = StudentServicesApplication.class, webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)</kbd> : Launch the entire Spring Boot Application on a Random Port
* <kbd>@LocalServerPort private int port;</kbd>: Autowire the random port into the variable so that we can use it to create the url.
* <kbd>createURLWithPort(String URL)<kbd>: Utility method to create the url given an uri. It appends the port.
* <kbd>HttpEntity<String> entity = new HttpEntity<String>(null, headers);<kbd>: We use entity so that we have the flexibility of adding in request headers in future.
* <kbd>restTemplate.exchange(createURLWithPort("/students/Student1/courses/Course1"),HttpMethod.GET, entity, String.class)</kbd>: Fire a GET request to the specify uri and get the response as a String.
* <kbd>JSONAssert.assertEquals(expected, response.getBody(), false)</kbd>: Assert that the response contains expected fields.

[github](https://github.com/neeraj587/Integration-Test) for the source code.
<br>
Now run and test the service.