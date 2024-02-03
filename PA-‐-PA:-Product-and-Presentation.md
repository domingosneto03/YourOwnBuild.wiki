# PA: Product and Presentation

YourOwnBuild is designed as a practical and user-friendly platform for managing informatics projects. It addresses the needs of different users, from first-time visitors to seasoned project managers and administrators. The system simplifies the process of starting, collaborating on, and overseeing projects by providing straightforward tools for task management, project planning, and user interaction. Essentially, YourOwnBuild aims to make managing informatics projects more efficient and less complicated.

## A9: Product

YourOwnBuild is an intuitive and practical platform tailored for efficiently managing informatics projects, accommodating a diverse user base ranging from novices to seasoned project managers and administrators. The system streamlines project initiation, collaboration, and oversight through user-friendly tools for task management, project planning, and seamless user interaction. By aiming to simplify the complexities associated with informatics project management, YourOwnBuild provides a robust solution to enhance efficiency and productivity.

### 1. Installation

https://git.fe.up.pt/lbaw/lbaw2324/lbaw23104/-/commit/60cbbde0f729b3ee745d9346cfd6c2d9f6f5268c

To run the local code with the production database, I open Docker Desktop and run the following code in the command line:

```bash
php artisan serve
```

### 2. Usage

URL to the product: https://lbaw23104.lbaw.fe.up.pt

#### 2.1. Administration Credentials

> Administration URL: /admin/users

| Username | Password |
| -------- | -------- |
| admin@example.com    | 12345678 |

#### 2.2. User Credentials

| Type          | Username  | Password |
| ------------- | --------- | -------- |
| normal user | john.doe@example.com    | tomas123 |

### 3. Application Help

There are popups when an action is successfully done or when an error is made.

![](https://git.fe.up.pt/lbaw/lbaw2324/lbaw23104/-/raw/main/docs/projeto_sucesso.png)

Such as when a project has been update successfully.

![](https://git.fe.up.pt/lbaw/lbaw2324/lbaw23104/-/raw/main/docs/projeto_sucesso2.png)

Or when it has been created successfully.

![](https://git.fe.up.pt/lbaw/lbaw2324/lbaw23104/-/raw/main/docs/erro_convite.png)

Or when a user tries inviting another user twice.

### 4. Input Validation

In the example below, update() in UserController, server-side validation was used first by checking the size of the variables and then by Laravel's *update()*, which automatically checks for SQL injection. 

```php
$validatedData = $request->validate([
    'name' => ['required', 'max:255'],
    'bio' => ['required'],
    'job' => ['required', 'max:255'],
    'address' => ['required', 'max:255'],
]);

$user = User::findOrFail($id);
$user->update($validatedData);
```

Similar logic was also used for store() in ProjectController, which also makes the user creating the project the project creator and also automatically makes fills in the date in which the project was created.

```php
// Validate the request data
$validatedData = $request->validate([
    'name' => ['required','max:255'],
    'description' => ['nullable'],
    'is_public' => ['required', 'boolean'],
]);

// Validate creation data
$validatedData['id_creator'] = auth()->id();
$validatedData['date_created'] = now()->format('Y-m-d');

// Create a new project in the database
$project = Project::create($validatedData);
```

### 5. Check Accessibility and Usability

10/18 em acessibilidade no https://ux.sapo.pt/checklists/acessibilidade/

https://git.fe.up.pt/lbaw/lbaw2324/lbaw23104/-/blob/main/docs/acessibilidade.pdf

10/18 em usabilidade no https://ux.sapo.pt/checklists/usabilidade/  

https://git.fe.up.pt/lbaw/lbaw2324/lbaw23104/-/blob/main/docs/usabilidade.pdf


### 6. HTML & CSS Validation

> Provide the results of the validation of the HTML and CSS code using the following tools. Include the results as PDF files in the group's repository. Add individual links to those files here.

HTML: https://validator.w3.org/nu/  
CSS: https://jigsaw.w3.org/css-validator/  

I chose to do the validation in the homepageProjects page since it's the mainpage.

https://git.fe.up.pt/lbaw/lbaw2324/lbaw23104/-/blob/main/docs/css_validation.pdf

There were no errors with the css since bootstrap was used.

https://git.fe.up.pt/lbaw/lbaw2324/lbaw23104/-/blob/main/docs/html_validation.pdf

There were a lot of errors given for the html due to the use of laravel. The first 4 errors were due to missing elements that are found in the home layout which is called inside homepageProjects and the remaining errors are doing HREFs in the format given by laravel.

### 7. Revisions to the Project

There were a few changes made:

**Database Schema**

- Added 'job', 'address' and 'is_blocked' atributes to table user
- New completion type for project
- Changed 'completion' attribute from VARCHAR to 'completion_types'
- New priority type for task
- Changed 'priority' attribute from VARCHAR to 'priority_types'

**Routes**

Routes were made without regard to OpenAPI specification in EAP so most routes don't match it.

### 8. Implementation Details

#### 8.1. Libraries Used

[Laravel](https://laravel.com/), for server-side management\
[Bootstrap](https://getbootstrap.com/), for front-end responsive and intuitive

#### 8.2 User Stories

| US Identifier | Name    | Module | Priority                       | Team Members               | State  |
| ------------- | ------- | ------ | ------------------------------ | -------------------------- | ------ |
|  US101        | Sign-in | M01    | High                           | Already done               |  100%  |
|  US102        | Sign-up | M01    | High                           | Already done               |  100%  | 
|  US201        | Create Project | M06 | High                       | **Domingos Neto**          |  100%  | 
|  US202        | View My Projects | M02 | High                     | **Tomás Câmara**           |  100%  | 
|  US203        | Login/Logout | M01 | High                         | **Tomás Câmara**           |  100%  | 
|  US204        | Request Access | M06 | Medium                     | **Domingos Neto**          |  100%  | 
|  US206        | Manage invites | M06 | High                       | **Domingos Neto**          |  100%  | 
|  US207        | View Profile | M02 | Medium                       | **Tomás Câmara**           |  100%  | 
|  US301        | Create Task | M07 | High                          | **Domingos Neto**          |  100%  | 
|  US302        | Project Details | M06 | High                      | **Domingos Neto**          |  100%  | 
|  US303        | View Tasks | M07 | High                           | **Tomás Câmara**           |  100%  | 
|  US304        | Manage Task | M07 | Medium                        | **Domingos Neto**          |  100%  | 
|  US305        | Update Complete Status | M07 | High               | **Tomás Câmara**           |  100%  | 
|  US401        | Invite Members | M06 | High                       | **Domingos Neto**          |  100%  | 
|  US402        | Assign Tasks | M07 | Medium                       | **Domingos Neto**          |  100%  | 
|  US404        | Edit Project Details | M06 | Medium               | **Domingos Neto**          |  100%  | 
|  US501        | Browse Projects | M04 | High                      | **Tomás Câmara**           |  100%  | 
|  US502        | View Project Details | M04 | High                 | **Tomás Câmara**           |  100%  | 
|  US503        | Access Users and Projects | M04 | High            | **Tomás Câmara**           |  100%  | 
|  US505        | Block and Unblock User Accounts | M04 | High      | **Tomás Câmara**           |  100%  | 
|  US205        | Notification: Assigned to Task | M07 | Medium     | -                          |  0%    |
|  US306        | Search Tasks | M03 | High                         | -                          |  0%    |
|  US403        | Project Goals | M06 | Medium                      | -                          |  0%    |
|  US405        | Track Progress | M06 | Medium                     | -                          |  0%    |
|  US504        | Access Stats | M04 | Medium                       | -                          |  0%    |

---


## A10: Presentation

### 1. Product presentation

### 2. Video presentation

The video was added to the docs file.

---

***
GROUP23104, 21/12/2023

* Group member 1 Domingos Neto, up202108728@up.pt
* Group member 2 Tomás Câmara, up202108665@up.pt