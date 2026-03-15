# 1. Count the total number of employees.

    
   select count(employee_id) from employees;

  
<img width="917" height="475" alt="image" src="https://github.com/user-attachments/assets/839d7e63-3871-43e3-a2e9-3fc3eff6c255" />




  2. Get the average salary of all employees.



       select avg(salary) from employees;

 
<img width="751" height="246" alt="image" src="https://github.com/user-attachments/assets/90a7b948-3038-4788-81d3-5257c5a58ca9" />


3. Find the maximum salary in the company.


   select max(salary) from employees;

<img width="757" height="213" alt="image" src="https://github.com/user-attachments/assets/1f2759f6-f10d-4293-807d-94c97f970adb" />

4. Get the minimum salary in department 80.


   select min(salary) from employees where department_id=80;


   
<img width="1121" height="222" alt="image" src="https://github.com/user-attachments/assets/07b5c0d3-b7e1-4ade-ba52-321d628c5ed4" />





5. Get total salary paid by each departments.


    select department_id,sum(salary) as total_salary from employees
    group by department_id;

<img width="873" height="643" alt="image" src="https://github.com/user-attachments/assets/2ba72e1e-1fa0-46fa-9fa6-c95f14148916" />

6. Find number of employees per job title.



        select job_id,count(*) from employees group by job_id;

<img width="1000" height="678" alt="image" src="https://github.com/user-attachments/assets/6ef9cea5-fb7f-4846-ad0c-f8a091423a4a" />

7. Get average salary per department.
    


     select department_id,avg(salary) from employees group by department_id;


<img width="1296" height="677" alt="image" src="https://github.com/user-attachments/assets/aa366f7d-fb4f-4f6e-86bb-9f7cd45407c8" />

  8.Show departments with more than 5 employees.


   select department_id,count(*) from employees group by department_id having count(*)>5;

<img width="1222" height="283" alt="image" src="https://github.com/user-attachments/assets/8e9cdc8f-efdd-487f-b651-af39bcabeff8" />

9. Count how many managers exist.


       select count(*) manager_id from employees;

<img width="860" height="543" alt="image" src="https://github.com/user-attachments/assets/93698f2c-1657-405f-b653-e3da8686e7d7" />


10. Get average commission percentage (excluding NULLs).


    select avg(commission_pct) from employees where commission is not null;


<img width="1367" height="351" alt="image" src="https://github.com/user-attachments/assets/2f5fa3a1-5bee-4fd9-9206-e4f458ba81ff" />


11. Find job ID with highest average salary.



      select job_id,avg(salary) from employees group by job_id order by avg(salary) desc;



<img width="1467" height="827" alt="image" src="https://github.com/user-attachments/assets/f6d4aa9c-419f-4a2f-8ded-181b57ded128" />

12. Show job IDs with more than 3 employees.


  select job_id,count(*) from employees group by job_id having count(*) > 3;

<img width="1423" height="420" alt="image" src="https://github.com/user-attachments/assets/c2bdcbfb-7ffd-45cb-bf24-cd15b30ddbe2" />

13. Display department-wise minimum and maximum salaries.


  select department_id,max(salary),min(salary) group by department_id;

<img width="1731" height="597" alt="image" src="https://github.com/user-attachments/assets/1bf01fbe-d126-4f90-aa33-cfad0c8e961d" />

14. List the total number of departments.


  select count(*) department_id from employees;

<img width="910" height="287" alt="image" src="https://github.com/user-attachments/assets/0f0a8dfe-c9b4-4531-a45f-1294a9315911" />

15. Find department with highest total salary paid.

   

    select department_id,sum(salary) from employees group by department_id order by sum(salary) desc;


<img width="1381" height="676" alt="image" src="https://github.com/user-attachments/assets/78ba1e9b-6e0a-453a-bfa6-daeff885bc53" />
<img width="1432" height="628" alt="image" src="https://github.com/user-attachments/assets/51499ffc-7916-4dd7-a45c-c38a6c71fc2a" />

16. Get number of employees hired each year.



    select hire_date,extract( year from hire_date) from employees;

<img width="1197" height="608" alt="image" src="https://github.com/user-attachments/assets/94f522ef-4b82-488e-b83f-0a18032efed5" />

19. Find number of employees hired in each month.

    
   select _hire_date,extract(month from hire_date) from employees;

<img width="1187" height="612" alt="image" src="https://github.com/user-attachments/assets/6fff9032-622c-4cb1-87fc-80945c126a06" />

17. List departments where average salary > 5000.


   select department_id,avg(salary) from employees group by department_id having avg(salary)> 5000;

<img width="1356" height="687" alt="image" src="https://github.com/user-attachments/assets/a3d720de-a76c-47ab-9a08-4604634714e3" />

 20. Show employee count grouped by first letter of their last name.

     

      select last_name,substr(last_name,1,1) from employees;


<img width="1101" height="685" alt="image" src="https://github.com/user-attachments/assets/ab8fa752-269e-42ca-83fc-50e39c763a0f" />






   



  














 



    


