# **Description**

A question bank management system, allows a user to create different type of questions that will be stored in the system and as well import questions. Users will be to creates quizzes/tests from the questions that will be stored in the system and users will be able to rate/review questions. 

In creating the software system, flutter will be used as the framework which uses dart language. Flutter has fast rendering. It has one UI design and using a single code base has one user interface and can be used one both platforms which saves development time. 

GitHub will be used as the software configuration management software. The Kanboard on GitHub will be used as our scrum task board which shows our product backlog and the tasks and features to be completed.

For the global architecture, we will be the Representational State Transfer (REST) architecture style. Representational State Transfer standardizes web systems. The question bank management software system will be a web-based software system. 

For the flutter architecture, we will use a Model-View-Controller (MVC) architecture style, where the model manages the data and system logic, the view will present the model to the user and the controller accepts the user input and passes it to the model. In the model-view-controller architecture style, the components are separate and interact only through specific interfaces. So, the MVC style has low cohesion and allows the interface between data and the business logic and the user interface to communicate seamlessly. The MVC style is as well easy to modify. 

A design pattern method to be used for the importing of questions will be the, Template Method. The template method pattern allows for an algorithm skeleton to be defined in a superclass as a series of high-level steps, with the implementation of these steps defined in subclasses. 

Testing method that is used it vertical integration testing, which focuses on testing the user stories. Vertical Integration Testing, tests all the components needed to realize a particular user story. Using the user-acceptance tests, written in a Given-When-then form.  

# **Viewpoints: 4+1 Architectural View Model**

## **Development View**

### **Description**

This diagram describes the components used to make the systems functionality. The login component is an interface that will validate the user’s credentials and allow the user to login if successful. If the user has not registered to user the QBMS, an interface is provided to register the user. Once login the user will be provided with an interface with the option of creating a question to add to the question bank, provide feedback via a like/dislike system and simultaneously view the questions or logout. The create question option has an interface that will allow the user to either import a QTI file or manually enter a question. The view questions and feedback option will provide an interface for the user to like/dislike a question and view questions. The logout option will navigate the user back to the login page.

### **Diagram: Component Diagram**

![Component Diagram](https://user-images.githubusercontent.com/72755358/169698774-a8107783-e6b8-4687-b832-0d6ecfdc52b8.png)

## **Logic View**

### **Description**
The logic view is concerned with the functionality provided to the users. It will focus on decomposing of the system into a set of objects and classes. 
In the class diagram, the DataModel is an interface, and the database provides operations in the DataModel. In the User-Interface Presentation part, the abstracts for the different types of create questions is derived from the Question Interface.

### **Diagram: Class Diagram**

![Class_Diagram](https://user-images.githubusercontent.com/72755358/169711834-a537cbfb-8426-4f73-b69a-035359b7daee.jpeg)


## **Process View**

### **Description**

This activity diagram illustrates the basic interaction of the user with the system. Users will be given valid credentials with which they are expected to use to access the system by the system administrator. Only authorised users will be able to access the system. Upon login the user will be directed to the main menu. From here they can navigate to Create Question or View Question Bank, they can also log out from the main menu. Create questions allows the user to create a new question or import an existing question from an external source. View question bank will list all questions in the question bank. The user can then select a question to view more information and peer review the question using the like or dislike icons or leave a comment. Upon question selection the user can chose to export the question.

### **Diagram: Activity Diagram**

![Activity Diagram](https://user-images.githubusercontent.com/72755358/169690414-03ba4408-ebfb-4795-9d91-0e10b46c7dbe.jpg)

## **Physical View**

### **Description**
This deployment diagram illustrates the hardware and software components of the system. Our question bank management system will be accessible via a web browser. The flutter application will be hosted on a server along with the mySQL database.

### **Diagram: Deployment Diagram**

![Deployment Diagram](https://user-images.githubusercontent.com/72755358/169690438-add92e10-4f70-4daa-b6d1-e1ee681e2dc6.jpg)

## **Scenarios**

### **Description**

The scenarios view, also known as use-case view, will show the interaction between the user and the question bank system. In the question bank management system, a user will be able to, log-in to the system, create new different type of questions, view questions stored in the question bank and review (rate) questions when viewing the questions by clicking on a like/dislike icon, export selected questions from the question bank to a zip file and as well tag questions. The administrator will control access to the system, by controlling who is and who is not allowed to log-in into the system by the user's username and password. The database is where all the questions that are being created and imported are stored. When users are creating questions, a corresponding answer to the question will be provided by the user that is creating the question.


### **Diagram: Use-Case Diagram**
![Use-case drawio](https://user-images.githubusercontent.com/72755358/170884390-ed197ec4-b2ea-4ee3-9dfa-2d9d6bdfb36d.png)

