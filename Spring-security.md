The first step in securing a web application using spring security is to create the spring security java configuration. The security dependency should be added to the pom.xml file in order to implement the security feature.

The annotation @EnableWebSecurity creates a Servlet filter known as SpringSecurityFilterChain which is responsible for all the security. There is no much code involved in this but it provides lot of features. The following are some of them.
Generates a login form
Imposes requirement for authentication to every URL in the application
Allows user with username and password to authenticate using form based authentication.
Allows the user to logout.
Prevents CSRF attack.
@EnableGlobalMethodSecurity annotation will help us in achieving security for all the methods in our application with java configuration.
