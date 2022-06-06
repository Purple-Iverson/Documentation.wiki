# **Sprint 1 User Stories**

> The checked use stories are the accepted user stories

- [x] As an user, I can create new questions to add to the question bank.
  * User-Acceptance Test: Given that I am a log-in user, when I create a new question, the question will be stored in the system and I will be able to 
    view it.
  * Task: Create new question page 
  * Task: Add link from hub/menu to create new question page
  
- [x] As an user, I can view the hub/menu to see what I would like to do next.
  * User-Acceptance Test: Given that I am a log-in user, when I log-in, i will be redirected to the hub/menu. 
  * Task: Create hub/menu  
  
- [x] As an user, I can view/access questions in the question bank.
  * User-Acceptance Test: Given that I am a log-in user and I am on the menu/hub page, when I open the “Questions” page, then the system shows a list 
    of all questions that have been created/imported into the system. 
   
- [x] As an user, I want to log in with my username and password into the system to get access to the question bank system
  * User-Acceptance Test: Given that I am logged out of the system and I am on the Sign-in page, when I enter my username and password and click the login button, then the system will log me into the system and then shows the menu/hub page.
  * Task: Create log in UI
  * Task: Create way to log in  

# **Technical Requirements Sprint 1**

* View hub/menu
  * After log-in, get directed to a hub/menu with all the options (create, view, etc.)

* Log-in to the system 
  * To get access to the system, log-in to the system with username and password

# **Sprint 2 User Stories**

> The checked use stories are the accepted user stories

- [x] As an user, I want to create a multiple choice question to add variety and complexity to the tests and the type of questions in the system.
    * User Acceptance Test: Given that I am an a signed in user, when I create a new mcq question, the question will be stored in the system.
    * Task: Add create 'mcq' button to drop down menu
    * Task: Create page for multiple choice question 
- [x] As an user, I want to create an essay question to add variety and complexity to the tests and the type of questions in the system.
    * User Acceptance Test: Given that I am an a signed in user, when I create a new essay question, the question will be stored in the system. 
    * Task: Add create 'essay question' link to drop down menu
    * Task: Create page for essay question  
- [x] As an user, I want to create a text entry question to add variety and complexity to the tests and the type of questions in the system.
    * User Acceptance Test: Given that I am an a signed in user, when I create a new text-entry question, the question will be stored in the system. 
    * Task: Add create 'text entry question' link to drop down menu
    * Task: Create page for a text entry question  
- [x] As an user, I want to import questions from documents into the question management system to avoid having to recreate questions that already exist.
    * User Acceptance Test: Given that I am an a signed in user, when I import my question from the document, the question will be stored in the 
      system. 
    * Task: Create QTI files
    * Task: Create page for import questions
- [x] As an user, I want to login to the system to get access to question bank system
    * User Acceptance Test: Given that I enter a valid credentials, when I log in, the system will give me access
    * Task: Create a valid log-in user  
- [ ] As an user, I want to peer review questions (like/dislike) on the system to ensure that the questions on the system are of high quality/standard.
    * User Acceptance Test: Given that I am an a signed in user, when I review a question, the review will be saved in the system. 
    * Task: Create page for peer review

- [ ] As an authorised person (staff member), I want to track my activity (sessions) on the system to monitor my interaction with the system.

# **Technical Requirements Sprint 2**

* Log-in to system
  * Only a valid user that has access the system can access the system with their valid log-in credentials
   
* Create new question of different types
  * Going from the Hub/menu, to create question page, user will be able to add a new question from a drop-down menu of choice (Multiple-choice question, text-entry,       essay)

* Import question into the question bank
  * Going from the Hub/menu, user will be able to import a question into the question bank using CSV’s, QTI’s, Word Document, etc.

# **Sprint 3 User Stories**

> The checked use stories are the user stories that are completed

- [x] As a user, I want to see the peer reviews of a question that is stored in the question bank, to provide feedback on quality of questions.
    * User Acceptance Test: Given that I am a signed in user , when I view the question list, then I will be able to see the number of like/dislikes 
      reviews.
    * Task: Create icons for rating

- [x] As a user, I want to view questions that is stored in the question bank, to see the variety of questions and questions created.
    * User Acceptance Test: Given that I am a signed in user, when I click the view button from the hub/menu, then I will see all the questions that 
    are currently stored in the question bank.
    * Task: Add create 'view' button to hub/menu
    * Task: Create list view for view question
    
- [x] As a user, I want to create essay questions to be stored in the database, so that it can be used by users with access to question bank management system for test creation in the future. 
    * User acceptance Test: Given access to the database, when logging into the database, then I will see the question that was just created stored 
      in the database.
    * Task: When creating an essay question, log-in to the database to check it is being stored.
    * Task: Run required tests

- [x] As a user, I want to import questions to be stored in the database, so that it can be used by users with access to question bank management system for test creation in the future. 
    * User acceptance Test: Given access to the database, when logging into the database, then I will see the question that was just imported 
      stored in the database.
    * Task: When importing a question, log-in to the database to check it is being stored 
    * Task: Run required tests

- [ ] As a user, I want to create text-entry questions to be stored in the database, so that it can be used by users with access to question bank management system for test creation in the future. 
    * User acceptance Test: Given access to the database, when logging into the database, then I will see the question that was just created stored 
      in the database.
    * Task: When creating a text-entry question, log-in to the database to check it is being stored 
    * Task: Run required tests

# **Technical Requirements Sprint 3**

* View a question
  * Users should be able to view questions that is in the question bank 

* From the questions that is in the question bank, users may like/dislike the question 
  * To maintain the quality of the questions, and how useful a question and answer is, a user can like or dislike a question
  * This can be done by either a thumbs up icon (like) or thumbs down icon (dislike) 

* Completion of essay question
  * A user can see the complete creation of the essay question that was just created stored in the database

* Completion of import question
  * A user can see the complete creation of the import question that was just created stored in the database

# **Sprint 4 User Stories**

> The checked user stories are the accepted user stories

- [x] As a user, I want to comment on essay questions that are stored in the question bank, to be able to review the different type of questions and other users will be able to view it.
    * User Acceptance Test: Given access to the question bank management system, when logging in and clicking on view questions, then I will be able to 
      rate a question by clicking on the comment icon and commenting.  
    * Task: (On Scrum Task Board)
    
- [x] As a user, I want to tag a question when creating essay questions, to allow for searching for a specific topic easier in the future.
    * User Acceptance Test: Given access to the question bank management system, when logging in and creating an essay question, then I will be able to 
      tag a question by choosing already implemented tags or creating a new tag.
    * Task: (On Scrum Task Board)

- [x] As a user, I want to be able to export essay questions in XML file format from the question bank, to be able to use in other LMS platforms.
    * User Acceptance Test: Given access to the question bank management, when in view questions, then I will be able to select essay questions and 
      press export/download button.
    * Task: (On Scrum Task Board)

- [x] As a user, I want to like or dislike a question, so that other users will know how reliable the question is when they want to use questions in tests and quizzes.
    * User acceptance Test: Given access to the question bank, when I click on view questions, then next to each question I will be able to click the on-tap button to like or dislike the question.
    * Task: (On Scrum Task Board)

- [x] As a user, I want to be able to go back to the hub/menu after creating a question, so that I will be able to do other actions (such as, review or view) in the question bank system.
    * User acceptance Test: Given access to the question bank, when I create a question, then I will see a back button that when clicked on will take me back to the hub/menu.

- [ ] As a user, I want to create multiple-choice questions to be stored in the database, so that it can be used by users with access to question bank management system for test creation in the future. 
    * User acceptance Test: Given access to the database, when logging into the database, then I will see the question that was just created stored 
      in the database.
    * Task: When creating a multiple-choice question, log-in to the database to check it is being stored 
    * Task: Run required tests

- [ ] As a user, I want to create text-entry questions to be stored in the database, so that it can be used by users with access to question bank management system for test creation in the future. 
    * User acceptance Test: Given access to the database, when logging into the database, then I will see the question that was just created stored 
      in the database.
    * Task: When creating a text-entry question, log-in to the database to check it is being stored 
    * Task: Run required tests

# **Technical Requirements Sprint 4**

* Commenting for reviewing of questions
  * A user will be add a comment under a question

* Tagging an essay question
  * A user will be able to tag a question with a specific topic/name

* Export essay questions
  * A user will be able to export certain selected questions in zip file format

* Back button
  * A user must be able to go back to hub/menu after creating a question.