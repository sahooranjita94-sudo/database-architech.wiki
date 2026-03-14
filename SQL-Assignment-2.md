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


    


