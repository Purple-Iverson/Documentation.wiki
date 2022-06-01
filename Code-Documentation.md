# **User-interface**

The classes, CreateEssayQuestion, CreateMCQQuestion, CreateTextEntryQuestion, implements the class interface, Question. Each of these classes have one attribute type with a defaultValue. For the importing of a question feature, the class CreateQuestion will be part of the importing class page. The CreateQuestion will have three operations, one for each type of question. The user-interface will _**bind**_ _**(think of another word)**_ to the Business-Logic by having access to an importingStage interface which will have a QTI attribute. 

# **Business-Logic**

The business-logic is the domain of the system. The interface data model that is in the backend will also be in the backend and that is how the business-logic domain is connected to the backend. In the same aspect as the backend and business logic, same thing happens with the user-interface and the business logic domain, through an importing stage interface. Inside this domain, it counts two classes, HandInformation and AssessItem. The interface data model will implement the Assess Item and the Assess Item will implement the Hand Information. The connection between business-logic and the user-interface is that, the importing stage interface will implement the hand information class. 
# **Backend**

The backend will have a database service and a data model. The database service class is where all the questions imported and created will be stored. This class will have one attribute and one operation. The data_model class will have one attribute and one operation. The database service class will implement the datamodel interface class that is in the business-logic and backend, and so we will access the data model interface via the data model class in the backend. 