
# ER: Requirements Specification Component

YourOwnBuild is set to be a crucial asset to assist you in planning your computer project. However, it's not just a project management tool. In fact, it is a platform designed to empower individuals in the informatics field, streamlining project creation, management, and collaboration. With its user-friendly features and diverse user roles, YourOwnBuild is going to revolutionize the way informatic projects are planned and executed.

## A1: YourOwnBuild

The YourOwnBuild system is being developed by a small software company to target individuals in the informatics area, enabling them to create new informatic projects and manage them effectively to enhance their workflow management. This platform caters to five distinct user roles: Non-Authenticated Users, Authenticated Users, Project Members, Coordinators, Administrators.

**User Roles:**

**Non-Authenticated Users:** Non-Authenticated Users must have the ability to see general information about the website and sign-in or sign-up into the system, also with the possibility to sign-up via its Google Account.

**Authenticated Users:** Authenticated Users have the ability to create new projects or joining existing ones. If an Authenticated User creates a project, automatically becomes a Coordinator. On the other hand, if it joins an existing project, becomes a Project Member, having less authority and utilities than the Coordinator.

**Project Members:** Project Members can actively contribute to projects. They have the privilege to create tasks, adding new action items or assignments to the project. Members also can also manage tasks, including labeling and setting priorities, enabling them to focus on the most critical and time-sensitive activities within the project.

**Coordinators:** Coordinators can do everything a Project Member can do and are responsible for project management tasks. They can invite team members to collaborate, assign tasks to members and track their progress, ensuring that projects are completed on time and within scope.

**Administrators:** Administrators play a crucial role in maintaining the integrity of the system. They have the authority to monitor user statistics, ensuring security and well-behaviour.

**Platform Features:**

The main goal of YourOwnBuild is the development of a comprehensive system for project planning and scheduling. Users can create detailed project plans with tasks, set deadlines, milestones, and priorities. The system facilitates the assignment of tasks, promoting collaborative group planning.

This versatile system can be used by anyone interested in initiating an informatic project, such as developing a new app or website. After installation, a team of administrators is defined to manage the system and ensure its smooth operation.

**User Experience:**

The platform boasts an adaptive design, providing a pleasant browsing experience across various devices, including desktops, tablets, and smartphones. It prioritizes easy navigation and delivers an excellent overall user experience.

---


## A2: Actors and User stories

> This artifact contains the specification of the actors and their user stories, serving as agile documentation of the project’s requirements.


### 1. Actors

![diagram drawio (3)](https://github.com/domingosneto03/YourOwnBuild/assets/94236502/466d88d2-6aa6-453f-8432-0e9f43991e88)

Figure 1: Diagram identifying the actors 

| Identifier    | Description                                                                                                                                                                                 |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Non-Authenticated User          | Unauthenticated user that can register itself in the system and has access to public information.                                                                                                                                        |
| Authenticated User       | Authenticated user that can create, browse and join new projects                                                                                                           |
| Project Member        | Authenticated user that joined a project, therefore can participate on the tasks and contribute for the planning.                                                                             |
| Coordinator   | Authenticated user that created a project, therefore responsible for managing project members, approve and supervision activities, has permission to use every feature available for members. |
| Administrator | Authenticated user that is responsible for some specific supervisory and moderation functions.                                                              |

Table 1: User roles description

### 2. User Stories

> User stories organized by actor.  

#### 2.1. Non-Authenticated User
| Identifier | Name              | Priority | Description                                                                                                                                         |
|------------|-------------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| US101       | Sign-in           | high     | As a Non-Authenticated User, I want to authenticate into the system, so that I can access privileged information                                                   |
| US102       | Sign-up           | high     | As a Non-Authenticated User, I want to register myself into the system, so that I can authenticate myself into the system                                          |
| US103       | OAuth API Sign-up | low      | As a Non-Authenticated User, I want to register a new account linked to my Google account, so that I do not need to create a whole new account to use the platform |
| US104       | OAuth API Sign-in | low      | As a Non-Authenticated User, I want to sign-in through my Google account, so that I can authenticate myself into the system                                        |
| US105       | See Homepage      | low      | As a Non-Authenticated User, I want to access the home page, so that I can see a brief presentation of the website                                    |
| US106       | See About         | low      | As a Non-Authenticated User, I want to access the about page, so that I can see a complete description of the website and its creators                |
| US107       | Contacts          | low      | As a Non-Authenticated User, I want to find contact information on the about us page, so that I can easily reach out to the company                      |

Table 2: Non-Authenticated User user stories

#### 2.2. Authenticated User
| Identifier | Name                                         | Priority | Description                                                                                                                           |
|------------|----------------------------------------------|----------|---------------------------------------------------------------------------------------------------------------------------------------|
| US201       | Create Project                               | high     | As an Authenticated User, I want to create new projects, so that I can initiate a project                                                         |
| US202       | View My Projects                             | high     | As an Authenticated User, I want to see what projects I'm on, so that I can access them faster                                                     |
| US203       | Login/Logout                                 | high     | As an Authenticated User, I want to have an interface that will let me log in and log out, so that I can use the website                            |
| US204       | Request Access                               | medium   | As an Authenticated User, I want to request access to join specific projects or groups, so that I can participate in projects aligned with my interests or expertise |
| US205       | Notification: Assigned to Task               | medium   | As an Authenticated User, I want to receive a notification every time I'm assigned to a task, so that I know that I have to do it                     |
| US206       | Manage invites               | high   | As an Authenticated User, I want to visualize and manage the invites I get, such as accept or decline them.                     |
| US207       | View Profile                                 | medium   | As an Authenticated User, I want to view my profile, so that I can see my information and settings                                                 |
| US208       | Recover Password                             | low     | As an Authenticated User, I want a system that will recover my password, so that I'm not locked out of my account                                  |
| US209       | Delete Account                               | low     | As an Authenticated User, I want to delete my account, so that the website won't keep my information after I stop using it                          |
| US210       | Edit Profile                                 | low     | As an Authenticated User, I want to edit my profile, so that I can update any outdated information on it                                           |
| US211       | Support Profile Picture                      | low     | As an Authenticated User I want to have a profile picture, so that I can remember different accounts better based on the pictures                   |
| US212       | Notification: Accepted Invitation to Project | low     | As an Authenticated User, I want to receive a notification every time I'm invited to a project, so that I don't miss the invitation                   |
| US213       | Sort of Results                              | low     | As an Authenticated User, I want to sort my results in order, so that I can find them faster                                                                |
| US214       | Mark Project as Favorite                     | low     | As an Authenticated User, I want to mark my favorite projects so I can access them faster                                                          |
| US215       | Exact Match Search                           | low     | As an Authenticated User, I want to search the website for tasks, groups, and people that match my search, so that I can find these things            |
| US216       | Full-text Search                             | low     | As an Authenticated User, I want to search for things that match my text, so that I can find them faster                                            |
| US217       | Search Filters                               | low     | As an Authenticated User, I want to search with filters, so that I can find results that are more relevant to my search                              |
| US218       | Placeholders in Form Inputs                   | low     | As an Authenticated User, I want placeholders in inputs, so that I know what to write faster and save time                                         |
| US219       | Contextual Help                              | low     | As an Authenticated User, I want contextual help when using features for the first time, so that I can understand how to use the website             |
| US220       | Pending Access                               | low  | As an Authenticated User, I want to view my pending access requests and their status history, so that I can track the approval process                  |
| US221       | Search over Multiple Attributes               | low     | As an Authenticated User I want to search over multiple attributes, so that I can find what I'm looking for faster                                  |
| US222       | Create and Manage Custom Project Templates     | low      | As an Authenticated User, I want to be able to create and manage custom project templates, making it easier to start new projects with predefined structures                                                         |
| US223       | Explore Projects                             | low      | As an Authenticated User, I want to explore public project details and descriptions, so that I can discover potential projects to join or follow       |
| US224       | Accept Email Invitation                      | low      | As an Authenticated User, I want to join a group by being invited via email, so that I don't have to look for the group                               |
| US225       | Dashboard for Project Commitments             | low      | As an Authenticated User, I want to see a dashboard that provides an overview of my project commitments, including upcoming tasks, project notifications, and project statuses                                     |
| US226       | Set Availability Status                       | low      | As an Authenticated User, I want to have the option to set my availability status (e.g., available, busy, offline), so that other team members can know when it's appropriate to contact me |

Table 3: Authenticated User user stories

#### 2.3. Project Member
| Identifier | Name            | Priority | Description                                                                                                                                                                     |
|------------|-----------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| US301       | Create Task | high     | As a Member, I want to create tasks, so that  I can add new action items or assignments to the project |
| US302       | Project Details | high     | As a Member, I want to access project details so that I can gain a comprehensive understanding of the project's objectives, scope, and requirements.                            |
| US303       | View Tasks      | high     | As a Member, I want to view my assigned tasks so that I can prioritize my work effectively and ensure that I am contributing to the project's progress.                         |
| US304       | Manage Task | medium     | As a Member, I want to be able to manage tasks, like labeling, setting priorities, so that I can ensure that I focus on the most critical and time-sensitive activities within the project. |
| US305       | Update Complete Status   | high     | As a Member, I want to be able to update the status of tasks I'm working on so that I can keep the team informed about my progress. The status of a task can be completed or in progress, and when it is completed it closes.                                       |
| US306       | Search Tasks      | high | As a Member, I want to search for tasks so that I can select the most appropriate for me. |
| US307       | Comments      | low   | As a Member, I want to comment in tasks comment section so that I can contribute ideas, provide feedback, and collaborate effectively with team members. |
| US308       | Leave Project      | low   | As a Member, I want to be able to leave projects so that I don't clutter my UI with projects I'm no longer involved in. |
| US309       | View Team Members Profiles      | low   | As a Member, I want to view my project team members' profiles so that I can coordinate with them better. |
| US310       | Notification: Completed Task in Project Managed or in Participating Task      | low | As a Member, I want to receive a notification every time a task is completed in one of my projects so that I'm up to date with the software. |
| US311       | Notification: Change in Project Coordinator      | low | As a Member, I want to receive a notification every time a coordinator changes, so that I have knowledge of who is going to track my progress and monitor the project. |

Table 4: Project Member user stories

#### 2.4. Coordinator
| Identifier | Name           | Priority | Description                                                                                                          |
|------------|----------------|----------|----------------------------------------------------------------------------------------------------------------------|
| US401       | Invite Members | high     | As a Coordinator, I want to invite team members to collaborate, so that I can form a work team for the project.      |
| US402       | Assign Tasks   | medium     | As a Coordinator, I want to assign tasks to members, so that I can effectively distribute work and ensure that project objectives are met efficiently.                                                                             |
| US403       | Project Goals  | medium     | As a Coordinator, I want to set project goals, so that I can organize the expected workflow of the team.                |
| US404       | Edit Project Details | medium |  As a Coordinator, I update project details so that the project description will remain useful over time. |
| US405       | Track Progress | medium     |  As a Coordinator, I want to track their progress, so that I can ensure project completion on time and within scope. |
| US406       | Automated Task Due Date Reminders    | low | As a  Coordinator, I want to be able to set automated reminders for upcoming task due dates, ensuring that team members stay on top of their assignments.                                      |
| US407       | Visual Project Roadmap | low |  As a Coordinator, I want to have a visual project roadmap feature that allows me to create and share a timeline view of the project's milestones and tasks. |
| US408       | Archive Project | low |  As a Coordinator, I want to be able to archive projects so that they will no longer clutter UI after they're finished. |
| US409       | Remove Project Member | low |  As a Coordinator, I want to be able to remove members so that I can remove users no longer associated with the project. |
| US410       | Assign New Coordinator | low |  As a Coordinator, I want to track to assign a new coordinator so that the project can continue after I'm no longer part of it. |
| US411       | Integration with External Calendar Applications    | low  | As a Coordinator, I want to integrate the project management system with external calendar applications (e.g., Google Calendar) to synchronize project timelines and deadlines.                                     |

Table 5: Coordinator user stories

#### 2.5. Administrator
| Identifier | Name        | Priority | Description                                                                                                                                       |
|------------|-------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| US501       | Browse Projects | high     | As an Admin, I want to browse projects, so that I can moderate the site more effectively.                                     |
| US502       | View Project Details | high     | As an Admin, I want to view project details, so that I can have a better idea of the projects I'm moderating. |
| US503       | Access Users and Projects | high     | As an Admin, I want to be able to access user profiles and all the projects they are assigned to. |
| US504       | Access Stats | medium     | As an Admin, I want to monitor system usage to ensure security and compliance, so that I can maintain the integrity of the system. |
| US505       | Block and Unblock User Accounts | high    | As an Admin, I want to block and unblock users, so that I can remove users that break the rules. |

Table 6: Administrator user stories

### 3. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.  
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules
| Identifier | Name                           | Description                                                                                                                             |
|------------|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| BR01      | Keep Shared User Data Anonymous | Upon account deletion, shared user data (e.g., comments, reviews, likes) is kept but is made anonymous.                                  |
| BR02      | Independent Administrator      | Administrator accounts are independent of the user accounts, i.e., they cannot create or participate in projects.                       |
| BR03      | No Self-Interaction            | Users cannot vote, comment, or review their own stories or answers. Self-interaction is not allowed to maintain objectivity and fairness. |
| BR04      | Permanent Content Deletion     | When a user account is deleted, all of their content, including stories, answers, and associated data, is permanently removed from the platform. |
| BR05      | Valid Exit Date                | When recording a user's exit date, it must be greater than or equal to their entry date. This validation ensures proper exit date sequencing. |
| BR06      | No Editing Entry Date          | Users must not be able to edit the entry date associated with their account. Entry dates should reflect actual registration or activation. |

Table 7: YourOwnBuild business rules

#### 3.2. Technical requirements
| Identifier | Name                               | Description                                                                                                   |
|------------|------------------------------------|---------------------------------------------------------------------------------------------------------------|
| TR01      | Ensure Sub-2s Response Times        | The system should have response times shorter than 2 seconds to ensure the user's attention (Performance).    |
| TR02      | Handle Runtime Errors              | The system must be prepared to handle and continue operating when runtime errors occur (Robustness).          |
| TR03      | Ensure Scalability                 | The system must be prepared to deal with the growth in the number of users and their actions (Scalability).  |
| TR04      | Ensure Accessibility for Everyone   | The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the web browser they use (Accessibility). |

Table 8: YourOwnBuild technical requirements

#### 3.3. Restrictions
| Identifier | Name             | Description                                      |
|------------|------------------|--------------------------------------------------|
| R01        | Deadline         | The system should be ready to be used by the end of the semester. |

Table 9: YourOwnBuild restrictions

---


## A3: Information Architecture

> This artifact presents a brief overview of the information architecture of the system to be developed. It has the following goals:

Help to identify and describe the user requirements, and raise new ones;

Preview and empirically test the user interface of the product to be developed;

Enable quick and multiple iterations on the design of the user interface.

>This artifact includes two elements:

A sitemap, defining how the information is organized in pages;

A set of wireframes, defining the functionality and the content for each page. Wireframes are designed for at least two of the most important pages.


### 1. Sitemap

> Sitemap presenting the overall structure of the web application.  

![Diagrama_sem_nome drawio](https://github.com/domingosneto03/YourOwnBuild/assets/94236502/99a39152-3e78-44f3-b31c-eb4905d0d023)

Figure 2: YourOwnBuild sitemap

### 2. Wireframes

> Wireframes for the 'My Projects' page and the 'Project Tasks' page.


#### UI01: My projects

![image](https://github.com/domingosneto03/YourOwnBuild/assets/94236502/39433d1e-8d1f-4943-9ddd-cc1031a24b77)

Figure 3: YourOwnBuild wireframe 1


Wireframe 1:
1. Buttons to search, watch notifications and go to the profile page.
2. Logo of the site on top left.
3. Left sidebar for easy access to "My projects", "My team" and "Project tasks" pages.
4. Button "Homepage" for easy access to the homepage of the website.
5. Button "Labels" with dropdown that contains all the labels in a list.
6. Button "Settings" for easy access to the settings page.
7. Buttons "About us", "FAQ" and "Help" to easy access to each one of its pages. 
8. Projects lists are shown on the middle of the screen.

#### UI02: Project tasks

![image (1)](https://github.com/domingosneto03/YourOwnBuild/assets/94236502/0fa693fd-f18d-4fb8-98ef-cc44b24d3cba)

Figure 4: YourOwnBuild wireframe 2

Wireframe 2:
1. We are now in the 'Project Tasks' page, where we can assign tasks to 'Pending', 'In Progress' or 'Completed', which every tasks have a label, a description and a priority.


---


## Revision history


### Artifacts: A1

**September 27:** \
Wrote basic project vision. \
**by:** \
Tomás Câmara

**September 28:** \
Improved project vision. Created goals, motivation, main features and user profiles. \
**by:** \
Tomás Câmara \
Domingos Neto \
Gonçalo Matos

**October 2:** \
Improved project vision, goals, motivation, main features and user profiles based on feedback. \
**by:** \
Domingos Neto

### Artifacts: A2

**September 28:** \
Created user stories and improved them. \
**by:** \
Tomás Câmara \
Domingos Neto

### Artifacts: A3

**October 2:** \
Created sitemap and wireframe. \
**by:** \
Tomás Câmara \
Domingos Neto \
Gonçalo Matos

***
GROUP104, 21/09/2023

* Group member 1 Domingos Neto, up202108728@up.pt
* Group member 2 Tomás Câmara, up202108665@up.pt
* Group member 3 Gonçalo Matos, up202108761@up.pt
