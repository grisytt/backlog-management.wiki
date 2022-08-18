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

![image](https://user-images.githubusercontent.com/105946195/185476666-e7cc997d-2c00-4f3c-b676-fcc60b1c2be8.png)

![image](https://user-images.githubusercontent.com/105946195/185476678-4c75baf7-16ec-4bc2-868d-2f52ed0ae9d7.png)

![image](https://user-images.githubusercontent.com/105946195/185476691-d2dab6ed-e0bf-4d4d-99e6-c0c890b80ab1.png)

![image](https://user-images.githubusercontent.com/105946195/185476727-77cd500d-92de-4ebb-94bd-50b98bf23740.png)

![image](https://user-images.githubusercontent.com/105946195/185476739-068d070f-0939-44c1-9c99-8117246ebc38.png)

![image](https://user-images.githubusercontent.com/105946195/185476763-68de72b4-1bcb-47c8-91e8-015153b11d11.png)

![image](https://user-images.githubusercontent.com/105946195/185476780-7e12bdeb-6e02-4007-aadf-ded768d7ee2e.png)

![image](https://user-images.githubusercontent.com/105946195/185476795-58d988f1-32f1-47be-a2da-51ebad3da365.png)

![image](https://user-images.githubusercontent.com/105946195/185476814-24eba825-23a7-4c10-a73f-0e50767ac419.png)

![image](https://user-images.githubusercontent.com/105946195/185476831-f9f371ef-fa48-4f63-b3d7-6ac533e1c8a0.png)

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

![image](https://user-images.githubusercontent.com/105946195/185476888-e5849636-187a-4203-8e90-e6f0f4e04d6b.png)

![image](https://user-images.githubusercontent.com/105946195/185476905-b8b8ba5d-9217-4b4e-b04c-94e0cdf0ac6d.png)

![image](https://user-images.githubusercontent.com/105946195/185476919-a8df5118-91c9-49d6-994b-9a938a040200.png)

![image](https://user-images.githubusercontent.com/105946195/185476933-7d56cdcb-bd7f-4a5d-bc47-44e73d86274b.png)

![image](https://user-images.githubusercontent.com/105946195/185476983-3721a250-3163-42de-b1a6-7d7a525cc304.png)

![image](https://user-images.githubusercontent.com/105946195/185477001-3f8b387f-cb2a-46aa-afd6-4d4599744ca8.png)

![image](https://user-images.githubusercontent.com/105946195/185477035-b88fddd9-5766-4156-bd23-9ebfb00aebd2.png)

![image](https://user-images.githubusercontent.com/105946195/185477052-9fccef88-c3c5-4679-97ab-a7a711777e84.png)

![image](https://user-images.githubusercontent.com/105946195/185477090-4dce5f6b-23ad-4f26-99cd-5857dc205921.png)

![image](https://user-images.githubusercontent.com/105946195/185477135-a5326b46-c35d-497f-b2f7-18d4811154e0.png)


## Summary
There are 47 test cases in this test, including 47 items of acceptance test cases, 17 items of unit tests, 27 items of interface tests, 3 items of UI tests. The actual number of test items is 47, and the test completion rate is 100%. The details of the test case execution are shown in the following table.

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/97679/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--[if gte mso 9]><xml>
 <o:OfficeDocumentSettings>
  <o:AllowPNG/>
 </o:OfficeDocumentSettings>
</xml><![endif]-->
<link rel=themeData
href="file:///C:/Users/97679/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/97679/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:PunctuationKerning/>
  <w:DrawingGridVerticalSpacing>7.8 磅</w:DrawingGridVerticalSpacing>
  <w:DisplayHorizontalDrawingGridEvery>0</w:DisplayHorizontalDrawingGridEvery>
  <w:DisplayVerticalDrawingGridEvery>2</w:DisplayVerticalDrawingGridEvery>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>EN-US</w:LidThemeOther>
  <w:LidThemeAsian>ZH-CN</w:LidThemeAsian>
  <w:LidThemeComplexScript>X-NONE</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:SpaceForUL/>
   <w:BalanceSingleByteDoubleByteWidth/>
   <w:DoNotLeaveBackslashAlone/>
   <w:ULTrailSpace/>
   <w:DoNotExpandShiftReturn/>
   <w:AdjustLineHeightInTable/>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
   <w:UseFELayout/>
  </w:Compatibility>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="false"
  DefSemiHidden="false" DefQFormat="false" DefPriority="99"
  LatentStyleCount="376">
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 9"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="header"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footer"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index heading"/>
  <w:LsdException Locked="false" Priority="35" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of figures"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope return"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="line number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="page number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of authorities"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="macro"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="toa heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 5"/>
  <w:LsdException Locked="false" Priority="10" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Closing"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Signature"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="true"
   UnhideWhenUsed="true" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Message Header"/>
  <w:LsdException Locked="false" Priority="11" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Salutation"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Date"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Note Heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Block Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="FollowedHyperlink"/>
  <w:LsdException Locked="false" Priority="22" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Document Map"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Plain Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="E-mail Signature"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Top of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Bottom of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal (Web)"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Acronym"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Cite"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Code"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Definition"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Keyboard"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Preformatted"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Sample"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Typewriter"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Variable"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Table"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation subject"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="No List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Contemporary"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Elegant"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Professional"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Balloon Text"/>
  <w:LsdException Locked="false" Priority="39" Name="Table Grid"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Theme"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" QFormat="true"
   Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" QFormat="true"
   Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" QFormat="true"
   Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" QFormat="true"
   Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" QFormat="true"
   Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" QFormat="true"
   Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" SemiHidden="true"
   UnhideWhenUsed="true" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="TOC Heading"/>
  <w:LsdException Locked="false" Priority="41" Name="Plain Table 1"/>
  <w:LsdException Locked="false" Priority="42" Name="Plain Table 2"/>
  <w:LsdException Locked="false" Priority="43" Name="Plain Table 3"/>
  <w:LsdException Locked="false" Priority="44" Name="Plain Table 4"/>
  <w:LsdException Locked="false" Priority="45" Name="Plain Table 5"/>
  <w:LsdException Locked="false" Priority="40" Name="Grid Table Light"/>
  <w:LsdException Locked="false" Priority="46" Name="Grid Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="Grid Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="Grid Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="46" Name="List Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="List Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="List Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hashtag"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Unresolved Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Link"/>
 </w:LatentStyles>
</xml><![endif]-->

<!--
 /* Font Definitions */
 @font-face
	{font-family:"Times New Roman";
	panose-1:2 1 6 0 3 1 1 1 1 1;
	mso-font-alt:SimSun;
	mso-font-charset:134;
	mso-generic-font-family:auto;
	mso-font-pitch:variable;
	mso-font-signature:515 680460288 22 0 262145 0;}
@font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
@font-face
	{font-family:"Times New Roman";
	panose-1:2 1 6 0 3 1 1 1 1 1;
	mso-font-alt:DengXian;
	mso-font-charset:134;
	mso-generic-font-family:auto;
	mso-font-pitch:variable;
	mso-font-signature:-1610612033 953122042 22 0 262159 0;}
@font-face
	{font-family:"Times New Roman";
	panose-1:2 1 6 0 3 1 1 1 1 1;
	mso-font-charset:134;
	mso-generic-font-family:auto;
	mso-font-pitch:variable;
	mso-font-signature:515 680460288 22 0 262145 0;}
@font-face
	{font-family:"Times New Roman";
	panose-1:2 1 6 0 3 1 1 1 1 1;
	mso-font-charset:134;
	mso-generic-font-family:auto;
	mso-font-pitch:variable;
	mso-font-signature:-1610612033 953122042 22 0 262159 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin:0cm;
	mso-pagination:widow-orphan;
	font-size:12.0pt;
	font-family:"Times New Roman";
	mso-bidi-font-family:"Times New Roman";}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-family:"Times New Roman";
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;}
 /* Page Definitions */
 @page
	{mso-page-border-surround-header:no;
	mso-page-border-surround-footer:no;}
@page WordSection1
	{size:612.0pt 792.0pt;
	margin:72.0pt 90.0pt 72.0pt 90.0pt;
	mso-header-margin:36.0pt;
	mso-footer-margin:36.0pt;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
-->

<!--[if gte mso 10]>

 /* Style Definitions */
 table.MsoNormalTable
	{
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-para-margin:0cm;
	mso-pagination:widow-orphan;
	font-size:10.5pt;
	mso-bidi-font-size:11.0pt;
	font-family:"Times New Roman";
	mso-ascii-font-family:"Times New Roman";
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:"Times New Roman";
	mso-fareast-theme-font:minor-fareast;
	mso-hansi-font-family:"Times New Roman";
	mso-hansi-theme-font:minor-latin;
	mso-font-kerning:1.0pt;}

<![endif]-->
</head>

<body lang=ZH-CN style='tab-interval:21.0pt;word-wrap:break-word;text-justify-trim:
punctuation'>
<!--StartFragment-->

<div align=center>



Module | total number of test items | Actual number of test items | Passed | Failed | Untested | test completion rate
-- | -- | -- | -- | -- | -- | --
Unit test | 17 | 17 | 17 | 0 | 0 | 100%
Interface test | 27 | 27 | 27 | 0 | 0 | 100%
UI test | 3 | 3 | 3 | 0 | 0 | 100%



</div>

<!--EndFragment-->
</body>

</html>
