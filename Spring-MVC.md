MVC is a three-tier design pattern which is introduced as a solution to separate application’s concerns. Model represents the objects that holds the data, View represents the visualization of the data in the model and controller is responsible for the data flow between the model and view and also it changes the view based on the changes in the model. The key design principle behind this pattern in “Open for extension, Closed for modification.”

The Spring Web model-view-controller (MVC) framework is designed around a Dispatcher Servlet that dispatches requests to handlers, with configurable handler mappings, view resolution, locale and theme resolution as well as support for uploading files. The default handler is based on the @Controller and @RequestMapping annotations, offering a wide range of flexible handling methods. 

Spring's view resolution is extremely flexible. A Controller is typically responsible for preparing a model Map with data and selecting a view name but it can also write directly to the response stream and complete the request. You can integrate directly with template based rendering technologies such as JSP, directly generate XML, JSON and many other types of content. 

Spring is also a request driven and designed around a central Servlet that sends the requests to controllers and helps in facilitating the development of web applications like other MVC frameworks. The central servlet of the Spring MVC is called Dispatcher Servlet which is completely integrated with the Spring Ioc Container and therefore allows to use every other feature of the Spring. 

Spring has an annotation based programming model for MVC controllers that uses annotations such as @RequestMapping, @RequestParam , @ModelAttribute, etc.,. Controllers implemented in this style do not have to extend specific base classes or implement specific interfaces. 

@RestController annotation indicates that a particular class acts as a rest controller. Spring uses the @RequestMapping annotations to map URL onto an entire class or a particular handler method.

The following is the code snippet for the hall controller class. 
@RestController - Defines the roles of the class as rest controller. 
@RequestMapping (“/api”) - Helps dispatcher servlet in identifying the handler methods by matching the URI pattern.

We can look at a request from the user and how the controller handles the response which will give us a basic idea of how rest controller in MVC works.
