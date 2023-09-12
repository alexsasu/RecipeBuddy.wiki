## General description:

RecipeBuddy is a platform that connects novice cooks with experienced mentors who can provide guidance and support as they learn to cook. The website features user profiles split into two types: trainees, mentors; cooking courses created by mentors, a recipe database as well as a subscriptions system for courses.

## Software architecture:

The website is built using a Java/Spring backend, an Angular frontend, and a relational database.

#### Backend:
* Java and Spring framework are used to build the backend of the website
* It uses the Controller-Service-Repository pattern for an efficient separation of concerns
![soc](https://user-images.githubusercontent.com/87432371/215007985-9baf98f5-be7a-41c1-8fed-fb9407e7eb2d.jpg)
* It handles user authentication and authorization, as well as handles all requests from the frontend
* It uses Hibernate as the ORM (Object-Relational Mapping) to communicate with the database
* Role-based access control is implemented to limit user capabilities: mentors can both manage courses and interact (view, subscribe) with them, whereas trainees can only interact with courses

#### Frontend:
* Angular builds the user-facing portion of the website
* It handles user authentication, it displays and manages course, recipe, and user information, and it allows users to subscribe/unsubscribe to/from courses
* It communicates with the backend via RESTful web services

#### Database:
* The relational database PostgreSQL is used as the database for the website
* The database stores user profiles, course information, recipe information, and subscription information

#### Security:
* Passwords are hashed and salted before being stored in the database, using the BCrypt library

#### Scalability and Performance:
* Caching is implemented to improve performance and reduce load on the database
* The site is tested and optimized for performance to ensure a fast and responsive user experience

#### Build Management:
* Maven is used as the build management tool to manage dependencies and the build process

#### Testing and Deployment:
* Unit testing is used to test the website's functionality and ensures a high level of reliability
* Continuous integration ensures that new code is built properly and passes tests, before reaching the website

#### Main Quality Attributes:
* Performance: The website is fast and responsive to users, providing a seamless experience when navigating through the pages and interacting with the features
* Usability: The website is easy to navigate and understand for trainees, mentors, as well as guests, providing a clear and intuitive interface
* Accessibility: All the contents of the website are accessible for free

> The reason for choosing these as our main quality attributes is that we want our website to be as stress-free to interact with as possible, so that all kinds of audiences (people of all ages, with or without disabilities) may be encouraged to expand their cooking knowledge, while not being limited by technical or monetary details. Thus, the stakeholders towards which these attributes are targeted: guests, trainees, mentors; are able to leisurely interact with and manage: courses, recipes, subscriptions, their profile page.

#### Tactics used to satisfy QA:
* Using GitHub as our chosen version control platform, which enables all members of the team to efficiently interact with each other and bring updates to the application
* Using IntelliJ and Visual Studio Code as our preferred IDEs, for efficiently writing optimal code
* Unit tests for courses, recipes, subscriptions, and users
  * These tests are automatically checked, through the use of a CI pipeline integrated into the GitHub repository of the application, with the help of GitHub Actions
* Manual testing for all components of the website

#### Architectural Patterns:
* Model-View-Controller (MVC) pattern: this pattern was used in order to clearly separate the application logic into three interconnected components: the model, representing the data and business logic; the view, representing the user interface; and the controller, which handles communication between the model and the view
![800px-MVC-Process svg](https://user-images.githubusercontent.com/87432371/215011463-467629ce-1e07-484d-9b6c-41151ac91097.png)
* Object-Relational Mapping (ORM) pattern: this pattern maps the objects in the application to the relational database tables and allows for easy communication between the two
* Representational State Transfer (REST) pattern: this pattern creates a web service that exposes a set of resources that can be manipulated using standard HTTP methods (GET, POST, PUT, DELETE)

#### Application Structure:
![Functional decomposition](https://user-images.githubusercontent.com/87432371/215803320-1bbc5da4-9bdd-46b0-923b-c69cb2d872f7.png)

#### Application Flow ([link](https://user-images.githubusercontent.com/87432371/215803197-c1f19182-56d5-40cf-97b6-2cf10d7d3048.png)):
![Activity diagram new](https://user-images.githubusercontent.com/87432371/215803197-c1f19182-56d5-40cf-97b6-2cf10d7d3048.png)
