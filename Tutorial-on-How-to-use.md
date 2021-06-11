The SQL to Create the related Table

/*All the commands below are entered after you have performed a successful ssh into the postgres*/
/*Password for postgres in Cloud SQL: ask me

CREATE DATABASE pathways_database;

\c pathways_database;

CREATE SCHEMA PATHWAYS_APP_DATABASE;

SET search_path TO PATHWAYS_APP_DATABASE;

/*Only not null the things that are primary or foreign keys*/
/*This should be obvious but create tables with zero dependency to other tables first (no foreign key references)*/

/*There should be 8 tables generated*/

/*At least the username and type is entried here*/
/*On every login could be done but expensive*/
CREATE TABLE ALL_USERS (
    username text NOT NULL,
    email text,
    user_password text,
    type_of_user text NOT NULL,
    CONSTRAINT pk_all_users PRIMARY KEY (username)
);

/*Company must be created first before setting the type of the user to "COMPANY"*/
CREATE TABLE COMPANY (
    id text NOT NULL,
    company_name text,
    company_description text,
    size text,
    avg_processing_time INT,
    industry text,
    location text,
    constraint pk_company PRIMARY KEY (id) 
);

/*Courses must be input before being suggested, this implies the input of course before recommendation algorithm execution*/
/*May imply the input of this before Job Opening*/
CREATE TABLE SUGGESTED_COURSES (
    name text,
    link_to_course text ,
    course_id text NOT NULL,
    constraint pk_suggested_courses PRIMARY KEY (course_id)
);

/*Whenever a user with the type "COMPANY" is created, also create user here*/
CREATE TABLE USER_COMPANY (
    company_id text NOT NULL,
    username text NOT NULL,
    constraint pk_user_company PRIMARY KEY (username),
    FOREIGN KEY (username) REFERENCES ALL_USERS(username) ON DELETE CASCADE,
    FOREIGN KEY (company_id) REFERENCES COMPANY(id) ON DELETE CASCADE
);

/*Whenever a user with the type "GENERAL" is created, also create user here*/
CREATE TABLE USER_GENERAL (
    username text NOT NULL,
    interest_subject text,
    interest_job text,
    profile_picture text,
    short_description text,
    CONSTRAINT pk_user_general PRIMARY KEY(username),
    FOREIGN KEY (username) REFERENCES ALL_USERS(username) ON DELETE CASCADE
);

/*Company name is irrelevant to the company that we have stored in our database. It could be any company, even those that we haven't recorded yet*/
CREATE TABLE EXPERIENCE (
    order_no text NOT NULL,
    username text NOT NULL,
    position text NOT NULL,
    company_name text NOT NULL,
    start_date text NOT NULL,
    end_date text NOT NULL,
    position_description text NOT NULL,
    CONSTRAINT pk_experience PRIMARY KEY(order_no, username),
    FOREIGN KEY (username) REFERENCES USER_GENERAL (username)
);

/*Only User COMPANY can create this. Make sure that the user already recorded in USER_COMPANY table before adding job opening*/
CREATE TABLE JOB_OPENING (
    id text NOT NULL,
    title text,
    company text NOT NULL,
    location text,
    salary text,
    job_description text,
    username_of_creator text NOT NULL,
    CONSTRAINT pk_job_opening PRIMARY KEY (id),
    FOREIGN KEY (username_of_creator) REFERENCES USER_COMPANY (username) ON DELETE CASCADE
);

/*Done challenges could be anything, but I recommend either bitmask or json string filled with a set*/
CREATE TABLE USER_GENERAL_APPLIES_JOB_OPENING (
    username text NOT NULL,
    job_id text NOT NULL,
    done_challenges text NOT NULL,
    constraint pk_user_general_applies_job_opening PRIMARY KEY (username, job_id),
    FOREIGN KEY (username) REFERENCES USER_GENERAL (username) ON DELETE CASCADE,
    FOREIGN KEY (job_id) REFERENCES JOB_OPENING (id) ON DELETE CASCADE
);

/*Make sure that the JOB_OPENING is input before CHALLENGES*/
CREATE TABLE CHALLENGES (
    task_title text,
    task_type text NOT NULL,
    data_related text,
    job_opening_id text NOT NULL,
    order_number text,
    CONSTRAINT pk_challenges PRIMARY KEY (job_opening_id, order_number),
    FOREIGN KEY (job_opening_id) REFERENCES JOB_OPENING(id) ON DELETE CASCADE
);

/*Whenever a course is suggested for a specific job, create an entry here*/
/*The algo for suggesting courses has to be run after JOB_OPENING has been input*/
CREATE TABLE JOB_OPENING_HAS_SUGGESTED_COURSES(
    job_opening_id text NOT NULL,
    course_id text NOT NULL,
    CONSTRAINT pk_job_opening_has_suggested_courses PRIMARY KEY (job_opening_id, course_id),
    FOREIGN KEY (job_opening_id) REFERENCES JOB_OPENING(id) ON DELETE CASCADE,
    FOREIGN KEY (course_id) REFERENCES SUGGESTED_COURSES(course_id) ON DELETE CASCADE
);

/*Create this after challenges*/
CREATE TABLE USER_GENERAL_DOES_CHALLENGES (
    username text,
    job_opening_id text NOT NULL,
    order_number text,
    data_related text NOT NULL,
    CONSTRAINT pk_user_general_does_challenges PRIMARY KEY (username, job_opening_id, order_number),
    FOREIGN KEY (username) REFERENCES USER_GENERAL(username) ON DELETE CASCADE,
    FOREIGN KEY (job_opening_id, order_number) REFERENCES CHALLENGES(job_opening_id, order_number) ON DELETE CASCADE
);

There are several operations supported by the API, namely List One, List All, Delete and Insert.

For insert, no need to change anything.
For list all, change /insert/ with /list
for list one, change /insert/ with /get_or_delete/id or /get_or_delete/id/id2 and use GET mode
for delete, change /insert/ with /get_or_delete/id or /get_or_delete/id/id2 and use DELETE mode

use MODE POST for Insert operations

replace http://localhost:8000 with http://35.223.231.127:8000/ if not connecting locally

Json String cannot have an apostrophe. Maybe if made using a library e.g. GSON can.


All this JSON is already sorted. Input data into the database sequentially in the order.

ALL USERS: http://localhost:8000/api/all_users/insert/
Primary Key is Username. Type of user there are two ways to fill it, yaitu GENERAL dan COMPANY

{
    "username": "test_user_general",
    "email": "test_user_general@test.com",
    "user_password": "-",
    "type_of_user": "GENERAL"
}

{
    "username": "test_user_company",
    "email": "test_user_general@test.com",
    "user_password": "-",
    "type_of_user": "COMPANY"
}

USER GENERAL: http://localhost:8000/api/user_general/insert/
For some reasons you cannot input escaped apostrophe

{
    "username": "test_user_general",
    "interest_subject": "Python Object-Oriented_Programming Android_Development",
    "interest_job": "Machine Learning Engineer",
    "profile_picture": "https://suaraborneo.co.id/wp-content/uploads/2020/05/783px-Test-Logo.svg_-1-750x359.png",
    "short_description": "Im an Aspring Machine Learning Engineer specializing in assisting small teams (five-10 people) optimize their time and workflows so businesses can grow without adding more headcount and reps can advance their careers."
}

COMPANY:  http://localhost:8000/api/company/insert/
{
    "id": "1",
    "company_name": "Bethesda Softworks",
    "company_description": "Bethesda Softworks is a good company. We make software that has no bugs.",
    "size": "200",
    "avg_processing_time": "2",
    "industry": "Software",
    "location": "Cleveland, Ohio"
}

USER_COMPANY: http://localhost:8000/api/user_company/insert/
{
    "company_id": "1",
    "username": "test_user_company"
}

JOB OPENING: http://localhost:8000/api/job_opening/insert/

{
    "id": "1",
    "title": "Machine Learning Engineer",
    "company": "Bethesda Softworks",
    "location": "Cincinatti, Ohio",
    "salary": "120000000",
    "job_description": "Sample Job Description Here",
    "username_of_creator": "test_user_company"
}

CHALLENGES: http://localhost:8000/api/challenges/insert/

data_related is a json string

{
    "task_title": "Code Hello World",
    "task_type": "Coding_Challenge",
    "data_related": "{\"task\": \"Create a function that prints hello world\", \"link_to_bucket\": \"www.google.com\", \"link_to_test_cases\": \"www.yahoo.com\"}",
    "job_opening_id": "1",
    "order_number": "1"
}

{
    "task_title": "Create a Hello World App",
    "task_type": "Mini_Project_Django",
    "data_related": "{\"task\": \"Create a webpage that contains Hello World in the body\", \"link_to_boilerplate\": \"www.google.com\" }",
    "job_opening_id": "2",
    "order_number": "2"
}

{
    "task_title": "Complete the Jupyter Notebook",
    "task_type": "Mini_Project_Jupyter",
    "data_related": "{\"task\": \"Look at the Jupyter Notebook for tasks\", \"link_to_boilerplate\": \"www.google.com\" }",
    "job_opening_id": "1",
    "order_number": "3"
}


{
    "task_title": "Video Interview Stage 1",
    "task_type": "Video_Interview",
    "data_related": "{\"task\": \"What is your opinion about creating Hello World apps?\" }",
    "job_opening_id": "1",
    "order_number": "4"
}

{
    "task_title": "Answer the Questions",
    "task_type": "Multiple_Choice",
    "data_related": "{ \"Question\" : [\"Are You God\", \"1 + 2 =\"], \"Choice\" :[[\"Yes\", \"No\", \"Maybe\", \"I dont know\"], [\"1\", \"2\", \"3\", \"4\"]], \"Answer\": [1, 2]}",
    "job_opening_id": "1",
    "order_number": "5"
}

For the Related Data above, the actual format is as below, just escape it
{ 
  "Question" : ["Are You God", "1 + 2 ="],
  "Choice" :[["Yes", "No", "Maybe", "I don't know"], ["1", "2", "3", "4"]],
  "Answer": [1, 2]
}


SUGGESTED COURSES: http://localhost:8000/api/suggested_courses/insert/

{
    "name": "Python Engineering 101",
    "link_to_course": "www.google.com",
    "course_id": "1"
}

insert INTO suggested_course (name, link_to_course, course) values ('Python', 'www.google.com', '1');



JOB_OPENING_HAS_SUGGESTED_COURSES:http://localhost:8000/api/job_opening_has_suggested_courses/insert/
Ini IDNYA 2

{
    "job_opening_id": "1",
    "course_id": "1"
}

USER_GENERAL_APPLIES_JOB_OPENING: http://localhost:8000/api/user_general_applies_job_opening/insert/
{
    "username": "test_user_general",
    "job_id": "1",
    "done_challenges": "0"
}

EXPERIENCE: http://localhost:8000/api/experience/insert/
{
    "order_no": "1",
    "username": "test_user_general",
    "position": "Machine Learning Intern",
    "company_name": "Machine Learning Company",
    "start_date": "22-01-2020",
    "end_date": "22-01-2021",
    "position_description": "I assisted Junior Level Engineers in writing the code."
}


USER_GENERAL_DOES_CHALLENGES: http://localhost:8000/api/user_general_does_challenges/get_or_delete/id/id2
For this you have 3 primary keys:  http://localhost:8000/api/user_general_does_challenges/get_or_delete/id/id2/id3
Username, job_opening_id(from challenges), order_number (from challenges)

{
    "username": "test_user_general",
    "job_opening_id": "1",
    "order_number": "1",
    "data_related": "{\"link_to_results_bucket\": \"www.yahoo.com\"}"
}


id = username queried
CUSTOM_QUERY: http://35.223.231.127:8000/api/custom_query/list_by_username/id

The above link executes the query below

select A.task_title, A.data_related
from challenges A 
inner join (select * from user_general_does_challenges where username = '{id}') B 
ON A.job_opening_id = B.job_opening_id AND A.order_number = B.order_number;


Refer to this for the creation of the API: https://docs.djangoproject.com/en/3.2/topics/db/sql/



