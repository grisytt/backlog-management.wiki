## Project Requirements
This project aims to provide users with comprehensive backlog management tool, to help users sort out project details clearly, like project start date, estimated end date, specific project tasks, emergency level of each task, progress of each task, etc. Therefore, the project includes the basic requirements for the creating, retrieving, updating, deleting of projects and project tasks. Besides, we need to control access scope based on user permissions. For this security requirement, we use JSON Web Tokens (JWT) to authenticate users and share information.

## Test Tool
### 1. Unit test tool (JUnit)
JUnit is a unit testing framework for the Java language with its own JUnit extension ecosystem. Most Java development environments have integrated JUnit as a unit testing tool.
It is a regression testing framework written by Erich Gamma and Kent Beck. JUnit testing is a programmer's test, that is, a white-box testing tool, because the programmer knows how and what the software under test accomplishes.
### 2. Interface test tool (Postman)
Postman is designed for interface debugging/testing and can send almost all kinds of HTTP requests (GET, HEAD, POST, PUT, etc.) with any number of parameters and Headers. In addition, multiple authentication methods are supported: basic, digest, OAuth, etc. The received response can be syntax highlighted and formatted (JSON format, HTML format, etc.). Postman supports the creation of a use case set, automatically executes all the use cases in the use case set for the interface, and generates logs, that is, the automation of the interface test is realized, and it is a very practical debugging tool.
### 3. Functional testing tool (Selenium)
Selenium is a tool for web application testing. Selenium tests can be run directly in the browser, just like a real user. Supported browsers include IE, Firefox, Safari, Google Chrome, Opera, Edge, etc. The main functions of the Selenium tool include: testing compatibility with browsers - testing applications to see if they work well on different browsers and operating systems; testing system functionality - creating regression tests to verify software functionality and user requirements.
At the same time, selenium supports automatic recording of actions and automatic generation of test scripts in different languages such as .Net, Java, and Perl.

 
## Test Requirements
First of all, it is necessary to determine the test requirements, set the user story, give the acceptance criteria, and then carry out the unit test, interface test, UI test, respectively, and finally carry out the test analysis and write the result report. The test requirements are as follows:
### 1. User Management
1.1 User Registration
User Story: New users can register through their email address. Unregistered users cannot log in. Username needs to be a valid email address. Full name of users cannot be blank. Password must be at least 6 characters. Confirmed password must be the same as the password.
AC 1: Check the validation of the username (must be valid email address).
AC 2: Check if the current entered valid username has been registered.
AC 3: Check if the full name is blank.
AC 4: Check if the password is valid.
AC 5: Check if the confirmed password matches the password.

1.2 User Log in
User Story: The user can log in through the valid username and corresponding password.
AC 1: Check the validation of the username.
AC 2: Check if the password matches the username.


### 2. Project Management
2.1 Project Creation
User Story: After user log in, user can create new projects by setting Project Name, unique Project ID, Project Description. Also, user can choose to set the Start Date, Estimate End Date or not.
AC 1: Check the validation of the Project ID (must be 4 to 5 characters).
AC 2: Check if the current entered valid Project ID has been used.
AC 3: Check if the Project Name is blank.
AC 4: Check if the Project Description is blank.

2.2 Project Update
User Story: For an existing project, user can update all the information except for the unique Project ID.
AC 1: Check if the Project Name is blank.
AC 2: Check if the Project Description is blank.
AC 3: Update with wrong user (unit test, interface test).
AC 4: Update with wrong Project ID / Project ID doesn’t exist (unit test, interface test).

2.3 Project Retrieve
User Story: Find all the projects of the user’s account, or find projects by Project ID.
AC 1: Check if the Project ID exists (unit test, interface test).
AC 2: Check if the Project ID is in the user’s account (unit test, interface test).

2.4 Project Delete
User Story: User can delete any owned project in the account.
AC 1: Check if the Project ID exists (unit test, interface test).
AC 2: Check if the Project ID is in the user’s account (unit test, interface test).


### 3. Backlog Management (Project Task Management)
3.1 Project Task Creation
User Story: User can add project tasks for any project by describe the project task summary and acceptance criteria, and user can choose to set the priority of this task to LOW, MEDIUM, or HIGH, also choose to set the status of this task to “TO DO”, “IN PROGRESS”, or “DONE”. (Default setting is LOW and “TO DO”)
AC 1: Check if the project task Summary is blank.
AC 2: Check if the Acceptance Criteria is blank.

3.2 Project Task Update
User Story: User can update the information of existing project tasks.
AC 1: Check if the project task Summary is blank.

3.3 Project Task Retrieve
AC 1: Check if the project task ID exists (interface test).

3.4 Project Task Delete
User Story: User can delete any project task.
AC 1: Check if the project task ID exists and then delete it (interface test).


## Unit test design and execution
Using the JUnit method for unit testing, we mainly tested three classes: UserService, ProjectService, ProjectTaskService. The test scripts and results are as follows.
### 1. UserService class test script and results
1.1 CreateNewUserTest

![image](https://user-images.githubusercontent.com/105946195/185260356-f7419aec-0b97-491d-9498-3491534be0c2.png)

![image](https://user-images.githubusercontent.com/105946195/185260383-3e5d914a-1796-42d8-856a-d1e200391e40.png)

1.2 CreateRepeatedUserTest

![image](https://user-images.githubusercontent.com/105946195/185260642-85375d80-ec49-4aaa-a36a-53054a034904.png)

![image](https://user-images.githubusercontent.com/105946195/185260648-bd28bfb5-c825-4b86-b09a-4753502048db.png)

### 2. ProjectService class test script and results
2.1 CreateProjectTest

![image](https://user-images.githubusercontent.com/105946195/185260684-3657aac1-7f48-420d-9d21-1a6cc5475133.png)

![image](https://user-images.githubusercontent.com/105946195/185260699-78b39c8c-b531-4b1b-8b6e-517a3638442a.png)

2.2 CreateRepeatedProjectTest

![image](https://user-images.githubusercontent.com/105946195/185260735-bac2b133-6cb7-423f-a55f-2580b99068a4.png)

![image](https://user-images.githubusercontent.com/105946195/185260750-932d65a2-cfc2-4a27-a4be-39f029934701.png)

2.3 UpdateProjectTest

![image](https://user-images.githubusercontent.com/105946195/185260768-f4b7bbc9-01ee-4370-a27c-44b80fdce41a.png)

![image](https://user-images.githubusercontent.com/105946195/185260776-6ec7a465-d26b-4b2a-b5ef-eb5e50e31616.png)

2.4 UpdateProjectWithWrongUserTest

![image](https://user-images.githubusercontent.com/105946195/185260788-e05711ee-8495-4cc5-bcc5-b7e0aec83f03.png)

![image](https://user-images.githubusercontent.com/105946195/185260808-8aa7e3bd-a09c-4727-9e97-2e34ef0abc62.png)

2.5 FindProjectByIdentifierTest

![image](https://user-images.githubusercontent.com/105946195/185260827-18c60357-6104-4c78-ac32-c24dda9243cb.png)

![image](https://user-images.githubusercontent.com/105946195/185260837-706ac867-5fd0-423e-9dae-b02e59eb7b52.png)

2.6 FindProjectByIdentifierWithWrongUserTest

![image](https://user-images.githubusercontent.com/105946195/185260850-a528cb9c-733f-4ee2-bc24-cd85c08414b8.png)

![image](https://user-images.githubusercontent.com/105946195/185260861-7065795f-92bb-42c3-89cf-a95772e208ca.png)

2.7 FindProjectNotExistTest

![image](https://user-images.githubusercontent.com/105946195/185260870-e4a9ac94-4eea-4ed8-9fe6-051518bff171.png)

![image](https://user-images.githubusercontent.com/105946195/185260876-0ae9f590-bce1-47c1-92b0-84d32fbd8d93.png)

2.8 DeleteProjectNotExistTest

![image](https://user-images.githubusercontent.com/105946195/185260887-e392d6be-06da-4db9-8e1a-89540597b75e.png)

![image](https://user-images.githubusercontent.com/105946195/185260896-76b64cb5-6599-4d1d-ad6e-0fbe16c37954.png)

2.9 DeleteProjectNotInAccountTest

![image](https://user-images.githubusercontent.com/105946195/185260908-d7d09c17-452d-4692-aa47-1fdc3e28a5ca.png)

![image](https://user-images.githubusercontent.com/105946195/185260916-b4cb8903-8491-49f0-88ae-125437b22024.png)

2.10 DeleteProjectTest

![image](https://user-images.githubusercontent.com/105946195/185260936-46b4d6ba-24a8-4fd1-993d-adce8f9d1ea7.png)

![image](https://user-images.githubusercontent.com/105946195/185260948-649b7533-b1db-4ddd-a50d-25125242b65d.png)

### 3. ProjectTaskService class test script and results
3.1 AddProjectTaskTest

![image](https://user-images.githubusercontent.com/105946195/185261043-ca80536f-bfe4-4fa9-89fd-4c8571e8f09b.png)

![image](https://user-images.githubusercontent.com/105946195/185261048-8d6125c1-7f2e-4a44-b763-7ca3a4867f41.png)

3.2 UpdateByProjectSequenceTest

![image](https://user-images.githubusercontent.com/105946195/185261058-42f1fa84-9b8c-4eb7-9fe2-369af9d41dee.png)

![image](https://user-images.githubusercontent.com/105946195/185261068-d8305e0b-3bcd-4592-8cc4-885bdbb9d504.png)

3.3 FindBacklogByIdentifierTest

![image](https://user-images.githubusercontent.com/105946195/185261076-70e8c364-ab40-4681-882b-14fda5bb0c8b.png)

![image](https://user-images.githubusercontent.com/105946195/185261089-323a06c9-1209-4151-b208-03f4226af064.png)

3.4 FindProjectTaskBySequenceTest

![image](https://user-images.githubusercontent.com/105946195/185261105-a6846bcb-de99-4054-92a7-0eec2de9ba3c.png)

![image](https://user-images.githubusercontent.com/105946195/185261114-bba2ddba-f539-44ad-8360-50040c4762a5.png)

3.5 DeleteProjectTaskBySequenceTest

![image](https://user-images.githubusercontent.com/105946195/185261133-d3374a90-1374-476e-8923-b6d4d41d2550.png)

![image](https://user-images.githubusercontent.com/105946195/185261146-95bb0e60-c9fb-4110-a4ee-c17e828e2482.png)


## Interface test design and execution
Use the postman tool to test the interface. In this test, a full coverage interface test is carried out for all the interfaces in the server. This report displays the functional interface test scripts and results related to adding, deleting, updating, and retrieving the database. The results are as follows.

### 1. User Register
Test 1: Register successfully

![image](https://user-images.githubusercontent.com/105946195/185261290-4627c2cf-a8c0-443f-b469-87aff31bd917.png)

Test Body (raw JSON):
{
    "username": "userRegister@gmail.com",
    "fullName": "User Register Test",
    "password": "Aa1234567",
    "confirmPassword": "Aa1234567"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185261312-4edffad2-ae22-4e8d-a7a3-0f1721d7f94b.png)

Test 2: Username already exists

![image](https://user-images.githubusercontent.com/105946195/185261320-223a4e5b-2906-4fe6-bf95-62c766d765fb.png)

Test Body (raw JSON):
{
    "username": "userRegister@gmail.com",
    "fullName": "User Register Test",
    "password": "Aa1234567",
    "confirmPassword": "Aa1234567"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185261348-e989502a-f295-4d79-abe1-e1b1ecf0efe3.png)

Test 3: Invalid username (email format)

![image](https://user-images.githubusercontent.com/105946195/185261782-30b273fd-cdee-4246-9b39-29b20172de50.png)

Test Body (raw JSON):
{
    "username": "invalidEmail@.com",
    "fullName": "User Register Test",
    "password": "Aa1234567",
    "confirmPassword": "Aa1234567"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185261801-8b476e81-0212-4536-a584-cefc4c21bed3.png)

Test 4: Invalid password (at least 6 characters)

![image](https://user-images.githubusercontent.com/105946195/185261812-dcd461c4-9b54-472a-9d08-efe3e3f3c627.png)

Test Body (raw JSON):
{
    "username": "invalidPassword@gmail.com",
    "fullName": "User Register Test",
    "password": "12345",
    "confirmPassword": "12345"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185261823-f6917ddc-2a22-49be-b2a5-701d3dc34158.png)

Test 5: Password doesn’t match

![image](https://user-images.githubusercontent.com/105946195/185261835-78b65b20-5956-4ed4-96a0-05fba46ad9c0.png)

Test Body (raw JSON):
{
    "username": "invalidPassword@gmail.com",
    "fullName": "User Register Test",
    "password": "123456",
    "confirmPassword": "1234567"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185261841-245c0b31-ba4e-4823-87af-b651b3091276.png)

Test 6: Blank full name

![image](https://user-images.githubusercontent.com/105946195/185261847-ab6ed3e7-3b65-4df9-9ca7-eacedbb2b780.png)

Test Body (raw JSON):
{
    "username": "invalidFullName@gmail.com",
    "fullName": "",
    "password": "Aa1234567",
    "confirmPassword": "Aa1234567"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185261862-2f8a6bb6-273a-4b4a-91b4-615ee9ff04eb.png)


### 2. User Login
Test 1: Login successfully

![image](https://user-images.githubusercontent.com/105946195/185262002-395e83df-6631-4824-a526-e122e8082d17.png)

Test Body (raw JSON):
{
    "username": "userLogin@gmail.com",
    "password": "Aa1234567"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262018-e7ed058b-8c88-4435-a7f8-da8dea13652e.png)

Test 2: Invalid username or invalid password

![image](https://user-images.githubusercontent.com/105946195/185262033-7e3a78ba-496a-4450-96ea-941f7d3bdd1b.png)

Test Body (raw JSON):
{
    "username": "userLogin@.com",
    "password": "Aa1234567"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262045-56bae525-4fa2-4596-a2ea-933f280e33f7.png)


### 3. Create New Project
Test 1: Create successfully

![image](https://user-images.githubusercontent.com/105946195/185262064-ff518a1c-7504-4eb1-b439-ab119027025b.png)

Test Body (raw JSON):
{
    "projectIdentifier": "T001",
    "projectName": "T001",
    "description": "T001"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262077-bf781883-0e4f-44fe-a97e-44131175ceba.png)

Test 2: Invalid Project ID

![image](https://user-images.githubusercontent.com/105946195/185262092-744271d3-c671-4b47-b3ec-cf7019f460ec.png)

Test Body (raw JSON):
{
    "projectIdentifier": "Invalid",
    "projectName": "Invalid",
    "description": "Invalid"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262107-035173f2-041c-46a0-a477-30e33e6c6ca3.png)

Test 3: Blank project name or description

![image](https://user-images.githubusercontent.com/105946195/185262118-6f18bc64-ad30-4478-ab12-ff1d4649452a.png)

Test Body (raw JSON):
{
    "projectIdentifier": "T002",
    "projectName": "",
    "description": ""
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262136-826faff7-ef95-4896-a388-394b6edc50d9.png)

Test 4: Project ID already exists

![image](https://user-images.githubusercontent.com/105946195/185262151-56eb5664-b224-4cea-89ee-0ceafab2a29f.png)

Test Body (raw JSON):
{
    "projectIdentifier": "T001",
    "projectName": "T001",
    "description": "T001 already exists"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262165-26d784b7-7bf4-42ec-8912-18b93ed06cb8.png)

### 4. Update Project
Test 1: Update successfully

![image](https://user-images.githubusercontent.com/105946195/185262185-37c710a2-7ee8-4035-8f96-a27a64fe0ac1.png)

Test Body (raw JSON):
{
    "id": 159,
    "projectIdentifier": "T001",
    "projectName": "Update T001",
    "description": "Update T001"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262198-c6b03d4e-ca00-4e90-a02a-89d07102c1df.png)

Test 2: project ID doesn’t exist

![image](https://user-images.githubusercontent.com/105946195/185262209-4ff1b37d-8acc-4b17-909e-b3e46b29b1ec.png)

Test Body (raw JSON):
{
    "id": 159,
    "projectIdentifier": "T002",
    "projectName": "Update T002",
    "description": "Update T002"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262216-37973436-f326-494a-88c0-948bcd299117.png)

Test 3: project isn’t in current account

![image](https://user-images.githubusercontent.com/105946195/185262230-97fecb34-be45-4009-b699-2727c0c3d5f6.png)

Test Body (raw JSON):
{
    "id": 145,
    "projectIdentifier": "0711",
    "projectName": "Project 0711 not in this account",
    "description": "Project 0711 not in this account"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262246-6d30bda7-00d7-4de6-ab32-4519c4281864.png)

### 5. Retrieve projects
Test 1: Find project by project ID

![image](https://user-images.githubusercontent.com/105946195/185262262-60ad5738-94e8-485c-a3cf-b3f564abaf19.png)

Test Body (raw JSON): None
Response:

![image](https://user-images.githubusercontent.com/105946195/185262281-5e02487c-2629-486b-91f6-76fea9752f98.png)

Test 2: Find all projects in current account

![image](https://user-images.githubusercontent.com/105946195/185262286-cc838d3f-556a-4ca9-8d52-4027dbe4fccc.png)

Test Body (raw JSON): None
Response:

![image](https://user-images.githubusercontent.com/105946195/185262302-d92fbe9a-f471-498c-a478-d14c7d9db9c5.png)

Test 3: Project doesn’t exist

![image](https://user-images.githubusercontent.com/105946195/185262310-0e5ce09a-bb84-4a20-9424-7057ebd80c09.png)

Test Body (raw JSON): None
Response:

![image](https://user-images.githubusercontent.com/105946195/185262323-3c00dba8-47a0-4244-9625-175dbb78660b.png)

Test 4: Project not found in current account

![image](https://user-images.githubusercontent.com/105946195/185262340-44134790-401f-4289-8b26-e16591b9ecf6.png)

Test Body (raw JSON): None
Response:

![image](https://user-images.githubusercontent.com/105946195/185262353-eebe37de-7dd8-4b83-96ec-5c609f0deadd.png)

### 6. Delete Project
Test 1: Delete successfully

![image](https://user-images.githubusercontent.com/105946195/185262383-2c55d707-c7b6-4739-851e-b950fb0c6291.png)

Test Body (raw JSON): None
Response:

![image](https://user-images.githubusercontent.com/105946195/185262401-79285745-1f77-44cc-a6cc-9340c735ee23.png)

### 7. Add Project Task
Test 1: add successfully

![image](https://user-images.githubusercontent.com/105946195/185262420-a448419e-3657-440d-bcb5-1004c179329d.png)

Test Body (raw JSON):
{
    "summary": "add project task test"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262436-af84b1d4-af54-4b1e-9439-7f22e388e4f4.png)

Test 2: project doesn’t exist

![image](https://user-images.githubusercontent.com/105946195/185262442-dae86e40-08ce-48d2-848d-4202f646fbc8.png)

Test Body (raw JSON):
{
    "summary": "add project task test"
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262461-f54a49ed-34f9-458b-be27-a81879e97a36.png)

Test 3: Blank summary

![image](https://user-images.githubusercontent.com/105946195/185262473-cb73f733-a335-4782-9773-ddd4a13ede3e.png)

Test Body (raw JSON):
{
    "summary": ""
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262483-f851b459-3af6-4a9b-9d01-e864ea85572f.png)

### 8. Update Project Task
Test 1: Update successfully

![image](https://user-images.githubusercontent.com/105946195/185262501-8e84c3e0-9646-4086-8060-cb1f9912bef9.png)

Test Body (raw JSON):
{
    "id": 49,
    "summary": "Update Project Task Test",
    "acceptanceCriteria": "update successfully",
    "status": "DONE",
    "priority": 3
}
Response:

![image](https://user-images.githubusercontent.com/105946195/185262519-5b7d26ac-7750-43cb-aa26-d529a2b5fcbd.png)

### 9. Retrieve Project Task
Test 1: Find all project tasks by project ID

![image](https://user-images.githubusercontent.com/105946195/185262537-b8924347-bcb7-4ca8-ab99-120d6c2659c7.png)

Test Body (raw JSON): None
Response:

![image](https://user-images.githubusercontent.com/105946195/185262552-5519ae9a-d7e9-4d1f-906c-7fcd202077aa.png)

Test 2: Find all project tasks by sequence

![image](https://user-images.githubusercontent.com/105946195/185262560-10641068-2482-4919-9df0-d9fc1ac47f9c.png)

Test Body (raw JSON): None
Response:

![image](https://user-images.githubusercontent.com/105946195/185262574-caedd473-ea5e-42b4-80ff-6fd537be60d3.png)

### 10. Delete Project Task
Test 1: delete successfully

![image](https://user-images.githubusercontent.com/105946195/185262591-9de91165-033a-4a68-8093-5dcc1cca8f79.png)

Test Body (raw JSON): None
Response:

![image](https://user-images.githubusercontent.com/105946195/185262607-3393a0bd-21e1-47ee-ae4f-8aea4df52210.png)


## UI test design and execution
Use the selenium tool and the UFT tool for UI testing. Since the two tools use similar methods and test results are the same, only the scripts and results used by selenium are shown here. In this test, three functions of user management, project creating/ updating/ deleting, and backlog management were selected for UI testing. The test scripts and results are as follows:
### 1. User Management
Scripts:


    from selenium import webdriver
    from selenium.webdriver.common.by import By
    import time
    
    
    if __name__ == '__main__':
        chrome_options = webdriver.ChromeOptions()
        chrome_options.add_experimental_option('excludeSwitches', ['enable-automation'])
    
        # initialize
        browser = webdriver.Chrome(options=chrome_options)
        browser.maximize_window()
        browser.get("http://ppmtoolspringbootreact-env.eba-yzwvcxb3.us-east-1.elasticbeanstalk.com/")
        time.sleep(5)
    
        # register
        element_register = browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/div/a[1]')
        element_register.click()
        time.sleep(5)
    
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[1]/input').send_keys('UI TEST')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[2]/input').send_keys('ui_test@gmail.com')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[3]/input').send_keys('Aa1234567')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[4]/input').send_keys('Aa1234567')
        time.sleep(5)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/input').click()
        time.sleep(5)
    
        # Login
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[1]/input').send_keys('ui_test@gmail.com')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[2]/input').send_keys('Aa1234567')
        time.sleep(5)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/input').click()
        time.sleep(5)

Screenshot:

![image](https://user-images.githubusercontent.com/105946195/185263350-0f7b2427-f602-44fe-aaa3-70296848fc76.png)

![image](https://user-images.githubusercontent.com/105946195/185263396-81ca7eb7-0e6f-462c-96c4-8e406c94050c.png)

![image](https://user-images.githubusercontent.com/105946195/185263403-aaad931f-4cd2-47ae-9bad-08e62899b4bc.png)

![image](https://user-images.githubusercontent.com/105946195/185263410-59b734f8-9588-40dd-bc57-bcdf4f9f8b29.png)

### 2. Project Management
Scripts:


    from selenium import webdriver
    from selenium.webdriver.common.by import By
    import time
    
    
    if __name__ == '__main__':
        chrome_options = webdriver.ChromeOptions()
        chrome_options.add_experimental_option('excludeSwitches', ['enable-automation'])
    
        # initialize
        browser = webdriver.Chrome(options=chrome_options)
        browser.maximize_window()
        browser.get("http://ppmtoolspringbootreact-env.eba-yzwvcxb3.us-east-1.elasticbeanstalk.com/")
        time.sleep(3)
    
        # Login
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/div/a[2]').click()
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[1]/input').send_keys('ui@test.com')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[2]/input').send_keys('Aa1234567')
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/input').click()
        time.sleep(3)
    
        # create new project
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/a').click()
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[1]/input').send_keys('UI_Create_Project_Test')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[2]/input').send_keys('UI001')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[3]/textarea').send_keys('UI Test for creating new projects')
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/input').click()
        time.sleep(3)
    
        # project board
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/div/div/div/div[3]/ul/a[1]/li/i').click()
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="mobile-nav"]/ul[1]/li/a').click()
        time.sleep(3)
    
        # update project
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/div/div/div/div[3]/ul/a[2]/li').click()
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[1]/input').send_keys('Update Project UI Test')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[3]/textarea').send_keys('Update Project Description UI Test')
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/input').click()
        time.sleep(3)
    
        # delete project
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/div/div/div/div[3]/ul/a[3]/li').click()
        time.sleep(3)
        browser.switch_to.alert.accept()
        time.sleep(3)
    
Screenshot:

![image](https://user-images.githubusercontent.com/105946195/185263558-0b6dd9f9-60f8-400f-a504-5d75d54fecdd.png)

![image](https://user-images.githubusercontent.com/105946195/185263567-9bdc176e-6056-401c-840e-eaee77b71f0a.png)

![image](https://user-images.githubusercontent.com/105946195/185263583-f9b6f941-b690-4bf3-ac1c-e7a9c6c4ca3e.png)

![image](https://user-images.githubusercontent.com/105946195/185263588-e771b585-a1aa-4089-b1ba-8f0fa7a4e15a.png)

### 3. Backlog Management
Scripts:


    from selenium import webdriver
    from selenium.webdriver.support.select import Select
    from selenium.webdriver.common.by import By
    import time
    
    
    if __name__ == '__main__':
        chrome_options = webdriver.ChromeOptions()
        chrome_options.add_experimental_option('excludeSwitches', ['enable-automation'])
    
        # initialize
        browser = webdriver.Chrome(options=chrome_options)
        browser.maximize_window()
        browser.get("http://ppmtoolspringbootreact-env.eba-yzwvcxb3.us-east-1.elasticbeanstalk.com/")
        time.sleep(3)
    
        # Login
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/div/a[2]').click()
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[1]/input').send_keys('ui@test.com')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[2]/input').send_keys('Aa1234567')
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/input').click()
        time.sleep(3)
    
        # create new project
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/a').click()
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[1]/input').send_keys('Backlog UI Test')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[2]/input').send_keys('UI001')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[3]/textarea').send_keys('UI Test for backlog management')
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/input').click()
        time.sleep(3)
    
        # project board
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/div/div/div/div[3]/ul/a[1]/li/i').click()
        time.sleep(3)
    
        # add project task
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/a/i').click()
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[1]/input').send_keys('task1')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[2]/textarea').send_keys('add task successfully')
        priority_select = Select(browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[4]/select'))
        priority_select.select_by_index(2)
        status_select = Select(browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[5]/select'))
        status_select.select_by_index(2)
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/input').click()
        time.sleep(3)
    
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/a/i').click()
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[1]/input').send_keys('task2')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[2]/textarea').send_keys(
            'add the second task')
        priority_select = Select(browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[4]/select'))
        priority_select.select_by_index(1)
        status_select = Select(browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[5]/select'))
        status_select.select_by_index(1)
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/input').click()
        time.sleep(3)
    
        # update project task
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div[2]/div[2]/div[2]/a').click()
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[1]/input').send_keys('update task 1')
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[2]/textarea').send_keys('finish updating task 1')
        Select(browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[4]/select')).select_by_index(2)
        Select(browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/div[5]/select')).select_by_index(3)
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/form/input').click()
        time.sleep(3)
    
        # delete project task
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div[1]/div[2]/div[2]/button').click()
        time.sleep(3)
        browser.switch_to.alert.accept()
        time.sleep(3)
        browser.find_element(By.XPATH, '//*[@id="mobile-nav"]/ul[1]/li/a').click()
        time.sleep(3)
    
        # delete project
        browser.find_element(By.XPATH, '//*[@id="root"]/div/div/div/div/div/div/div/div/div[3]/ul/a[3]/li/i').click()
        time.sleep(3)
        browser.switch_to.alert.accept()
        time.sleep(3)

Screenshot:
