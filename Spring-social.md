Spring social is a separate project in Spring framework which enables us to provide our application with connections to the social networking websites like facebook and twitter. Facebook and twitter are called as Saas (Software-as-a-service) application since they are the service providers and our application is the service consumer. Our application is called the service consumer, because it uses the information of the user from the service provider. For example, a user from facebook can be registered with our application with the credentials of the facebook. Then our application can have access to the data of the user from the facebook. 
The key features of the spring social are:
A “connect framework” which handles the authorization and flow with the service providers.
A “connect controller” which handles the OAuth exchange between the service provider, our application and the user in the web application environment.
The “sign in” controller that allows the user to authenticate with our application.

To implement this spring social in our web application we need to add the following dependency in the pom.xml file.
This module helps us in having a social sign-in feature where the user can access our application using his Facebook credentials without having to create a separate account or going through the registration process. 
