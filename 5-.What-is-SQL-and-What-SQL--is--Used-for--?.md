# SQL stands for Structured Query Language. It is a language used to communicate with databases.SQL is a language used to create, manage, and retrieve data from databases.
   

  SQL helps you to:

    . Store data in a database

     . Retrieve data from a database

      . Update data in a database

       . Delete data from a database

        . Create and manage tables

  SQL commands are mainly divided into 5 types.
    
   1. DDL (Data Definition Language)-Used to create or modify database objects like tables.
   2. DML (Data Manipulation Language)-Used to add, update, or delete data in a table.
   3. DQL (Data Query Language)-Used to retrieve data from the database.
   4. DCL (Data Control Language)-Used to control access or permissions.
   5. TCL (Transaction Control Language)-Used to manage transactions in the database.









#  1. Select all columns from the EMPLOYEES table.
   ##  Structure-Desc employees;
<img width="1397" height="563" alt="image" src="https://github.com/user-attachments/assets/024d4212-486c-4c7c-adab-d736ce21215a" />
  2.  Retrieve the first and last names of all employees.


        Structure - select <field name>,<field name> from <table name>;
<img width="1407" height="975" alt="image" src="https://github.com/user-attachments/assets/63b37a7d-9bef-46ae-8017-6c59154fd6e0" />
  3.  Show all employees whose salary greater then 4000 or less then 14000.


       select employee_id,first_name,salary from employees where salary < 4000 and salary > 14000;
 
<img width="1361" height="942" alt="image" src="https://github.com/user-attachments/assets/bba59bde-38da-4a39-a9d8-3f79bcdbe196" />

#  4. List employees whose salary is greater than 5000.




        select employee_id,first_name,salary from employees where salary < 5000;

<img width="1303" height="1012" alt="image" src="https://github.com/user-attachments/assets/7ff0ba68-d025-45df-bd60-1651001050cd" />

# 5.  Find employees who work in department 90.



     select employee_id,first_name,department_id from employees where department_id=90;

<img width="1242" height="992" alt="image" src="https://github.com/user-attachments/assets/28b59e84-bbf3-49b2-b087-5b550ba62c58" />

#  6.Display employees whose job_id is 'MAN'.




      select employee_id,first_name,job_id from employees where job_id like '_%MAN';

<img width="1238" height="1015" alt="image" src="https://github.com/user-attachments/assets/c025639c-68b9-4f97-8713-8f3a7f21b4cf" />

# 7.List employees without department

<img width="1682" height="970" alt="image" src="https://github.com/user-attachments/assets/f5604e0d-4cb9-4cc5-a9c1-62ec13d159db" />

# 8.Show employees with a commission percentage.

<img width="1392" height="932" alt="image" src="https://github.com/user-attachments/assets/21bfa5fa-23ec-4965-8933-212be1e2ce30" />

<img width="990" height="500" alt="image" src="https://github.com/user-attachments/assets/8296a621-68ec-4783-be71-14e816e99c93" />


# 9.Get employees without a manager.

<img width="1798" height="952" alt="image" src="https://github.com/user-attachments/assets/05205523-61f5-41f9-b89d-d20ba95c8007" />

# 10.Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total
Salary = Salary +HRA-PF.

<img width="1358" height="648" alt="image" src="https://github.com/user-attachments/assets/79328d77-fde9-4448-9b45-8e8c5939652d" />

#  11.Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total
Salary = Salary +HRA-PF.


    select employee_id,first_name,salary "monthly salary",salary*.10 pf,salary*.12 HRA,salary + (salary*.12)- (salary*.10) as "final salary" from employees;



<img width="1530" height="967" alt="image" src="https://github.com/user-attachments/assets/76780f9e-b934-4091-8810-bf95a2737eeb" />



# 12. Select the employees whose last name start with ‘L’.

     

select employee_id,first_name,last_name,salary from employees where last_name like 'L%';

<img width="1106" height="681" alt="image" src="https://github.com/user-attachments/assets/c095365b-ea01-47ce-8a9d-c4be90411ba0" />

# 13. Select job IDs from employees table.
   


        select job_id from employees;


<img width="855" height="1022" alt="image" src="https://github.com/user-attachments/assets/2a39d491-a11c-49a5-afe0-886f95e1ef3a" />

# 14.Find the employees in department 50.







     select employee_id,first_name,department_id from employees where department_id=50;


<img width="1377" height="971" alt="image" src="https://github.com/user-attachments/assets/c25bd374-4919-48f2-831c-1f6f242ecf53" />

# 15.List employees with first names starting with 'A'.




     select employee_id,first_name,last_name from employees where first_name like 'A%';

<img width="1358" height="976" alt="image" src="https://github.com/user-attachments/assets/c1118a93-892e-412a-a002-9ff8fb507465" />

# 16. Find employees whose names contain the letter 'e'.



   select employee_id,first_name,last_name from employees where first_name like '%e%' and last_name like '%e%';

<img width="1143" height="1011" alt="image" src="https://github.com/user-attachments/assets/40dd65a2-8f85-49ba-9993-dcf808880893" />

# 17.Display employees having First Name start with ‘P’ and working in department 80.




     select employee_id,first_name,department_id from employees 
     where first_name like'P%' and department_id=80;

  <img width="1202" height="1008" alt="image" src="https://github.com/user-attachments/assets/df2f46bd-8667-48c0-b323-c9f97e14eb13" />

# 18.  Show the full name (first + last name) of each employee.


          select employee_id,first_name|| ' '|| last_name"full name" from employees;

<img width="1555" height="931" alt="image" src="https://github.com/user-attachments/assets/91610826-0725-49c5-9152-a3380a93800d" />

# 19. List employees where the salary is between 3000 and 6000.



        select employee_id,first_name,salary from employees
        where salary between 3000 and 6000;

<img width="1122" height="702" alt="image" src="https://github.com/user-attachments/assets/c8dcdf7b-d830-4693-9408-65c310e0a2e1" />

# 20.  Show the employee’s first name who receive a commission.


     select employee_id,first_name,commission_pct from employees
     where commission_pct is not null;
<img width="1258" height="963" alt="image" src="https://github.com/user-attachments/assets/f2452296-3ca1-4fed-9cbb-362f315fbcfb" />

# 21. List employees who don’t receive a commission.




      select employee_id,first_name,commission_pct from employees
     where commission_pct is  null;

<img width="1332" height="748" alt="image" src="https://github.com/user-attachments/assets/4ed5e41f-8bb9-4030-8082-7de74ec80463" />




















