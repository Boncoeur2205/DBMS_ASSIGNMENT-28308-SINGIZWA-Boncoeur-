#             ***DBMS assignment queries***







CREATE DATABASE dbms\_assignment;



CREATE TABLE departments (department\_id INT PRIMARY KEY, department\_name VARCHAR(100));



CREATE TABLE employees (employee\_id INT PRIMARY KEY, first\_name VARCHAR(50), last\_name VARCHAR(50), email VARCHAR(100), hire\_date DATE, salary DECIMAL(10, 2), department\_id INT, FOREIGN KEY (department\_id) REFERENCES departments(department\_id));



CREATE TABLE projects (project\_id INT PRIMARY KEY, project\_name VARCHAR(100), start\_date DATE, end\_date DATE);



CREATE TABLE employee\_projects (employee\_id INT, project\_id INT, assigned\_date DATE, PRIMARY KEY (employee\_id, project\_id), FOREIGN KEY (employee\_id) REFERENCES employees(employee\_id), FOREIGN KEY (project\_id) REFERENCES projects(project\_id));



INSERT INTO departments (department\_id, department\_name) VALUES (1, 'Human Resources'), (2, 'Finance'), (3, 'Information Technology'), (4, 'Marketing'), (5, 'Legal'), (6, 'Operations'), (7, 'Customer Service'), (8, 'Sales'), (9, 'Research and Development'), (10, 'Procurement');



INSERT INTO employees (employee\_id, first\_name, last\_name, email, hire\_date, salary, department\_id) VALUES (101, 'Alice', 'Johnson', 'alice.johnson@company.com', '2015-03-15', 4500.00, 1), (102, 'Bob', 'Smith', 'bob.smith@company.com', '2018-06-23', 5200.00, 3), (103, 'Carol', 'Adams', 'carol.adams@company.com', '2012-09-10', 6700.00, 2), (104, 'David', 'Lee', 'david.lee@company.com', '2020-01-05', 3800.00, 4), (105, 'Eve', 'Martins', 'eve.martins@company.com', '2019-12-11', 4000.00, 3), (106, 'Frank', 'Green', 'frank.green@company.com', '2017-07-08', 6000.00, 8), (107, 'Grace', 'Brown', 'grace.brown@company.com', '2014-11-02', 4900.00, 5), (108, 'Hank', 'Wilson', 'hank.wilson@company.com', '2013-02-17', 3100.00, 6), (109, 'Ivy', 'Clark', 'ivy.clark@company.com', '2021-08-30', 2700.00, 9), (110, 'Jake', 'White', 'jake.white@company.com', '2022-05-19', 3600.00, 7);



INSERT INTO projects (project\_id, project\_name, start\_date, end\_date) VALUES (201, 'HR Revamp', '2023-01-01', '2023-12-31'), (202, 'Finance Automation', '2022-05-15', '2023-04-30'), (203, 'IT Infrastructure Upgrade', '2024-01-01', NULL), (204, 'Marketing Blitz 2025', '2025-02-01', '2025-06-30'), (205, 'Legal Compliance', '2023-07-10', '2024-01-10'), (206, 'Customer Portal', '2021-11-01', '2022-10-31'), (207, 'Sales Booster', '2022-04-01', '2023-03-31'), (208, 'R\&D Pilot', '2025-01-01', NULL), (209, 'Procurement Tracker', '2024-03-15', '2024-11-15'), (210, 'Operations Streamline', '2022-09-01', '2023-09-01');





INSERT INTO employee\_projects (employee\_id, project\_id, assigned\_date) VALUES (101, 201, '2023-01-10'), (102, 203, '2024-01-05'), (103, 202, '2022-05-20'), (104, 204, '2025-02-10'), (105, 203, '2024-01-07'), (106, 207, '2022-04-15'), (107, 205, '2023-07-15'), (108, 210, '2022-09-10'), (109, 208, '2025-01-10'), (110, 206, '2021-11-05');



## **Queries and their answers from Psql:**



1. dbms\_assignment=# SELECT first\_name || ' ' || last\_name AS full\_name FROM employees;

   full\_name

---

 Alice Johnson

 Bob Smith

 Carol Adams

 David Lee

 Eve Martins

 Frank Green

 Grace Brown

 Hank Wilson

 Ivy Clark

 Jake White

(10 rows)





2\. dbms\_assignment=# SELECT LOWER(first\_name) AS first\_lower, LOWER(last\_name) AS last\_lower FROM employees;

 first\_lower | last\_lower

-------------+------------

 alice       | johnson

 bob         | smith

 carol       | adams

 david       | lee

 eve         | martins

 frank       | green

 grace       | brown

 hank        | wilson

 ivy         | clark

 jake        | white

(10 rows)





3\. dbms\_assignment=# SELECT SUBSTRING(first\_name FROM 1 FOR 3) AS short\_name FROM employees;

 short\_name

---

 Ali

 Bob

 Car

 Dav

 Eve

 Fra

 Gra

 Han

 Ivy

 Jak

(10 rows)





4\. dbms\_assignment=# SELECT REPLACE(email, '@company.com', '@org.com') AS updated\_email FROM employees;

     updated\_email

---

 alice.johnson@org.com

 bob.smith@org.com

 carol.adams@org.com

 david.lee@org.com

 eve.martins@org.com

 frank.green@org.com

 grace.brown@org.com

 hank.wilson@org.com

 ivy.clark@org.com

 jake.white@org.com

(10 rows)





5\. dbms\_assignment=# SELECT TRIM(' ' FROM '   Alice   ') AS trimmed;

 trimmed

---

 Alice

(1 row)





6\. dbms\_assignment=# SELECT first\_name || ' ' || last\_name AS full\_name, LENGTH(first\_name || ' ' || last\_name) AS name\_length FROM employees;

   full\_name   | name\_length

---------------+-------------

 Alice Johnson |          13

 Bob Smith     |           9

 Carol Adams   |          11

 David Lee     |           9

 Eve Martins   |          11

 Frank Green   |          11

 Grace Brown   |          11

 Hank Wilson   |          11

 Ivy Clark     |           9

 Jake White    |          10

(10 rows)





7\. dbms\_assignment=# SELECT email, POSITION('@' IN email) AS at\_position FROM employees;

           email           | at\_position

---------------------------+-------------

 alice.johnson@company.com |          14

 bob.smith@company.com     |          10

 carol.adams@company.com   |          12

 david.lee@company.com     |          10

 eve.martins@company.com   |          12

 frank.green@company.com   |          12

 grace.brown@company.com   |          12

 hank.wilson@company.com   |          12

 ivy.clark@company.com     |          10

 jake.white@company.com    |          11

(10 rows)





8\. dbms\_assignment=# ALTER TABLE employees ADD COLUMN gender CHAR(1);

ALTER TABLE

dbms\_assignment=# UPDATE employees SET gender = 'F' WHERE employee\_id IN (101, 103, 105, 107, 109);

UPDATE 5

dbms\_assignment=# UPDATE employees SET gender = 'M' WHERE employee\_id IN (102, 104, 106, 108, 110);

UPDATE 5

dbms\_assignment=# SELECT CASE WHEN gender = 'M' THEN 'Mr. ' || first\_name || ' ' || last\_name WHEN gender = 'F' THEN 'Ms. ' || first\_name || ' ' || last\_name ELSE first\_name || ' ' || last\_name END AS titled\_name FROM employees;

    titled\_name

---

 Ms. Alice Johnson

 Ms. Carol Adams

 Ms. Eve Martins

 Ms. Grace Brown

 Ms. Ivy Clark

 Mr. Bob Smith

 Mr. David Lee

 Mr. Frank Green

 Mr. Hank Wilson

 Mr. Jake White

(10 rows)





9\. dbms\_assignment=# SELECT project\_name, UPPER(project\_name) AS upper\_project FROM projects;

       project\_name        |       upper\_project

---------------------------+---------------------------

 HR Revamp                 | HR REVAMP

 Finance Automation        | FINANCE AUTOMATION

 IT Infrastructure Upgrade | IT INFRASTRUCTURE UPGRADE

 Marketing Blitz 2025      | MARKETING BLITZ 2025

 Legal Compliance          | LEGAL COMPLIANCE

 Customer Portal           | CUSTOMER PORTAL

 Sales Booster             | SALES BOOSTER

 R\&D Pilot                 | R\&D PILOT

 Procurement Tracker       | PROCUREMENT TRACKER

 Operations Streamline     | OPERATIONS STREAMLINE

(10 rows)





10\. dbms\_assignment=# SELECT project\_name, REPLACE(project\_name, '-', '') AS no\_dash\_project FROM projects;

       project\_name        |      no\_dash\_project

---------------------------+---------------------------

 HR Revamp                 | HR Revamp

 Finance Automation        | Finance Automation

 IT Infrastructure Upgrade | IT Infrastructure Upgrade

 Marketing Blitz 2025      | Marketing Blitz 2025

 Legal Compliance          | Legal Compliance

 Customer Portal           | Customer Portal

 Sales Booster             | Sales Booster

 R\&D Pilot                 | R\&D Pilot

 Procurement Tracker       | Procurement Tracker

 Operations Streamline     | Operations Streamline

(10 rows)





11\. dbms\_assignment=# SELECT e.first\_name, e.last\_name, d.department\_name FROM employees e JOIN departments d ON e.department\_id = d.department\_id;

 first\_name | last\_name |     department\_name

------------+-----------+--------------------------

 Alice      | Johnson   | Human Resources

 Carol      | Adams     | Finance

 Bob        | Smith     | Information Technology

 Eve        | Martins   | Information Technology

 David      | Lee       | Marketing

 Grace      | Brown     | Legal

 Hank       | Wilson    | Operations

 Jake       | White     | Customer Service

 Frank      | Green     | Sales

 Ivy        | Clark     | Research and Development

(10 rows)



&nbsp;dbms\_assignment=# SELECT 'Emp: ' || e.first\_name || ' ' || e.last\_name || ' (' || d.department\_name || ')' AS emp\_label FROM employees e JOIN departments d ON e.department\_id = d.department\_id;

                 emp\_label

---

 Emp: Alice Johnson (Human Resources)

 Emp: Carol Adams (Finance)

 Emp: Bob Smith (Information Technology)

 Emp: Eve Martins (Information Technology)

 Emp: David Lee (Marketing)

 Emp: Grace Brown (Legal)

 Emp: Hank Wilson (Operations)

 Emp: Jake White (Customer Service)

 Emp: Frank Green (Sales)

 Emp: Ivy Clark (Research and Development)

(10 rows)





12\. dbms\_assignment=# SELECT email, LENGTH(email) AS email\_length FROM employees;

           email           | email\_length

---------------------------+--------------

 alice.johnson@company.com |           25

 carol.adams@company.com   |           23

 eve.martins@company.com   |           23

 grace.brown@company.com   |           23

 ivy.clark@company.com     |           21

 bob.smith@company.com     |           21

 david.lee@company.com     |           21

 frank.green@company.com   |           23

 hank.wilson@company.com   |           23

 jake.white@company.com    |           22

(10 rows)





13\. dbms\_assignment=# SELECT email, SPLIT\_PART(email, '@', 1) AS extracted\_part FROM employees;

           email           | extracted\_part

---------------------------+----------------

 alice.johnson@company.com | alice.johnson

 carol.adams@company.com   | carol.adams

 eve.martins@company.com   | eve.martins

 grace.brown@company.com   | grace.brown

 ivy.clark@company.com     | ivy.clark

 bob.smith@company.com     | bob.smith

 david.lee@company.com     | david.lee

 frank.green@company.com   | frank.green

 hank.wilson@company.com   | hank.wilson

 jake.white@company.com    | jake.white

(10 rows)





14\. dbms\_assignment=# SELECT UPPER(last\_name) || ', ' || INITCAP(first\_name) AS formatted\_name FROM employees;

 formatted\_name

---

 JOHNSON, Alice

 ADAMS, Carol

 MARTINS, Eve

 BROWN, Grace

 CLARK, Ivy

 SMITH, Bob

 LEE, David

 GREEN, Frank

 WILSON, Hank

 WHITE, Jake

(10 rows)





15\. dbms\_assignment=# SELECT e.first\_name || ' ' || e.last\_name || CASE WHEN p.end\_date IS NULL THEN ' (Active)' ELSE '' END AS name\_status FROM employees e LEFT JOIN employee\_projects ep ON e.employee\_id = ep.employee\_id LEFT JOIN projects p ON ep.project\_id = p.project\_id;

     name\_status

---

 Alice Johnson

 Bob Smith (Active)

 Carol Adams

 David Lee

 Eve Martins (Active)

 Frank Green

 Grace Brown

 Hank Wilson

 Ivy Clark (Active)

 Jake White

(10 rows)





16\. dbms\_assignment=# SELECT employee\_id, salary, ROUND(salary) AS rounded\_salary FROM employees;

 employee\_id | salary  | rounded\_salary

-------------+---------+----------------

         101 | 4500.00 |           4500

         103 | 6700.00 |           6700

         105 | 4000.00 |           4000

         107 | 4900.00 |           4900

         109 | 2700.00 |           2700

         102 | 5200.00 |           5200

         104 | 3800.00 |           3800

         106 | 6000.00 |           6000

         108 | 3100.00 |           3100

         110 | 3600.00 |           3600

(10 rows)





17\. dbms\_assignment=# SELECT salary FROM employees WHERE MOD(CAST(salary AS INTEGER), 2) = 0;

 salary

---

 4500.00

 6700.00

 4000.00

 4900.00

 2700.00

 5200.00

 3800.00

 6000.00

 3100.00

 3600.00

(10 rows)





18\. dbms\_assignment=# SELECT project\_id, (end\_date - start\_date) AS duration FROM projects WHERE end\_date IS NOT NULL;

 project\_id | duration

------------+----------

        201 |      364

        202 |      350

        204 |      149

        205 |      184

        206 |      364

        207 |      364

        209 |      245

        210 |      365

(8 rows)





19\. dbms\_assignment=# SELECT ABS(e1.salary - e2.salary) AS salary\_diff FROM employees e1, employees e2 WHERE e1.employee\_id = 101 AND e2.employee\_id = 102;

 salary\_diff

---

      700.00

(1 row)





20\. dbms\_assignment=# SELECT employee\_id, salary, ROUND(salary \* POWER(1.1, 1), 2) AS increased\_salary FROM employees;

 employee\_id | salary  | increased\_salary

-------------+---------+------------------

         101 | 4500.00 |          4950.00

         103 | 6700.00 |          7370.00

         105 | 4000.00 |          4400.00

         107 | 4900.00 |          5390.00

         109 | 2700.00 |          2970.00

         102 | 5200.00 |          5720.00

         104 | 3800.00 |          4180.00

         106 | 6000.00 |          6600.00

         108 | 3100.00 |          3410.00

         110 | 3600.00 |          3960.00

(10 rows)





21\. dbms\_assignment=# SELECT employee\_id, FLOOR(RANDOM() \* 10000) AS random\_test\_id FROM employees;

 employee\_id | random\_test\_id

-------------+----------------

         101 |           4317

         103 |           4777

         105 |           8838

         107 |           5993

         109 |           2657

         102 |           3761

         104 |           3808

         106 |           4626

         108 |           2138

         110 |           1644

(10 rows)





22\. dbms\_assignment=# SELECT employee\_id, salary, FLOOR(salary) AS salary\_floor, CEIL(salary) AS salary\_ceil FROM employees;

 employee\_id | salary  | salary\_floor | salary\_ceil

-------------+---------+--------------+-------------

         101 | 4500.00 |         4500 |        4500

         103 | 6700.00 |         6700 |        6700

         105 | 4000.00 |         4000 |        4000

         107 | 4900.00 |         4900 |        4900

         109 | 2700.00 |         2700 |        2700

         102 | 5200.00 |         5200 |        5200

         104 | 3800.00 |         3800 |        3800

         106 | 6000.00 |         6000 |        6000

         108 | 3100.00 |         3100 |        3100

         110 | 3600.00 |         3600 |        3600

(10 rows)





23\. dbms\_assignment=# SELECT employee\_id, phone\_number, LENGTH(phone\_number) AS phone\_length FROM employees;

ERROR:  column "phone\_number" does not exist

LINE 1: SELECT employee\_id, phone\_number, LENGTH(phone\_number) AS ph...

                            ^

dbms\_assignment=# ALTER TABLE employees ADD COLUMN phone\_number VARCHAR(20);

ALTER TABLE

dbms\_assignment=# SELECT employee\_id, phone\_number, LENGTH(phone\_number) AS phone\_length FROM employees;

 employee\_id | phone\_number | phone\_length

-------------+--------------+--------------

         101 |              |

         103 |              |

         105 |              |

         107 |              |

         109 |              |

         102 |              |

         104 |              |

         106 |              |

         108 |              |

         110 |              |

(10 rows)





24\. dbms\_assignment=# SELECT employee\_id, salary, CASE WHEN salary >= 6000 THEN 'High' WHEN salary BETWEEN 4000 AND 5999.99 THEN 'Medium' ELSE 'Low' END AS salary\_category FROM employees;

 employee\_id | salary  | salary\_category

-------------+---------+-----------------

         101 | 4500.00 | Medium

         103 | 6700.00 | High

         105 | 4000.00 | Medium

         107 | 4900.00 | Medium

         109 | 2700.00 | Low

         102 | 5200.00 | Medium

         104 | 3800.00 | Low

         106 | 6000.00 | High

         108 | 3100.00 | Low

         110 | 3600.00 | Low

(10 rows)





25\. dbms\_assignment=# SELECT employee\_id, salary, LENGTH(CAST(FLOOR(salary) AS TEXT)) AS salary\_digits FROM employees;

 employee\_id | salary  | salary\_digits

-------------+---------+---------------

         101 | 4500.00 |             4

         103 | 6700.00 |             4

         105 | 4000.00 |             4

         107 | 4900.00 |             4

         109 | 2700.00 |             4

         102 | 5200.00 |             4

         104 | 3800.00 |             4

         106 | 6000.00 |             4

         108 | 3100.00 |             4

         110 | 3600.00 |             4

(10 rows)





26\. dbms\_assignment=# SELECT CURRENT\_DATE AS today\_date;

 today\_date

---

 2025-07-31

(1 row)





27\. dbms\_assignment=# SELECT employee\_id, first\_name, hire\_date, CURRENT\_DATE - hire\_date AS days\_worked FROM employees;

 employee\_id | first\_name | hire\_date  | days\_worked

-------------+------------+------------+-------------

         101 | Alice      | 2015-03-15 |        3791

         103 | Carol      | 2012-09-10 |        4707

         105 | Eve        | 2019-12-11 |        2059

         107 | Grace      | 2014-11-02 |        3924

         109 | Ivy        | 2021-08-30 |        1431

         102 | Bob        | 2018-06-23 |        2595

         104 | David      | 2020-01-05 |        2034

         106 | Frank      | 2017-07-08 |        2945

         108 | Hank       | 2013-02-17 |        4547

         110 | Jake       | 2022-05-19 |        1169

(10 rows)





28\. dbms\_assignment=# SELECT employee\_id, first\_name, hire\_date FROM employees WHERE EXTRACT(YEAR FROM hire\_date) = EXTRACT(YEAR FROM CURRENT\_DATE);

 employee\_id | first\_name | hire\_date

-------------+------------+-----------

(0 rows)





29\. dbms\_assignment=# SELECT NOW() AS current\_datetime;

       current\_datetime

---

 2025-07-31 16:13:15.512656+01

(1 row)





30\. dbms\_assignment=# SELECT employee\_id, hire\_date, EXTRACT(YEAR FROM hire\_date) AS year, EXTRACT(MONTH FROM hire\_date) AS month, EXTRACT(DAY FROM hire\_date) AS day FROM employees;

 employee\_id | hire\_date  | year | month | day

-------------+------------+------+-------+-----

         101 | 2015-03-15 | 2015 |     3 |  15

         103 | 2012-09-10 | 2012 |     9 |  10

         105 | 2019-12-11 | 2019 |    12 |  11

         107 | 2014-11-02 | 2014 |    11 |   2

         109 | 2021-08-30 | 2021 |     8 |  30

         102 | 2018-06-23 | 2018 |     6 |  23

         104 | 2020-01-05 | 2020 |     1 |   5

         106 | 2017-07-08 | 2017 |     7 |   8

         108 | 2013-02-17 | 2013 |     2 |  17

         110 | 2022-05-19 | 2022 |     5 |  19

(10 rows)





31\. dbms\_assignment=# SELECT employee\_id, first\_name, hire\_date FROM employees WHERE hire\_date < DATE '2020-01-01';

 employee\_id | first\_name | hire\_date

-------------+------------+------------

         101 | Alice      | 2015-03-15

         103 | Carol      | 2012-09-10

         105 | Eve        | 2019-12-11

         107 | Grace      | 2014-11-02

         102 | Bob        | 2018-06-23

         106 | Frank      | 2017-07-08

         108 | Hank       | 2013-02-17

(7 rows)





32\. dbms\_assignment=# SELECT project\_id, project\_name, end\_date FROM projects WHERE end\_date >= CURRENT\_DATE - INTERVAL '30 days';

 project\_id | project\_name | end\_date

------------+--------------+----------

(0 rows)





33\. dbms\_assignment=# SELECT project\_id, project\_name, start\_date, end\_date, end\_date - start\_date AS total\_days FROM projects WHERE end\_date IS NOT NULL;

 project\_id |     project\_name      | start\_date |  end\_date  | total\_days

------------+-----------------------+------------+------------+------------

        201 | HR Revamp             | 2023-01-01 | 2023-12-31 |        364

        202 | Finance Automation    | 2022-05-15 | 2023-04-30 |        350

        204 | Marketing Blitz 2025  | 2025-02-01 | 2025-06-30 |        149

        205 | Legal Compliance      | 2023-07-10 | 2024-01-10 |        184

        206 | Customer Portal       | 2021-11-01 | 2022-10-31 |        364

        207 | Sales Booster         | 2022-04-01 | 2023-03-31 |        364

        209 | Procurement Tracker   | 2024-03-15 | 2024-11-15 |        245

        210 | Operations Streamline | 2022-09-01 | 2023-09-01 |        365

(8 rows)





34\. dbms\_assignment=# SELECT CONCAT(TO\_CHAR(DATE '2025-07-23', 'Month'), TO\_CHAR(DATE '2025-07-23', 'DD, YYYY')) AS formatted\_date;

  formatted\_date

---

 July     23, 2025

(1 row)





35\. dbms\_assignment=# SELECT project\_id, project\_name, end\_date, CASE WHEN end\_date IS NULL THEN 'Ongoing' ELSE 'Completed' END AS project\_status FROM projects;

 project\_id |       project\_name        |  end\_date  | project\_status

------------+---------------------------+------------+----------------

        201 | HR Revamp                 | 2023-12-31 | Completed

        202 | Finance Automation        | 2023-04-30 | Completed

        203 | IT Infrastructure Upgrade |            | Ongoing

        204 | Marketing Blitz 2025      | 2025-06-30 | Completed

        205 | Legal Compliance          | 2024-01-10 | Completed

        206 | Customer Portal           | 2022-10-31 | Completed

        207 | Sales Booster             | 2023-03-31 | Completed

        208 | R\&D Pilot                 |            | Ongoing

        209 | Procurement Tracker       | 2024-11-15 | Completed

        210 | Operations Streamline     | 2023-09-01 | Completed

(10 rows)





36\. dbms\_assignment=# SELECT employee\_id, salary, CASE WHEN salary >= 6000 THEN 'High' WHEN salary >= 4000 THEN 'Medium' ELSE 'Low' END AS salary\_label FROM employees;

 employee\_id | salary  | salary\_label

-------------+---------+--------------

         101 | 4500.00 | Medium

         103 | 6700.00 | High

         105 | 4000.00 | Medium

         107 | 4900.00 | Medium

         109 | 2700.00 | Low

         102 | 5200.00 | Medium

         104 | 3800.00 | Low

         106 | 6000.00 | High

         108 | 3100.00 | Low

         110 | 3600.00 | Low

(10 rows)





37\. dbms\_assignment=# SELECT employee\_id, COALESCE(email, 'No Email') AS email\_status FROM employees;

 employee\_id |       email\_status

-------------+---------------------------

         101 | alice.johnson@company.com

         103 | carol.adams@company.com

         105 | eve.martins@company.com

         107 | grace.brown@company.com

         109 | ivy.clark@company.com

         102 | bob.smith@company.com

         104 | david.lee@company.com

         106 | frank.green@company.com

         108 | hank.wilson@company.com

         110 | jake.white@company.com

(10 rows)





38\. dbms\_assignment=# SELECT employee\_id, hire\_date, CASE WHEN hire\_date < DATE '2015-01-01' THEN 'Veteran' ELSE 'Newcomer' END AS experience\_status FROM employees;

 employee\_id | hire\_date  | experience\_status

-------------+------------+-------------------

         101 | 2015-03-15 | Newcomer

         103 | 2012-09-10 | Veteran

         105 | 2019-12-11 | Newcomer

         107 | 2014-11-02 | Veteran

         109 | 2021-08-30 | Newcomer

         102 | 2018-06-23 | Newcomer

         104 | 2020-01-05 | Newcomer

         106 | 2017-07-08 | Newcomer

         108 | 2013-02-17 | Veteran

         110 | 2022-05-19 | Newcomer

(10 rows)





39\. dbms\_assignment=# SELECT employee\_id, COALESCE(salary, 3000) AS salary\_with\_default FROM employees;

 employee\_id | salary\_with\_default

-------------+---------------------

         101 |             4500.00

         103 |             6700.00

         105 |             4000.00

         107 |             4900.00

         109 |             2700.00

         102 |             5200.00

         104 |             3800.00

         106 |             6000.00

         108 |             3100.00

         110 |             3600.00

(10 rows)





40\. dbms\_assignment=# SELECT department\_id, department\_name, CASE WHEN department\_name ILIKE 'IT' THEN 'Technology' WHEN department\_name ILIKE 'HR' THEN 'Human Resources' ELSE 'Other' END AS department\_category FROM departments;

 department\_id |     department\_name      | department\_category

---------------+--------------------------+---------------------

             1 | Human Resources          | Other

             2 | Finance                  | Other

             3 | Information Technology   | Other

             4 | Marketing                | Other

             5 | Legal                    | Other

             6 | Operations               | Other

             7 | Customer Service         | Other

             8 | Sales                    | Other

             9 | Research and Development | Other

            10 | Procurement              | Other

(10 rows)





41\. dbms\_assignment=# SELECT e.employee\_id, e.first\_name, ep.project\_id, CASE WHEN ep.project\_id IS NULL THEN 'Unassigned' ELSE 'Assigned' END AS project\_status FROM employees e LEFT JOIN employee\_projects ep ON e.employee\_id = ep.employee\_id;

 employee\_id | first\_name | project\_id | project\_status

-------------+------------+------------+----------------

         101 | Alice      |        201 | Assigned

         102 | Bob        |        203 | Assigned

         103 | Carol      |        202 | Assigned

         104 | David      |        204 | Assigned

         105 | Eve        |        203 | Assigned

         106 | Frank      |        207 | Assigned

         107 | Grace      |        205 | Assigned

         108 | Hank       |        210 | Assigned

         109 | Ivy        |        208 | Assigned

         110 | Jake       |        206 | Assigned

(10 rows)





42\. dbms\_assignment=# SELECT employee\_id, salary, CASE WHEN salary >= 7000 THEN 'High Tax Band' WHEN salary >= 4000 THEN 'Mid Tax Band' ELSE 'Low Tax Band' END AS tax\_band FROM employees;

 employee\_id | salary  |   tax\_band

-------------+---------+--------------

         101 | 4500.00 | Mid Tax Band

         103 | 6700.00 | Mid Tax Band

         105 | 4000.00 | Mid Tax Band

         107 | 4900.00 | Mid Tax Band

         109 | 2700.00 | Low Tax Band

         102 | 5200.00 | Mid Tax Band

         104 | 3800.00 | Low Tax Band

         106 | 6000.00 | Mid Tax Band

         108 | 3100.00 | Low Tax Band

         110 | 3600.00 | Low Tax Band

(10 rows)





43\. dbms\_assignment=# SELECT project\_id, start\_date, end\_date, end\_date - start\_date AS duration\_days, CASE WHEN end\_date IS NULL THEN 'Ongoing' WHEN end\_date - start\_date > 180 THEN 'Long-term' ELSE 'Short-term' END AS duration\_label FROM projects;

 project\_id | start\_date |  end\_date  | duration\_days | duration\_label

------------+------------+------------+---------------+----------------

        201 | 2023-01-01 | 2023-12-31 |           364 | Long-term

        202 | 2022-05-15 | 2023-04-30 |           350 | Long-term

        203 | 2024-01-01 |            |               | Ongoing

        204 | 2025-02-01 | 2025-06-30 |           149 | Short-term

        205 | 2023-07-10 | 2024-01-10 |           184 | Long-term

        206 | 2021-11-01 | 2022-10-31 |           364 | Long-term

        207 | 2022-04-01 | 2023-03-31 |           364 | Long-term

        208 | 2025-01-01 |            |               | Ongoing

        209 | 2024-03-15 | 2024-11-15 |           245 | Long-term

        210 | 2022-09-01 | 2023-09-01 |           365 | Long-term

(10 rows)





44\. dbms\_assignment=# SELECT employee\_id, salary, CASE WHEN MOD(CAST(salary AS INTEGER), 2) = 0 THEN 'Even Salary' ELSE 'Odd Salary' END AS salary\_type FROM employees;

 employee\_id | salary  | salary\_type

-------------+---------+-------------

         101 | 4500.00 | Even Salary

         103 | 6700.00 | Even Salary

         105 | 4000.00 | Even Salary

         107 | 4900.00 | Even Salary

         109 | 2700.00 | Even Salary

         102 | 5200.00 | Even Salary

         104 | 3800.00 | Even Salary

         106 | 6000.00 | Even Salary

         108 | 3100.00 | Even Salary

         110 | 3600.00 | Even Salary

(10 rows)





45\. dbms\_assignment=# SELECT employee\_id, COALESCE(CONCAT(first\_name, ' ', last\_name), 'No Name') AS full\_name FROM employees;

 employee\_id |   full\_name

-------------+---------------

         101 | Alice Johnson

         103 | Carol Adams

         105 | Eve Martins

         107 | Grace Brown

         109 | Ivy Clark

         102 | Bob Smith

         104 | David Lee

         106 | Frank Green

         108 | Hank Wilson

         110 | Jake White

(10 rows)





46\. dbms\_assignment=# SELECT employee\_id, first\_name, LENGTH(first\_name) AS name\_length, CASE WHEN LENGTH(first\_name) > 10 THEN 'Long Name' ELSE 'Normal Name' END AS name\_category FROM employees;

 employee\_id | first\_name | name\_length | name\_category

-------------+------------+-------------+---------------

         101 | Alice      |           5 | Normal Name

         103 | Carol      |           5 | Normal Name

         105 | Eve        |           3 | Normal Name

         107 | Grace      |           5 | Normal Name

         109 | Ivy        |           3 | Normal Name

         102 | Bob        |           3 | Normal Name

         104 | David      |           5 | Normal Name

         106 | Frank      |           5 | Normal Name

         108 | Hank       |           4 | Normal Name

         110 | Jake       |           4 | Normal Name

(10 rows)





47\. dbms\_assignment=# SELECT employee\_id, email, CASE WHEN UPPER(email) LIKE '%TEST%' THEN 'Dummy Account' ELSE 'Active Account' END AS account\_type FROM employees;

 employee\_id |           email           |  account\_type

-------------+---------------------------+----------------

         101 | alice.johnson@company.com | Active Account

         103 | carol.adams@company.com   | Active Account

         105 | eve.martins@company.com   | Active Account

         107 | grace.brown@company.com   | Active Account

         109 | ivy.clark@company.com     | Active Account

         102 | bob.smith@company.com     | Active Account

         104 | david.lee@company.com     | Active Account

         106 | frank.green@company.com   | Active Account

         108 | hank.wilson@company.com   | Active Account

         110 | jake.white@company.com    | Active Account

(10 rows)





48\. dbms\_assignment=# SELECT employee\_id, hire\_date, EXTRACT(YEAR FROM hire\_date) AS hire\_year, CASE WHEN EXTRACT(YEAR FROM hire\_date) <= 2015 THEN 'Senior' ELSE 'Junior' END AS seniority FROM employees;

 employee\_id | hire\_date  | hire\_year | seniority

-------------+------------+-----------+-----------

         101 | 2015-03-15 |      2015 | Senior

         103 | 2012-09-10 |      2012 | Senior

         105 | 2019-12-11 |      2019 | Junior

         107 | 2014-11-02 |      2014 | Senior

         109 | 2021-08-30 |      2021 | Junior

         102 | 2018-06-23 |      2018 | Junior

         104 | 2020-01-05 |      2020 | Junior

         106 | 2017-07-08 |      2017 | Junior

         108 | 2013-02-17 |      2013 | Senior

         110 | 2022-05-19 |      2022 | Junior

(10 rows)





49\. dbms\_assignment=# SELECT employee\_id, salary, CASE WHEN salary < 3000 THEN 'Increase by 20%' WHEN salary < 5000 THEN 'Increase by 10%' ELSE 'Increase by 5%' END AS increment\_plan FROM employees;

 employee\_id | salary  | increment\_plan

-------------+---------+-----------------

         101 | 4500.00 | Increase by 10%

         103 | 6700.00 | Increase by 5%

         105 | 4000.00 | Increase by 10%

         107 | 4900.00 | Increase by 10%

         109 | 2700.00 | Increase by 20%

         102 | 5200.00 | Increase by 5%

         104 | 3800.00 | Increase by 10%

         106 | 6000.00 | Increase by 5%

         108 | 3100.00 | Increase by 10%

         110 | 3600.00 | Increase by 10%

(10 rows)





50\. dbms\_assignment=# SELECT employee\_id, hire\_date, TO\_CHAR(hire\_date, 'Month') AS hire\_month, TO\_CHAR(CURRENT\_DATE, 'Month') AS current\_month, CASE WHEN TO\_CHAR(hire\_date, 'MM') = TO\_CHAR(CURRENT\_DATE, 'MM') THEN 'Anniversary Month' ELSE 'Not Anniversary Month' END AS anniversary\_status FROM employees;

 employee\_id | hire\_date  | hire\_month | current\_month |  anniversary\_status

-------------+------------+------------+---------------+-----------------------

         101 | 2015-03-15 | March      | July          | Not Anniversary Month

         103 | 2012-09-10 | September  | July          | Not Anniversary Month

         105 | 2019-12-11 | December   | July          | Not Anniversary Month

         107 | 2014-11-02 | November   | July          | Not Anniversary Month

         109 | 2021-08-30 | August     | July          | Not Anniversary Month

         102 | 2018-06-23 | June       | July          | Not Anniversary Month

         104 | 2020-01-05 | January    | July          | Not Anniversary Month

         106 | 2017-07-08 | July       | July          | Anniversary Month

         108 | 2013-02-17 | February   | July          | Not Anniversary Month

         110 | 2022-05-19 | May        | July          | Not Anniversary Month

(10 rows)

