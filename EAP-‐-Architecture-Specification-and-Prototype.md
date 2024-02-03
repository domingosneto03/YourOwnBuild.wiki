# EAP: Architecture Specification and Prototype

YourOwnBuild is designed as a practical and user-friendly platform for managing informatics projects. It addresses the needs of different users, from first-time visitors to seasoned project managers and administrators. The system simplifies the process of starting, collaborating on, and overseeing projects by providing straightforward tools for task management, project planning, and user interaction. Essentially, YourOwnBuild aims to make managing informatics projects more efficient and less complicated.

## A7: Web Resources Specification

This document outlines the web API that will be developed, highlighting the necessary resources, their properties, and the JSON responses they generate. The API encompasses operations for creating, reading, updating, and deleting each resource, where applicable.

### 1. Overview

| Modules            | Description                                                                                                             |
|--------------------|-------------------------------------------------------------------------------------------------------------------------|
| M01: Authentication | Manages user sign-in processes, account registration, and profile updates. Includes login/logout, registration, and credential recovery. |
| M02: Users          | Handles user profiles and notifications. Enables users to view and edit their profiles and manage notifications.         |
| M03: Search         | Provides search functionality across the platform, enabling users to search for projects, tasks, users, and comments.    |
| M04: Administration | Manages administrative functions like user account moderation. Allows for blocking and unblocking of user accounts.      |
| M05: Comments       | Deals with comment management on tasks. Users can create, edit, delete, and view comments related to tasks.              |
| M06: Projects       | Focuses on project management, including creating, editing, and deleting projects, as well as user interaction within projects. |
| M07: Tasks          | Manages task activities within projects, offering options to create, edit, and delete tasks.                             |

### 2. Permissions

This section outlines the permissions related to the previously mentioned modules, establishing the access criteria for various resources.

| Identifier | Role Name      | Description                            |
|------------|----------------|----------------------------------------|
| VST        | Visitor        | Represents an unauthenticated user.    |
| USR        | User           | Signifies an authenticated user.       |
| OWN        | Owner          | The owner of a post, comment, or profile. |
| ADM        | Administrator  | A platform administrator with extended privileges. |

### 3. OpenAPI Specification

> OpenAPI specification in YAML format to describe the vertical prototype's web resources.

This section includes the [YourOwnBuild OpenAPI Specification](https://git.fe.up.pt/lbaw/lbaw2324/lbaw23104/-/blob/main/docs/a7_openapi.yaml).

> Link to the `a7_openapi.yaml` file in the group's repository.


```yaml
openapi: 3.0.0

info:
  version: '1.0'
  title: 'LBAW YourOwnBuild Web API'
  description: 'Web Resources Specification (A7) for YourOwnBuild'

servers:
- url: https://lbaw23104.lbaw.fe.up.pt/
  description: Production server

externalDocs:
  description: Find more info here.
  url: https://git.fe.up.pt/lbaw/lbaw2324/lbaw23104/-/wikis/eap

tags:
  - name: 'M01: Authentication'
  - name: 'M02: Users'
  - name: 'M03: Search'
  - name: 'M04: Administration'
  - name: 'M05: Comments'
  - name: 'M06: Projects'
  - name: 'M07: Tasks'

paths:

############################################ AUTHENTICATION ############################################

######### LOGIN #########

  /login:
    get:
      operationId: R101
      summary: 'R101: Login Form'
      description: 'Provide login form. Access: VST'
      tags:
        - 'M01: Authentication'
      responses:
        '200':
          description: 'Ok. Show log-in UI'
    post:
      operationId: R102
      summary: 'R102: Login Action'
      description: 'Processes the login form submission. Access: VST'
      tags:
        - 'M01: Authentication'
      requestBody:
        required: true
        content:
          application/x-www-form-urllencoded:
            schema:
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
                  format: password
              required:
                  - email
                  - password
      responses:
        '302':
          description: 'Redirect after processing the login credentials.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to homepage.'
                  value: '/home'
                302Failure:
                  description: 'Failed authentication. Redirect to login form.'
                  value: '/login'
 
######### LOGOUT #########

  /logout:

    post:
      operationId: R103
      summary: 'R103: Logout Action'
      description: 'Logout the current authenticated used. Access: USR, ADM'
      tags:
        - 'M01: Authentication'
      responses:
        '302':
          description: 'Redirect after processing logout.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful logout. Redirect to login form.'
                  value: '/login'

######### REGISTER #########

  /register:
    get:
      operationId: R104
      summary: 'R104: Register Form'
      description: 'Provide new user registration form. Access: VST'
      tags:
        - 'M01: Authentication'
      responses:
        '200':
          description: 'Ok. Show sign-up UI'

    post:
      operationId: R105
      summary: 'R105: Register Action'
      description: 'Processes the new user registration form submission. Access: VST'
      tags:
        - 'M01: Authentication'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                username:
                  type: string
                email:
                  type: string
                  format: email
                password:
                  type: string
                  format: password
                confirm_password:
                  type: string
                  format: password
              required:
                - name
                - username
                - email
                - password
                - confirm_password

      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to homepage.'
                  value: '/home'
                302Failure:
                  description: 'Failed authentication. Redirect to login form.'
                  value: '/login'

      
############################################ USERS ############################################

######### VIEW USER PROFILE #########

  /users/{id}:
    get:
      operationId: R201
      summary: 'R201: View user profile'
      description: 'Show the individual user profile. Access: USR'
      tags:
        - 'M02: Users'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: 'Ok. Show view profile UI'

######### EDIT USER PROFILE #########

  /users/{id}/edit:
    get:
      operationId: R202
      summary: 'R202: View User Edit Profile'
      description: 'Retrieve the form for editing a users profile. Access: OWN'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
          description: 'The unique identifier of the user.'
      responses:
        '200':
          description: 'Ok. Show edit profile UI.'

    put:
      operationId: R203
      summary: 'R203: Update User Profile'
      description: 'Allows a user to edit their profile information. Access: OWN'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
          description: 'The unique identifier of the user.'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                  format: email
                bio:
                  type: string
                username:
                  type: string
      responses:
        '200':
          description: 'Profile updated successfully.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: 'User profile updated successfully.'
        '400':
          description: 'Invalid input data or format.'
        '401':
          description: 'User not authenticated or does not have permission to update this profile.'
        '404':
          description: 'User profile not found.'


######### DELETE USER PROFILE #########

  /users/{id}/delete:
    post:
      operationId: R204
      summary: 'R204: Delete User'
      description: 'Deletes the specified user. Access: OWN, ADM'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
          description: 'The unique identifier of the user to be deleted.'
      responses:
        '204':
          description: 'No Content. User profile successfully deleted.'
        '400':
          description: 'Bad Request. Invalid user ID.'
        '401':
          description: 'Unauthorized. User not authenticated or lacks permission to delete the profile.'
        '404':
          description: 'Not Found. User profile not found.'
        '500':
          description: 'Internal Server Error. Error occurred while processing the request.'

######### HOMEPAGE #########

  /home:
    get:
      operationId: R205
      summary: 'R205: View user home page'
      description: 'Show user home page UI. Access: USR, ADM'
      tags:
        - 'M02: Users'

      responses:
        '200':
          description: 'OK. Show the home page for an user with its projects'
          content:
            text/html:
              schema:
                type: string
                example: '<html>Home Page HTML here</html>'
        '302':
          description: 'Redirect after unauthorized request.'
          headers:
            Location:
              schema:
                type: string
              example:
                  302Success:
                    description: 'You need login first. Redirect to login page.'
                    value: '/login'

############################################ SEARCH ############################################

######### SEARCH PROJECT #########

  /api/project/search:
    get:
      operationId: R301
      summary: 'R301: Search Project'
      description: 'Search project by name. Access: USR ADM'
      tags: 
        - 'M03: Search'
      parameters:
        - in: query
          name: search
          description: 'Search project by name'
          schema:
            type: string
            required: true
      
      responses:
        '200':
          description: 'Success. Return project.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  id: 
                    type: integer
                  name:
                    type: string
        '404':
          description: 'Project not found.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: 'Project not found.'

######### SEARCH USER #########

  /api/users/search:
    get:
      operationId: R302
      summary: 'R302: Search User'
      description: 'Search user by name. Access: USR ADM'
      tags: 
        - 'M03: Search'
      parameters:
        - in: query
          name: search
          description: 'search user by name or username'
          schema:
            type: string
            required: true
      
      responses:
        '200':
          description: 'Success. Return user.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  id: 
                    type: integer
                  name:
                    type: string
                  username:
                    type: string
        '404':
          description: 'User not found.'
          content:
          application/json:
            schema:
              type: object
              properties:
                message:
                  type: string
                  example: 'User not found.'
  
######### SEARCH TASK #########

  /api/task/search:
    get:
      operationId: R303
      summary: 'R303: Search Task'
      description: 'Search task. Access: USR ADM'
      tags: 
        - 'M03: Search'
      parameters:
        - in: query
          name: search
          description: 'search task by name'
          schema:
            type: string
            required: true
      
      responses:
        '200':
          description: 'Success. Return task.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  id: 
                    type: integer
                  name:
                    type: string
        '404':
          description: 'Task not found.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: 'Task not found.'

######### SEARCH COMMENT #########

  /api/comment/search:
    get:
      operationId: R304
      summary: 'R304: Search Comment'
      description: 'Search comment. Access: USR ADM'
      tags: 
        - 'M03: Search'
      parameters:
        - in: query
          name: search
          description: 'search comment'
          schema:
            type: string
            required: true
      
      responses:
        '200':
          description: 'Success. Return comment.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  id: 
                    type: integer
                  content:
                    type: string
        '404':
          description: 'Comment not found.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: 'Comment not found.'

############################################ ADMINISTRATION ############################################

######### ADMIN PAGE #########

  /admin:
    get:
      operationId: R401
      summary: 'R401: View user admin page'
      description: 'Show user admin page UI. Access: ADM'
      tags:
        - 'M04: Administration'

      responses:
        '200':
          description: 'OK. Show the admin page'
          content:
            text/html:
              schema:
                type: string
                example: '<html>Admin Page HTML here</html>'
        '401':
          description: 'Unauthorized. User not authenticated or lacks admin privileges.'

######### BLOCK USER #########

  /admin/user/block:
    get:
      operationId: R402
      summary: 'R402: Block User Form'
      description: 'Retrieves a form for blocking a user. Access: ADM'
      tags:
        - 'M04: Administration'
      responses:
        '200':
          description: 'OK. Block user form retrieved.'
          content:
            text/html:
              schema:
                type: string
                example: '<html>Form HTML here</html>'
        '401':
          description: 'Unauthorized. User not authenticated or lacks admin privileges.'
        '500':
          description: 'Internal Server Error. Error occurred while retrieving the form.'

    post:
      operationId: R403
      summary: 'R403: Block User'
      description: 'Blocks a specified user. Access: ADM'
      tags:
        - 'M04: Administration'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                id_user:
                  type: integer
                  description: 'The ID of the user to be blocked.'
                id_admin:
                  type: integer
                  description: 'The ID of the admin.'
                reason:
                  type: string
                  description: 'The reason for blocking the user.'
              required:
                - id_user
                - id_admin
                - reason
      responses:
        '200':
          description: 'OK. User successfully blocked.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: 'User blocked successfully.'
        '400':
          description: 'Bad Request. Invalid user ID or input format.'
        '401':
          description: 'Unauthorized. User not authenticated or lacks admin privileges.'
        '404':
          description: 'Not Found. User not found.'
        '500':
          description: 'Internal Server Error. Error occurred while processing the request.'

######### UNBLOCK USER #########

  /admin/user/unblock:
    get:
      operationId: R404
      summary: 'R404: Unblock User Form'
      description: 'Retrieves a form for unblocking a user. Access: ADM'
      tags:
        - 'M04: Administration'
      responses:
        '200':
          description: 'OK. Unblock user form retrieved.'
          content:
            text/html:
              schema:
                type: string
                example: '<html>Form HTML here</html>'
        '401':
          description: 'Unauthorized. User not authenticated or lacks admin privileges.'
        '500':
          description: 'Internal Server Error. Error occurred while retrieving the form.'

    post:
      operationId: R405
      summary: 'R405: Unblock User'
      description: 'Unblocks a previously blocked user. Access: ADM'
      tags:
        - 'M04: Administration'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                id_user:
                  type: integer
                  description: 'The ID of the user to be unblocked.'
              required:
                - id_user
      responses:
        '200':
          description: 'OK. User successfully unblocked.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: 'User unblocked successfully.'
        '400':
          description: 'Bad Request. Invalid user ID.'
        '401':
          description: 'Unauthorized. User not authenticated or lacks admin privileges.'
        '404':
          description: 'Not Found. User not found.'
        '500':
          description: 'Internal Server Error. Error occurred while processing the request.'


############################################ COMMENTS ############################################

######### CREATE COMMENT #########

  /comment/create:
    post:
      operationId: R501
      summary: 'R501: Create Comment'
      description: 'Creates a new comment on a specified task. Access: USR'
      tags:
        - 'M05: Comments'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                id_user:
                  type: integer
                  description: 'The ID of the user creating the comment.'
                id_task:
                  type: integer
                  description: 'The ID of the task to which the comment belongs.'
                content:
                  type: string
                  description: 'The content of the comment.'
              required:
                - id_user
                - id_task
                - content
      responses:
        '201':
          description: 'Created. The comment was successfully created.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                    description: 'The ID of the newly created comment.'
                  message:
                    type: string
                    description: 'A confirmation message.'
        '400':
          description: 'Bad Request. Invalid input data or format.'
        '401':
          description: 'Unauthorized. User not authenticated.'
        '404':
          description: 'Not Found. Specified task or user does not exist.'
        '500':
          description: 'Internal Server Error. Error occurred while processing the request.'

######### EDIT COMMENT #########

  /comment/edit:
    put:
      operationId: R503
      summary: 'R503: Edit Comment'
      description: 'Edits an existing comment. Access: OWN'
      tags:
        - 'M05: Comments'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                id_comment:
                  type: integer
                  description: 'The ID of the comment to be edited.'
                new_content:
                  type: string
                  description: 'The new content of the comment.'
              required:
                - id_comment
                - new_content
      responses:
        '200':
          description: 'OK. Comment successfully updated.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: 'Comment updated successfully.'
        '400':
          description: 'Bad Request. Invalid input data.'
        '401':
          description: 'Unauthorized. User not authenticated or lacks permission.'
        '404':
          description: 'Not Found. Comment not found.'
        '500':
          description: 'Internal Server Error. Error occurred while processing the request.'

######### DELETE COMMENT #########

  /comment/delete:
    post:
      operationId: R502
      summary: 'R502: Delete Comment'
      description: 'Deletes a specified comment. Access: OWN, ADM'
      tags:
        - 'M05: Comments'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                id_comment:
                  type: integer
                  description: 'The ID of the comment to be deleted.'
              required:
                - id_comment
      responses:
        '200':
          description: 'OK. Comment successfully deleted.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: 'Comment deleted successfully.'
        '400':
          description: 'Bad Request. Invalid comment ID.'
        '401':
          description: 'Unauthorized. User not authenticated or lacks permission.'
        '404':
          description: 'Not Found. Comment not found.'
        '500':
          description: 'Internal Server Error. Error occurred while processing the request.'

############################################ PROJECTS ############################################

######### PROJECT PAGE #########

  /project/{id}/:
    get:
      operationId: R601
      summary: 'R601: Get Project Page'
      description: 'Retrieves the page for a specific project. Access: USR'
      tags:
        - 'M06: Projects'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
          description: 'The unique identifier of the project.'
      responses:
        '200':
          description: 'OK. Project page successfully retrieved.'
          content:
            text/html:
              schema:
                type: string
                example: '<html>Project Page HTML here</html>'
        '400':
          description: 'Bad Request. Invalid project ID.'
        '401':
          description: 'Unauthorized. User not authenticated or lacks permission to view the project.'
        '404':
          description: 'Not Found. Project not found.'
        '500':
          description: 'Internal Server Error. Error occurred while retrieving the project page.'

######### CREATE PROJECT #########

  /project/create:
    get:
      operationId: R602
      summary: 'R602: Get Create Project Form'
      description: 'Retrieves a form for creating a new project. Access: USR'
      tags:
        - 'M06: Projects'
      responses:
        '200':
          description: 'OK. Create project form retrieved.'
          content:
            text/html:
              schema:
                type: string
                example: '<html><form>Form HTML here</form></html>'
        '401':
          description: 'Unauthorized. User not authenticated or lacks permission.'

    post:
      operationId: R603
      summary: 'R603: Create Project'
      description: 'Creates a new project. Access: USR'
      tags:
        - 'M06: Projects'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                  description: 'The name of the project.'
                description:
                  type: string
                  description: 'A brief description of the project.'
                is_public:
                  type: boolean
                  description: 'Indicates if the project is public or private.'
                id_creator:
                  type: integer
                  description: 'The ID of the user creating the project.'
              required:
                - name
                - is_public
                - id_creator
      responses:
        '201':
          description: 'Created. The project was successfully created.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                    description: 'The ID of the newly created project.'
                  message:
                    type: string
                    example: 'Project created successfully.'


######### EDIT PROJECT #########

  /project/{id_project}/edit:
    put:
      operationId: R604
      summary: 'R604: Edit Project'
      description: 'Edits an existing project. Access: OWN'
      tags:
        - 'M06: Projects'
      parameters:
        - in: path
          name: id_project
          required: true
          schema:
            type: integer
          description: 'The unique identifier of the project to be edited.'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                  description: 'The new name of the project.'
                description:
                  type: string
                  description: 'The new description of the project.'
                is_public:
                  type: boolean
                  description: 'Indicates if the project is public or private.'
      responses:
        '200':
          description: 'OK. Project successfully updated.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: 'Project updated successfully.'
        '400':
          description: 'Bad Request. Invalid input data or project ID.'
        '401':
          description: 'Unauthorized. User not authenticated or lacks permission.'
        '404':
          description: 'Not Found. Project not found.'
        '500':
          description: 'Internal Server Error. Error occurred while processing the request.'


######### DELETE PROJECT #########

  /project/{id_project}/delete:
    post:
      operationId: R605
      summary: 'R605: Delete Project'
      description: 'Deletes a specified project. Access: OWN, ADM'
      tags:
        - 'M06: Projects'
      parameters:
        - in: path
          name: id_project
          required: true
          schema:
            type: integer
          description: 'The unique identifier of the project to be deleted.'
      responses:
        '200':
          description: 'OK. Project successfully deleted.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: 'Project deleted successfully.'
        '400':
          description: 'Bad Request. Invalid project ID.'
        '401':
          description: 'Unauthorized. User not authenticated or lacks permission.'
        '404':
          description: 'Not Found. Project not found.'
        '500':
          description: 'Internal Server Error. Error occurred while processing the request.'


############################################ TASKS ############################################

######### TASK PAGE #########

  /task/{id}/:
    get:
      operationId: R701
      summary: 'R701: Get Task Page'
      description: 'Retrieves the page for a specific project. Access: USR'
      tags:
        - 'M07: Tasks'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
          description: 'The unique identifier of the task.'
      responses:
        '200':
          description: 'OK. Task page successfully retrieved.'
          content:
            text/html:
              schema:
                type: string
                example: '<html>Task Page HTML here</html>'
        '400':
          description: 'Bad Request. Invalid task ID.'
        '401':
          description: 'Unauthorized. User not authenticated or lacks permission to view the task.'
        '404':
          description: 'Not Found. Task not found.'
        '500':
          description: 'Internal Server Error. Error occurred while retrieving the task page.'

######### CREATE TASK #########

  /task/create:
    post:
      operationId: R702
      summary: 'R702: Create Task'
      description: 'Creates a new task in a project. Access: USR, ADM'
      tags:
        - 'M07: Tasks'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                  description: 'The name of the task.'
                label:
                  type: string
                  description: 'A label for the task for quick identification.'
                id_project:
                  type: integer
                  description: 'The ID of the project to which the task belongs.'
                id_creator:
                  type: integer
                  description: 'The ID of the user creating the task.'
                due_date:
                  type: string
                  format: 'date'
                  description: 'The due date for the task.'
                priority:
                  type: string
                  enum: ['low', 'medium', 'high']
                  description: 'The priority of the task.'
              required:
                - name
                - label
                - id_project
                - id_creator
                - due_date
                - priority
      responses:
        '201':
          description: 'Created. The task was successfully created.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                    description: 'The ID of the newly created task.'
                  message:
                    type: string
                    example: 'Task created successfully.'
        '400':
          description: 'Bad Request. Invalid input data or format.'
        '401':
          description: 'Unauthorized. User not authenticated or lacks permission.'
        '404':
          description: 'Not Found. Project not found.'
        '500':
          description: 'Internal Server Error. Error occurred while processing the request.'

######### EDIT TASK #########

  /task/{id}/edit:
    put:
      operationId: R703
      summary: 'R703: Edit Task'
      description: 'Edits an existing task. Access: OWN, ADM'
      tags:
        - 'M07: Tasks'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
          description: 'The unique identifier of the task to be edited.'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                  description: 'The new name of the task.'
                label:
                  type: string
                  description: 'A new label for the task for quick identification.'
                due_date:
                  type: string
                  format: 'date'
                  description: 'The new due date for the task.'
                priority:
                  type: string
                  enum: ['low', 'medium', 'high']
                  description: 'The new priority of the task.'
                is_completed:
                  type: boolean
                  description: 'Indicates if the task is completed.'
      responses:
        '200':
          description: 'OK. Task successfully updated.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: 'Task updated successfully.'
        '400':
          description: 'Bad Request. Invalid input data or task ID.'
        '401':
          description: 'Unauthorized. User not authenticated or lacks permission.'
        '404':
          description: 'Not Found. Task not found.'
        '500':
          description: 'Internal Server Error. Error occurred while processing the request.'


######### DELETE TASK #########

  /task/{id}/delete:
    post:
      operationId: R704
      summary: 'R704: Delete Task'
      description: 'Deletes a specified task. Access: OWN, ADM'
      tags:
        - 'M07: Tasks'
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: integer
          description: 'The unique identifier of the task to be deleted.'
      responses:
        '200':
          description: 'OK. Task successfully deleted.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: 'Task deleted successfully.'
        '400':
          description: 'Bad Request. Invalid task ID.'
        '401':
          description: 'Unauthorized. User not authenticated or lacks permission.'
        '404':
          description: 'Not Found. Task not found.'
        '500':
          description: 'Internal Server Error. Error occurred while processing the request.'
```

---


## A8: Vertical prototype

The Vertical Prototype implements essential features outlined in the common and theme requirements documents, focusing on high-priority user stories. Its primary goal is to validate the proposed architecture and familiarize the team with the project's technologies. Drawing from the LBAW Framework, the prototype encompasses work across all architectural layers. Key functionalities include the display of pages (like home, projects and tasks) and content management (adding, editing, and deleting projects abd tasks).

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.  

| User Story reference | Name                   | Priority                   | Description                   |
| -------------------- | ---------------------- | -------------------------- | ----------------------------- |
| US101       | Sign-in           | high     | As a Non-Authenticated User, I want to authenticate into the system, so that I can access privileged information                                                   |
| US102       | Sign-up           | high     | As a Non-Authenticated User, I want to register myself into the system, so that I can authenticate myself into the system                                          |
| US201       | Create Project                               | high     | As an Authenticated User, I want to create new projects, so that I can initiate a project                                                         |
| US202       | View My Projects                             | high     | As an Authenticated User, I want to see what projects I'm on, so that I can access them faster                                                     |
| US301       | Create Task | high     | As a Member, I want to create tasks, so that  I can add new action items or assignments to the project |
| US302       | Project Details | high     | As a Member, I want to access project details so that I can gain a comprehensive understanding of the project's objectives, scope, and requirements.                            |
| US303       | View Tasks      | high     | As a Member, I want to view my assigned tasks so that I can prioritize my work effectively and ensure that I am contributing to the project's progress.                         |
| US304       | Manage Task | medium     | As a Member, I want to be able to manage tasks, like labeling, setting priorities, so that I can ensure that I focus on the most critical and time-sensitive activities within the project. |
| US305       | Update Complete Status   | high     | As a Member, I want to be able to update the status of tasks I'm working on so that I can keep the team informed about my progress. The status of a task can be completed or in progress, and when it is completed it closes.                                       |
| US404       | Edit Project Details | medium |  As a Coordinator, I update project details so that the project description will remain useful over time. |

...

#### 1.2. Implemented Web Resources

**Module M01: Authentication**

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R101: Login Form | GET /login |
| R102: Login Action | POST /login |
| R103: Logout Action | POST /logout |
| R104: Register Form | GET /register |
| R105: Register Action | POST /register |

**Module M02: Users**

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R205: View user home page | GET /homepage|

**Module M03: Search**

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R302: Search User | GET /search |

**Module M06: Projects**

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R601: Get Project Page | GET /project/{id} |
| R602: Get Create Project Form | GET /projects/create |
| R603: Create Project Action | POST /projects |
| R604: Get Edit Project Form | GET /project/{id}/edit|
| R605: Edit Project Action | PUT /projects/{id}|
| R606: Delete Project | DELETE /projects/{id}|

**Module M07: Tasks**

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R701: Get Task Page | GET /task/{id} |
| R702: Create Task Action | POST /tasks |
| R703: Edit Task Action | PUT /task/{id}|
| R704: Delete Task Action | DELETE /tasks/{id}|
| R705: Get Create Task Form | GET /tasks/create/{id}|
| R706: Get Edit Task Form | GET /task/{id}/edit|

### 2. Prototype

**Credentials:**
**username:** john.doe@example.com 
**password:** tomas123
**username:** admin@example.com 
**password:** 12345678

**URL of the prototype:**
https://lbaw23104.lbaw.fe.up.pt/

**Link to the prototype source code in the group's git repository:**
https://git.fe.up.pt/lbaw/lbaw2324/lbaw23104/

---

## Revision history

### Artifacts: A7

**November 18:** \
Did some models
**by:** \
Tomás Câmara

**November 19:** \
Did a lot of OpenAPI
**by:** \
Tomás Câmara

**November 20:** \
Complement some to the OpenAPI
**by:** \
Domingos Neto

### Artifacts: A8

**November 18:** \
Fixed login
**by:** \
Tomás Câmara

**November 19:** \
Did basic homepage, made some routes, models and controllers
**by:** \
Tomás Câmara

**November 20:** \
Improved homepage and did projects page
**by:** \
Tomás Câmara

**November 20:** \
Completed some controlls and improved models
**by:** \
Domingos Neto

**November 21:** \
Improved homepage
**by:** \
Tomás Câmara

**November 21:** \
Implemented Project creation and pages related to it
**by:** \
Domingos Neto

**November 22:** \
Improved sidebar and topnav, css and many small bugs
**by:** \
Tomás Câmara

**November 22:** \
Implemented edition and deletion of projects.
Implemented creation, edition and deletion of tasks.
Improved sidebar
**by:** \
Domingos Neto

***
***
GROUP104, 22/11/2023

* Group member 1 Domingos Neto, up202108728@up.pt (editor)
* Group member 2 Tomás Câmara, up202108665@up.pt