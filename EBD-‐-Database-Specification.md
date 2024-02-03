# EBD: Database Specification Component

> YourOwnBuild is set to be a crucial asset to assist you in planning your computer project. However, it's not just a project management tool. In fact, it is a platform designed to empower individuals in the informatics field, streamlining project creation, management, and collaboration. With its user-friendly features and diverse user roles, YourOwnBuild is going to revolutionize the way software projects are planned and executed.

## A4: Conceptual Data Model

> The Conceptual Data Model contains the identification and description of the entities and relationships that are relevant to the database specification.
> A UML class diagram is used to document the model.

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.  
> For each class, the attributes, associations and constraints are included in the class diagram for the YourOwnBuild platform.`

![finalTable drawio (1)](https://github.com/domingosneto03/YourOwnBuild/assets/94236502/0cb12711-2532-4aab-8677-9538d0faa2f5)

### 2. Additional Business Rules
 
| Identifier | Name              | Description                                                                                      |
|------------|-------------------|--------------------------------------------------------------------------------------------------|
| BR07       | Project Creator   | The creator of a project is by default the Coordinator                                           |
| BR08       | Notifications     | All notification types (exept user_notification) are received by everyone that is in the project |
| BR09       | User Notification | This type of notification is received either the Coordinator or an User outside the project       |
| BR10       | Private Project   | If a project is not public, an user can't join unless it recieves an invitation.                 |
| BR11       | Task Creator      | The creator of a task is not necessarily responsible for that task                               |
| BR12       | Promotion | A Coordinator can promote a Project Member to Coordinator |



---


## A5: Relational Schema, validation and schema refinement

> This artifact contains the Relational Schema obtained by mapping from the Conceptual Data Model. To validate the Relational Schema obtained from the Conceptual Data Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished.

### 1. Relational Schema

> The Relational Schema includes the relation schemas, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE (UK), DEFAULT (DF), NOT NULL (NN), CHECK (CK).  
> Relation schemas are specified in the compact notation:  

| Relation reference | Relation Compact Notation                                                                                                                                          |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| R01                | users(**id**, name, username UK **NN**, password **NN**, email UK **NN**, name **NN**, bio, admin **NN** **DF**, blocked **NN** **DF**)                                  |
| R02                | task(**id**, id_creator -> users **NN**, id_project -> project **NN**, name **NN**, label **NN**, is_completed **NN** **DF** false, date_created **NN**, due_date **NN** **CK** due_date >= date_created, priority **NN** **DF**) |
| R03                | comment(**id**, **id_user** -> users, id_task -> task **NN**, content **NN**, date **NN**)                                                                                                  |
| R04                | project(**id**, id_creator -> users **NN**, name **NN**, description, is_public **NN** **DF** false, date_created **NN**)                                                                         |
| R05                | member(**id**, id_user -> users **NN**, id_project -> project **NN**,  role **NN** **DF**)                                            |
| R06                | notifications(**id**, id_user -> users, date **NN**, seen **NN** **DF** false)                                                                                           |
| R07                | responsible(**id_user** -> users, **id_task** -> task)                                                                                                                      |
| R08                | invited(**id_user** -> users, id_project -> project)                                                                                                                    |
| R09                | request_join(**id_user** -> users, **id_project** -> project)                                                                                                               |
| R10                | task_notification(**id** -> notifications, id_task -> task **NN**, notification_type **NN** **CK** notification_type **IN** task_notification_types)                                                 |
| R11                | comment_notification(**id** -> notifications, id_comment -> comment **NN**, notification_type **NN** **CK** notification_type **IN** comment_notification_types)                                     |
| R12                | user_notification(**id** -> notifications, id_user -> users **NN**, notification_type **NN** **CK** notification_type **IN** user_notification_types)                                                 |
| R13                | project_notification(**id** -> notifications, id_project -> project **NN**, notification_type **NN** **CK** notification_type **IN** project_notification_types)                                     |
| R14                | admin_action(**id**, id_admin -> users **NN**, id_user -> users **NN**, is_blocking **NN**, justification **NN**)                                     |

Note: Since this table was made in markdown, all primary keys are bold and not capitalized instead of underlined.


### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:  

| Domain Name                | Domain Specification                                                     |
|----------------------------|--------------------------------------------------------------------------|
| task_notification_types    | ENUM ('new_task', 'task_completed', 'deadline_proximity')                |
| comment_notification_types | ENUM  ('new_comment)                                                     |
| user_notification_types    | ENUM ('join_accepted', 'invitation_accepted')                            |
| project_notification_types | ENUM ('member_joined', 'member_left', 'new_coordinator', 'request_join') |
| member_types               | ENUM ('coordinator, 'project_member')                                    |
| priority_types             | ENUM ('high', 'medium', 'low')                                           |


### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

| **TABLE R01**   | User               |
| --------------  | ---                |
| **Keys** | {id} |
| **Functional Dependencies** | |
| FD0101 | {id} → {username, password, email, name, is_admin} |
| **Normal Form** | BCNF |

| **TABLE R02**   | Task               |
| --------------  | ---                |
| **Keys** | {id} |
| **Functional Dependencies** | |
| FD0201 | {id} -> {id_creator, id_project, name, label, date_created, due_date, prioriy} |
| **Normal Form** | BCNF |

| **TABLE R03**   | Comment               |
| --------------  | ---                |
| **Keys** | {id} |
| **Functional Dependencies** |  |
| FD0301 | {id} -> {id_user, id_task, content, date} |
| **Normal Form** | BCNF |

| **TABLE R04**   | Project               |
| --------------  | ---                |
| **Keys** | {id} |
| **Functional Dependencies** | |
| FD0401 | {id} -> {id_creator, name, date_created} |
| **Normal Form** | BCNF |

| **TABLE R05**   | Member             |
| --------------  | ---                |
| **Keys** | {id_user}, {id_project} |
| **Functional Dependencies** | |
| FD0401 | {id} -> {id_user, id_project} |
| **Normal Form** | BCNF |

| **TABLE R06**   | Notification               |
| --------------  | ---                |
| **Keys** | {id} |
| **Functional Dependencies** | |
| FD0401 | {id} -> {id_user, date} |
| **Normal Form** | BCNF |

| **TABLE R07**   | Responsible               |
| --------------  | ---                |
| **Keys** | {id_user}, {id_task} |
| **Functional Dependencies** | none |
| **Normal Form** | BCNF |

| **TABLE R08**   | Invited               |
| --------------  | ---                |
| **Keys** | {id_user}, {id_project} |
| **Functional Dependencies** | none |
| **Normal Form** | BCNF |

| **TABLE R09**   | Request join               |
| --------------  | ---                |
| **Keys** | {id_user}, {id_project} |
| **Functional Dependencies** | none |
| **Normal Form** | BCNF |

| **TABLE R10**   | Task notification               |
| --------------  | ---                |
| **Keys** | {id} |
| **Functional Dependencies** | |
| FD1501 | {id} → {id_task, notification_type} |
| **Normal Form** | BCNF |

| **TABLE R11**   | Comment notification               |
| --------------  | ---                |
| **Keys** | {id} |
| **Functional Dependencies** | |
| FD1601 | {id} → {id_comment, notification_type} |
| **Normal Form** | BCNF |

| **TABLE R12**   | User notification               |
| --------------  | ---                |
| **Keys** | {id} |
| **Functional Dependencies** | |
| FD1701 | {id} → {id_user, notification_type} |
| **Normal Form** | BCNF |

| **TABLE R13**   | Project notification               |
| --------------  | ---                |
| **Keys** | {id} |
| **Functional Dependencies** | |
| FD1801 | {id} → {id_project, notification_type} |
| **Normal Form** | BCNF |

| **TABLE R14**   | Admin Action               |
| --------------  | ---                |
| **Keys** | {id} |
| **Functional Dependencies** | |
| FD1801 | {id} → {id_admin, id_user, justification} |
| **Normal Form** | BCNF |
>In this format, each table is assessed for its functional dependencies and its compliance with BCNF. >Tables with no provided functional dependencies are marked as BCNF based on the assumption that they have no partial or transitive dependencies.

---


## A6: Indexes, triggers, transactions and database population

> The provided artifact encompasses the database's physical schema, indexes, data integrity rules through triggers, and user-defined functions. It additionally outlines database transactions with specified isolation levels and justifications to ensure data integrity in concurrent access scenarios. Moreover, it includes the database's workload and a comprehensive creation script with SQL for integrity constraints, indexes, and triggers, along with a separate script containing INSERT statements for database population.

### 1. Database Workload
 
> In order to develop a database with good design, it is essential to comprehend the growth of a table and how many times it will be accessed. The table below shows said predictions:

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
|------------|-------------------------|--------------------|-------------------|
| RS01       | users                    | 10k                | 10                |
| RS02       | task                   | 10k                  | 10                 |
| RS03       | comment                 | 1k                 | 100                |
| RS04       | project                  | 10k                | 10                |
| RS05       | member             | 1k                 | 100                |
| RS06       | notifications                 | 100k                | 10               |
| RS07       | responsible                | 1k                  | 100                 |
| RS08       | invited    | 100                | 100               |
| RS09       | request_join       | 100                | 100               |
| RS10       | task_notification    | 1k                | 100               |
| RS11       | comment_notification    | 1k                | 100               |
| RS12       | user_notification    | 100                | 100               |
| RS13       | project_notification    | 100                | 100               |
| RS14      | admin_action    | 10                | 10               |

### 2. Proposed Indices

#### 2.1. Performance Indices
 
> Indices proposed to improve performance of the identified queries.

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | notifications    |
| **Attribute**       | id_user   |
| **Type**            | B-tree           
| **Cardinality**     | medium |
| **Clustering**      | Yes                |
| **Justification**   | The 'notifications' table has considerable size, and various operations frequently target the 'id_user' column to determine which users have been notified. While hash type indexes might be initially seen as fitting for exact matches, the need for clustering, which isn't feasible with hash type indexes, led us to choose a b-tree index. Given the table's low update frequency and the medium cardinality of 'id_user', a b-tree index with clustering provides an optimized solution.   |
| `SQL code`          |   CREATE INDEX idx_user_notification ON notifications USING btree (id_user); <br> <br> CLUSTER notifications USING idx_user_notification;    |


| **Index**           | IDX02                                  |
| ---                 | ---                                    |
| **Relation**        | comment    |
| **Attribute**       | id_task   |
| **Type**            | B-tree            |
| **Cardinality**     | medium |
| **Clustering**      | Yes             |
| **Justification**   | The 'comment' table, being substantial in size, often necessitates efficient querying for all comments related to a specific task. The 'id_task' column is pivotal for such look-ups. An index becomes indispensable for swift retrievals, especially for operations that are concentrated on fetching comments for a particular task. A b-tree type was chosen as it not only suits exact matches but also supports clustering, enhancing the query performance even further. Given the moderate cardinality of 'id_task' and the importance of quickly accessing all task-related comments, this approach is deemed optimal.  |
| `SQL code`          |  CREATE INDEX idx_user_comment ON comment USING btree (id_task   ); <br> <br> CLUSTER comment USING idx_user_comment;    |

| **Index**           | IDX03                                  |
| ---                 | ---                                    |
| **Relation**        | task |
| **Attribute**       | is_completed, priority |
| **Type**            | B-tree            |
| **Cardinality**     | high |
| **Clustering**      | No |
| **Justification**   | In a project management context, tasks are often queried based on their completion status and priority. Using a B-tree index on these attributes allows for efficient range queries and can effectively support queries that involve sorting and filtering tasks based on these criteria. Since both is_completed and priority attributes are likely to have a significant number of read operations compared to writes, this index would speed up these read operations without causing substantial overhead due to index maintenance during write operations. While is_completed might have a lower cardinality (typically boolean values), combining it with priority (which has higher cardinality) in a composite index would provide a good balance, making the index selective enough for efficient queries.  |
| `SQL code`          |  CREATE INDEX idx_priority_task ON task (is_completed, priority);   |



#### 2.2. Full-text Search Indices 

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.  

| **Index**           | IDX03                                  |
| ---                 | ---                                    |
| **Relation**        | project   |
| **Attribute**       | name, description  |
| **Type**            | GIN              |
| **Clustering**      | No                |
| **Justification**   | To offer comprehensive search capabilities for locating groups based on their names or descriptions, we've opted for the GIN index type. This choice is especially suitable as the indexed attributes, namely names and descriptions, are anticipated to remain largely consistent over time.    |
| `SQL code`        | 
```sql
-- Add column to group to store computed ts_vectors.
ALTER TABLE group
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
`CREATE FUNCTION project_search_update() RETURNS TRIGGER AS $$`BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.name), 'A') ||
         setweight(to_tsvector('english', NEW.description), 'B')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.name <> OLD.name OR NEW.description <> OLD.description) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.name), 'A') ||
             setweight(to_tsvector('english', NEW.description), 'B')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger before insert or update on group.
CREATE TRIGGER project_search_update
 BEFORE INSERT OR UPDATE ON group
 FOR EACH ROW
 EXECUTE PROCEDURE project_search_update();


-- Finally, create a GIN index for ts_vectors.
CREATE INDEX search_group_idx ON group USING GIN (tsvectors);
``` 
|

| **Index**           | IDX04                                  |
| ---                 | ---                                    |
| **Relation**        | task   |
| **Attribute**       | name, label|
| **Type**            | GIN              |
| **Clustering**      | No                |
| **Justification**   |  To be able to search for task by name and label faster   |
| `SQL code`        | 

```sql
-- Add column to task to store computed ts_vectors.
ALTER TABLE task
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
CREATE FUNCTION task_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.name), 'A') ||
         setweight(to_tsvector('english', NEW.label), 'B')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.name <> OLD.name OR NEW.label <> OLD.label) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.name), 'A') ||
             setweight(to_tsvector('english', NEW.label), 'B')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger before insert or update on task.
CREATE TRIGGER task_search_update
 BEFORE INSERT OR UPDATE ON task
 FOR EACH ROW
 EXECUTE PROCEDURE task_search_update();


-- Finally, create a GIN index for ts_vectors.
CREATE INDEX search_task_idx ON task USING GIN (tsvectors);
``` 
|

| **Index**           | IDX05                                  |
| ---                 | ---                                    |
| **Relation**        | user   |
| **Attribute**       | name |
| **Type**            | GIN              |
| **Clustering**      | No                |
| **Justification**   |  To be able to search for users by name faster   |
| `SQL code`        | 

```sql
-- Add column to user to store computed ts_vectors.
ALTER TABLE user
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
CREATE FUNCTION user_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.name), 'A')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.name <> OLD.name) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.name), 'A')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger before insert or update on user.
CREATE TRIGGER user_search_update
 BEFORE INSERT OR UPDATE ON user
 FOR EACH ROW
 EXECUTE PROCEDURE user_search_update();


-- Finally, create a GIN index for ts_vectors.
CREATE INDEX search_user_idx ON user USING GIN (tsvectors);
``` 
|

| **Index**           | IDX06                                  |
| ---                 | ---                                    |
| **Relation**        | comment   |
| **Attribute**       | content |
| **Type**            | GIN              |
| **Clustering**      | No                |
| **Justification**   |  To be able to search for comments by their content faster   |
| `SQL code`        | 

```sql
-- Add column to comment to store computed ts_vectors.
ALTER TABLE comment
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
CREATE FUNCTION comment_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.content), 'A')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.content <> OLD.content) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.content), 'A')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger before insert or update on comment.
CREATE TRIGGER comment_search_update
 BEFORE INSERT OR UPDATE ON comment
 FOR EACH ROW
 EXECUTE PROCEDURE comment_search_update();


-- Finally, create a GIN index for ts_vectors.
CREATE INDEX search_comment_idx ON comment USING GIN (tsvectors);
``` 
|

### 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

| **Trigger**      | TRIGGER01                              |
| ---              | ---                                    |
| **Description**  | A task can only be created if its due date is after its created date |
| `SQL code`                                             ||

```sql
-- Create the function
CREATE FUNCTION check_task_dates() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.due_date <= NEW.date_created THEN
       RAISE EXCEPTION 'The due_date must be later than date_created.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_check_task_dates
    BEFORE INSERT OR UPDATE ON task
    FOR EACH ROW
    EXECUTE PROCEDURE check_task_dates();
```

| **Trigger**      | TRIGGER02                              |
| ---              | ---                                    |
| **Description**  | The creator of a project is by default the Coordinator (BR07) |
| `SQL code`                                             ||

```sql
-- Create the function
CREATE OR REPLACE FUNCTION make_project_creator_coordinator() RETURNS TRIGGER AS $$
BEGIN
    -- Insert a new entry into the member table
    -- Set the role of the project creator to 'coordinator'
    INSERT INTO member (id_user, id_project, role)
    VALUES (NEW.id_creator, NEW.id, 'coordinator');

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

--Create the Trigger
CREATE TRIGGER trigger_default_project_coordinator
    AFTER INSERT ON project
    FOR EACH ROW
    EXECUTE FUNCTION make_project_creator_coordinator();
```

| **Trigger**      | TRIGGER03                              |
| ---              | ---                                    |
| **Description**  | If a project is private and the user is not the creator, the user can't join unless they receive an invitation. (BR10) |
| `SQL code`                                             ||

```sql
-- Create the function
CREATE FUNCTION check_project_invitation() RETURNS TRIGGER AS
$BODY$
BEGIN
    -- Check if the project is private
    IF (SELECT is_public FROM project WHERE id = NEW.id_project) = false THEN

        -- Check if the user being added is NOT the project creator
        IF NEW.id_user <> (SELECT id_creator FROM project WHERE id = NEW.id_project) THEN
            
            -- If not the creator, check for an invitation
            IF NOT EXISTS (SELECT 1 FROM invited WHERE id_user = NEW.id_user AND id_project = NEW.id_project) THEN
                RAISE EXCEPTION 'User must receive an invitation to join a private project';
            END IF;
        END IF;
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;


-- Create the trigger
CREATE TRIGGER trigger_check_project_invitation
    BEFORE INSERT OR UPDATE ON member
    FOR EACH ROW
    EXECUTE PROCEDURE check_project_invitation();
```

| **Trigger**      | TRIGGER04                              |
| ---              | ---                                    |
| **Description**  | If a user leaves a group, all other group members receive a notification about it |
| `SQL code`                                             ||

```sql
-- Step 1: Define the trigger function
CREATE OR REPLACE FUNCTION notify_users_on_leave()
RETURNS TRIGGER AS $$
BEGIN

  -- Insert notifications for all other users in the group
  INSERT INTO notifications (id_user, message, date)
  SELECT id_user, 
         'User with ID ' || OLD.id_user || ' has left the group.', 
         NOW()
  FROM group_users
  WHERE id_group = OLD.id_group AND id_user != OLD.id_user;

  RETURN NULL; -- Since it's an AFTER DELETE trigger, we don't need to return anything

END;
$$ LANGUAGE plpgsql;

-- Step 2: Create the trigger
CREATE TRIGGER tr_notify_users_on_leave
AFTER DELETE ON group_users
FOR EACH ROW
EXECUTE FUNCTION notify_users_on_leave();
```

| **Trigger**      | TRIGGER05                              |
| ---              | ---                                    |
| **Description**  | If an admin_action is created to block a user, the users table is updated to user is blocked |
| `SQL code`                                             ||

```sql
-- Step 1: Define the trigger function
CREATE OR REPLACE FUNCTION block_user() RETURNS TRIGGER AS $$
BEGIN
    -- Check if the action is to block the user
    IF NEW.is_blocking THEN
        -- Update the users table to set is_blocked to true for the user
        UPDATE users SET is_blocked = true WHERE id = NEW.id_user;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;


-- Step 2: Create the trigger
CREATE TRIGGER trigger_block_user
AFTER INSERT ON admin_action
FOR EACH ROW
EXECUTE FUNCTION block_user();
```

### 4. Transactions
 
> Transactions needed to assure the integrity of the data.  

| SQL Reference   | New Project Creation with Default Coordinator Role                    |
| --------------- | ----------------------------------- |
| Justification   | The isolation level is Repeatable Read, because, otherwise, an update of the notification table could happen, due to an insert in the table project_notification or a change in the member or creator tables committed by a concurrent transaction, and as a result, inconsistent data would be stored.  |
| Isolation level | Repeatable Read. |
| `Complete SQL Code`                                   ||


```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- Insert the new project into the `project` table
INSERT INTO project (name, description, is_public, date_created)
VALUES ($project_name, $project_description, $project_visibility, NOW());

-- Retrieve the ID of the newly created project
SELECT currval('project_id_seq') INTO $project_id;

-- Add the creator of the project as the default coordinator in the `member` table
INSERT INTO member (id_user, id_project, role)
VALUES ($creator_id, $project_id, 'coordinator');

-- Send a notification to the creator confirming the successful creation of the project
INSERT INTO notifications (id_user, date, seen)
VALUES ($creator_id, NOW(), false);

END TRANSACTION;

```

## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
> 
> The database creation script and the population script should be presented as separate elements.
> The creation script includes the code necessary to build (and rebuild) the database.
> The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

> The complete database creation must be included here and also as a script in the repository.

```sql
-----------------------------------------
-- Drop old schema
-----------------------------------------

DROP TABLE IF EXISTS users2 CASCADE;
DROP TABLE IF EXISTS task CASCADE; 
DROP TABLE IF EXISTS comment CASCADE; 
DROP TABLE IF EXISTS project CASCADE;
DROP TABLE IF EXISTS member CASCADE;
DROP TABLE IF EXISTS notifications CASCADE;
DROP TABLE IF EXISTS responsible CASCADE;
DROP TABLE IF EXISTS invited CASCADE;
DROP TABLE IF EXISTS request_join CASCADE;
DROP TABLE IF EXISTS task_notification CASCADE;
DROP TABLE IF EXISTS comment_notification CASCADE;
DROP TABLE IF EXISTS user_notification CASCADE;
DROP TABLE IF EXISTS project_notification CASCADE;
DROP TABLE IF EXISTS admin_action CASCADE;

DROP TYPE IF EXISTS task_notification_types;
DROP TYPE IF EXISTS comment_notification_types;
DROP TYPE IF EXISTS user_notification_types;
DROP TYPE IF EXISTS project_notification_types;
DROP TYPE IF EXISTS member_types;
DROP TYPE IF EXISTS priority_types;

DROP FUNCTION IF EXISTS project_search_update CASCADE;
DROP FUNCTION IF EXISTS task_search_update CASCADE;
DROP FUNCTION IF EXISTS user_search_update CASCADE;
DROP FUNCTION IF EXISTS comment_search_update CASCADE;
DROP FUNCTION IF EXISTS check_task_dates CASCADE;
DROP FUNCTION IF EXISTS check_project_invitation CASCADE;
DROP FUNCTION IF EXISTS make_project_creator_coordinator CASCADE;
DROP FUNCTION IF EXISTS notify_users_on_leave CASCADE;
DROP FUNCTION IF EXISTS block_user CASCADE;

DROP TRIGGER IF EXISTS project_search_update_trigger ON project CASCADE;
DROP TRIGGER IF EXISTS task_search_update_trigger ON task CASCADE;
DROP TRIGGER IF EXISTS user_search_update_trigger ON users2 CASCADE;
DROP TRIGGER IF EXISTS comment_search_update_trigger ON comment CASCADE;
DROP TRIGGER IF EXISTS trigger_check_task_dates ON task CASCADE;
DROP TRIGGER IF EXISTS trigger_default_project_coordinator ON project CASCADE;
DROP TRIGGER IF EXISTS tr_notify_users_on_leave ON member CASCADE;
DROP TRIGGER IF EXISTS trigger_block_user ON admin_action CASCADE;
DROP TRIGGER IF EXISTS trigger_check_project_invitation ON member CASCADE;


DROP INDEX IF EXISTS idx_user_notification CASCADE;
DROP INDEX IF EXISTS idx_user_comment CASCADE;
DROP INDEX IF EXISTS idx_priority_task CASCADE;
DROP INDEX IF EXISTS search_project_idx CASCADE;
DROP INDEX IF EXISTS search_task_idx CASCADE;
DROP INDEX IF EXISTS search_user_idx CASCADE;
DROP INDEX IF EXISTS search_comment_idx CASCADE;


-----------------------------------------
-- Types
-----------------------------------------

CREATE TYPE task_notification_types AS ENUM ('new_task', 'task_completed', 'deadline_proximity');
CREATE TYPE comment_notification_types AS ENUM ('new_comment');
CREATE TYPE user_notification_types AS ENUM ('join_accepted', 'invitation_accepted');
CREATE TYPE project_notification_types AS ENUM ('member_joined', 'member_left', 'new_coordinator', 'request_join');
CREATE TYPE member_types AS ENUM ('coordinator', 'project_member');
CREATE TYPE priority_types AS ENUM ('low', 'medium', 'high');

-----------------------------------------
-- Tables
-----------------------------------------

CREATE TABLE users2 (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    name VARCHAR(255) NOT NULL,
    bio TEXT,
    is_admin BOOLEAN NOT NULL DEFAULT false,
    is_blocked BOOLEAN NOT NULL DEFAULT false
);

CREATE TABLE project (
    id SERIAL PRIMARY KEY,
    id_creator INT NOT NULL REFERENCES users2(id),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    is_public BOOLEAN NOT NULL DEFAULT false,
    date_created DATE NOT NULL
);

CREATE TABLE task (
    id SERIAL PRIMARY KEY,
    id_creator INT NOT NULL REFERENCES users2(id),
    id_project INT NOT NULL REFERENCES project(id),
    name VARCHAR(255) NOT NULL,
    label VARCHAR(255) NOT NULL,
    is_completed BOOLEAN NOT NULL DEFAULT false,
    date_created DATE NOT NULL,
    due_date DATE NOT NULL CHECK (due_date >= date_created),
    priority priority_types NOT NULL
);

CREATE TABLE comment (
    id SERIAL PRIMARY KEY,
    id_user INT NOT NULL REFERENCES users2(id),
    id_task INT NOT NULL REFERENCES task(id),
    content TEXT NOT NULL,
    date TIMESTAMP NOT NULL
);

CREATE TABLE member (
    id SERIAL PRIMARY KEY,
    id_user INT NOT NULL REFERENCES users2(id),
    id_project INT NOT NULL REFERENCES project(id),
    role member_types NOT NULL
);

CREATE TABLE notifications (
    id SERIAL PRIMARY KEY,
    id_user INT NOT NULL REFERENCES users2(id),
    date TIMESTAMP NOT NULL,
    seen BOOLEAN NOT NULL DEFAULT false
);

CREATE TABLE responsible (
    id_user INT NOT NULL REFERENCES users2(id),
    id_task INT NOT NULL REFERENCES task(id),
    PRIMARY KEY (id_user, id_task)
);

CREATE TABLE invited (
    id_user INT NOT NULL REFERENCES users2(id),
    id_project INT NOT NULL REFERENCES project(id),
    PRIMARY KEY (id_user, id_project)
);

CREATE TABLE request_join (
    id_user INT NOT NULL REFERENCES users2(id),
    id_project INT NOT NULL REFERENCES project(id),
    PRIMARY KEY (id_user, id_project)
);

CREATE TABLE task_notification (
    id INT PRIMARY KEY REFERENCES notifications (id),
    id_task INT NOT NULL REFERENCES task(id),
    notification_type task_notification_types NOT NULL
);

CREATE TABLE comment_notification (
    id INT PRIMARY KEY REFERENCES notifications (id),
    id_comment INT NOT NULL REFERENCES comment(id),
    notification_type comment_notification_types NOT NULL
);

CREATE TABLE user_notification (
    id INT PRIMARY KEY REFERENCES notifications (id),
    id_user INT NOT NULL REFERENCES users2(id),
    notification_type user_notification_types NOT NULL
);

CREATE TABLE project_notification (
    id INT PRIMARY KEY REFERENCES notifications (id),
    id_project INT NOT NULL REFERENCES project(id),
    notification_type project_notification_types NOT NULL
);

CREATE TABLE admin_action (
    id SERIAL PRIMARY KEY,
    id_admin INT NOT NULL REFERENCES users2(id),
    id_user INT NOT NULL REFERENCES users2(id),
    is_blocking BOOLEAN NOT NULL,
    justification TEXT NOT NULL
);

--IDX01
CREATE INDEX idx_user_notification ON notifications USING btree (id_user);  

CLUSTER notifications USING idx_user_notification;

--IDX02
CREATE INDEX idx_user_comment ON comment USING btree (id_task);   

CLUSTER comment USING idx_user_comment;

--IDX03
CREATE INDEX idx_priority_task ON task (is_completed, priority);

--IDX03
-- Add column to group to store computed ts_vectors.
ALTER TABLE project
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
CREATE FUNCTION project_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.name), 'A') ||
         setweight(to_tsvector('english', NEW.description), 'B')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.name <> OLD.name OR NEW.description <> OLD.description) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.description), 'A') ||
             setweight(to_tsvector('english', NEW.description), 'B')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger before insert or update on group.
CREATE TRIGGER project_search_update_trigger
 BEFORE INSERT OR UPDATE ON project
 FOR EACH ROW
 EXECUTE PROCEDURE project_search_update();


-- Finally, create a GIN index for ts_vectors.
CREATE INDEX search_project_idx ON project USING GIN (tsvectors);

--IDX04
-- Add column to task to store computed ts_vectors.
ALTER TABLE task
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
CREATE FUNCTION task_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.name), 'A') ||
         setweight(to_tsvector('english', NEW.label), 'B')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.name <> OLD.name OR NEW.label <> OLD.label) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.label), 'A') ||
             setweight(to_tsvector('english', NEW.label), 'B')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger before insert or update on task.
CREATE TRIGGER task_search_update_trigger
 BEFORE INSERT OR UPDATE ON task
 FOR EACH ROW
 EXECUTE PROCEDURE task_search_update();


-- Finally, create a GIN index for ts_vectors.
CREATE INDEX search_task_idx ON task USING GIN (tsvectors);

--IDX05
-- Add column to user to store computed ts_vectors.
ALTER TABLE users2
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
CREATE FUNCTION user_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.name), 'A')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.name <> OLD.name) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.label), 'A')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger before insert or update on user.
CREATE TRIGGER user_search_update_trigger
 BEFORE INSERT OR UPDATE ON users2
 FOR EACH ROW
 EXECUTE PROCEDURE user_search_update();


-- Finally, create a GIN index for ts_vectors.
CREATE INDEX search_user_idx ON users2 USING GIN (tsvectors);

--IDX06
-- Add column to comment to store computed ts_vectors.
ALTER TABLE comment
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
CREATE FUNCTION comment_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.content), 'A')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.content <> OLD.content) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.label), 'A')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger before insert or update on comment.
CREATE TRIGGER comment_search_update_trigger
 BEFORE INSERT OR UPDATE ON comment
 FOR EACH ROW
 EXECUTE PROCEDURE comment_search_update();


-- Finally, create a GIN index for ts_vectors.
CREATE INDEX search_comment_idx ON comment USING GIN (tsvectors);

--TRIGGER01
-- Create the function
CREATE FUNCTION check_task_dates() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.due_date <= NEW.date_created THEN
       RAISE EXCEPTION 'The due_date must be later than date_created.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_check_task_dates
    BEFORE INSERT OR UPDATE ON task
    FOR EACH ROW
    EXECUTE PROCEDURE check_task_dates();

--TRIGGER02
-- Create the function
CREATE OR REPLACE FUNCTION make_project_creator_coordinator() RETURNS TRIGGER AS $$
BEGIN
    -- Insert a new entry into the member table
    -- Set the role of the project creator to 'coordinator'
    INSERT INTO member (id_user, id_project, role)
    VALUES (NEW.id_creator, NEW.id, 'coordinator');

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

--Create the Trigger
CREATE TRIGGER trigger_default_project_coordinator
    AFTER INSERT ON project
    FOR EACH ROW
    EXECUTE FUNCTION make_project_creator_coordinator();

--TRIGGER03
-- Create the function
CREATE FUNCTION check_project_invitation() RETURNS TRIGGER AS
$BODY$
BEGIN
    -- Check if the project is private
    IF (SELECT is_public FROM project WHERE id = NEW.id_project) = false THEN

        -- Check if the user being added is NOT the project creator
        IF NEW.id_user <> (SELECT id_creator FROM project WHERE id = NEW.id_project) THEN
            
            -- If not the creator, check for an invitation
            IF NOT EXISTS (SELECT 1 FROM invited WHERE id_user = NEW.id_user AND id_project = NEW.id_project) THEN
                RAISE EXCEPTION 'User must receive an invitation to join a private project';
            END IF;
        END IF;
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;


-- Create the trigger
CREATE TRIGGER trigger_check_project_invitation
    BEFORE INSERT OR UPDATE ON member
    FOR EACH ROW
    EXECUTE PROCEDURE check_project_invitation();

--TRIGGER04
-- Step 1: Define the trigger function
CREATE OR REPLACE FUNCTION notify_users_on_leave()
RETURNS TRIGGER AS $$
BEGIN

  -- Insert notifications for all other users in the group
  INSERT INTO notifications (id_user, message, date)
  SELECT id_user, 
         'User with ID ' || OLD.id_user || ' has left the group.', 
         NOW()
  FROM member
  WHERE id_group = OLD.id_group AND id_user != OLD.id_user;

  RETURN NULL; -- Since it's an AFTER DELETE trigger, we don't need to return anything

END;
$$ LANGUAGE plpgsql;

-- Step 2: Create the trigger
CREATE TRIGGER tr_notify_users_on_leave
AFTER DELETE ON member
FOR EACH ROW
EXECUTE FUNCTION notify_users_on_leave();

--TRIGGER05
-- Step 1: Define the trigger function
CREATE OR REPLACE FUNCTION block_user() RETURNS TRIGGER AS $$
BEGIN
    -- Check if the action is to block the user
    IF NEW.is_blocking THEN
        -- Update the users table to set is_blocked to true for the user
        UPDATE users2 SET is_blocked = true WHERE id = NEW.id_user;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Step 2: Create the trigger
CREATE TRIGGER trigger_block_user
AFTER INSERT ON admin_action
FOR EACH ROW
EXECUTE FUNCTION block_user();

--TRANSACTION01
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- Insert the new project into the `project` table
INSERT INTO project (name, description, is_public, date_created)
VALUES ($project_name, $project_description, $project_visibility, NOW());

-- Retrieve the ID of the newly created project
SELECT currval('project_id_seq') INTO $project_id;

-- Add the creator of the project as the default coordinator in the `member` table
INSERT INTO member (id_user, id_project, role)
VALUES ($creator_id, $project_id, 'coordinator');

-- Send a notification to the creator confirming the successful creation of the project
INSERT INTO notifications (id_user, date, seen)
VALUES ($creator_id, NOW(), false);

END TRANSACTION;
```

### A.2. Database population

> Only a sample of the database population script may be included here, e.g. the first 10 lines.

```sql
INSERT INTO users2 (username, password, email, name, bio, is_admin, is_blocked)
VALUES
  ('john_doe', 'securepass', 'john.doe@example.com', 'John Doe', 'A software developer', false, false),
  ('alice_smith', 'password123', 'alice.smith@example.com', 'Alice Smith', 'A graphic designer', false, false),
  ('bob_jones', 'pass456', 'bob.jones@example.com', 'Bob Jones', 'An accountant', false, false),
  ('emma_white', 'secretword', 'emma.white@example.com', 'Emma White', 'A marketing specialist', false, false);

INSERT INTO project (id_creator, name, description, is_public, date_created)
VALUES
  (1, 'Project Alpha', 'A simple project for testing', true, '2023-01-15'),
  (2, 'Project Beta', 'An experimental project with new features', true, '2023-02-20'),
  (3, 'Project Gamma', 'A small project to demonstrate functionality', true, '2023-03-10'),
  (4, 'Project Delta', 'A project to explore different technologies', true, '2023-04-05');

INSERT INTO member (id_user, id_project, role)
VALUES
  (11, 1, 'project_member'),
  (12, 1, 'project_member');

```
---

## Revision history

### Artifacts: A4

**October 12:** \
Wrote basic UML diagram. \
**by:** \
Tomás Câmara \
Domingos Neto

**October 15:** \
Completed UML diagram. Created  additional business rules \
**by:** \
Domingos Neto

### Artifacts: A5

**October 16:** \
Created the relational schema and domains. \
**by:** \
Domingos Neto

**October 18:** \
Improved the relational schema. Created the schema validation. Basic SQL schema creation \
**by:** \
Domingos Neto


### Artifacts: A6

**October 20:** \
Calculated database workload\
**by:** \
Gonçalo Matos

**October 23:** \
Completed proposed indices with index, functions, triggers and transactions\
**by:** \
Tomás Câmara 

**October 24:** \
Completed SQL schema and population. Annexed all code in wiki. \
**by:** \
Tomás Câmara \
Domingos Neto

**November 16:** \
Fixed several class relations according to feedback \
**by:** \
Tomás Câmara

**November 18:** \
Fixed triggers, population and changed names to avoid names that already existed in FEUP server \
**by:** \
Tomás Câmara

***
GROUP104, 10/10/2023

* Group member 1 Domingos Neto, up202108728@up.pt
* Group member 2 Tomás Câmara, up202108665@up.pt (editor)
* Group member 3 Gonçalo Matos, up202108761@up.pt