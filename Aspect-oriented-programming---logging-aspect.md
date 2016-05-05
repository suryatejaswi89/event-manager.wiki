ASPECT ORIENTED PROGRAMMING
Most of the applications have common cross-cutting concerns that are applicable to different types of objects and modules. In Object Oriented Programming, modularity of application is achieved by Classes whereas in Aspect Oriented Programming application modularity is achieved by Aspects and they are configured to cut across different classes. AOP takes out the direct dependency of cross-cutting tasks from classes that we can’t achieve through normal object oriented programming model. For example, we can have a separate class for logging but again the functional classes will have to call these methods to achieve logging across the application. 

Logging in spring framework:

The logging class in the spring project is defined as below. The regular class is annotated with the @Aspect annotation and spring follows the proxy based approach for implementing the aspect oriented programming which means that spring framework will create an object to implement the aspect concepts.
