1. [User Roles](#1-user-roles)
2. [Company Information](#2-company-information)
3. [Branch Management](#3-branch-management)
4. [Employee Management](#4-employee-management)
5. [Fleet Management](#5-fleet-management)
6. [Customer Management](#6-customer-management)
7. [Car Bookings](#7-car-bookings)
8. [Income Reports](#8-income-reports)
9. [Statistics](#9-statistics)

### 1. User Roles

Access to particular functionalities of the application and what the user sees depends on the assigned _role(s)_.

[DESCRIPTION & TABLE HERE]

### 2. Company Information  


Data like company name, owner, address, domain name & logo, initially provided during [installation](https://github.com/threem-project/car-rental-app/wiki/Installation).

* **Modification** (_Owner_)  
Can edit some of the information.

### 3. Branch Management
* **Creation** (_Owner_)  
Can create a new company branch.  
  
* **Modification** (_Owner, Administrator, Manager_)  
Can modify branch information.  
  
\- Each branch has assigned employees (list)  
\- Each branch has a manager  
\- Each branch has a list of cars available on-site for any given date

### 4. Employee Management  
[DESCRIPTION & FEATURES HERE]

* **Creation** (_Owner, Administrator, Manager, HR_)  
  * role
  * status
  * default password (auto-generated)

* **Modification**  (_Owner, Administrator, Manager, HR_)  
Can modify:  
  * all information on own account  
  * all information on other employee's account  

! Not good, needs re-thinking. We don't want _Manager_ to be able to change information of _Owner_.  

    
* **Modification** (_Employee_)  
Can modify some information on own account.

### 5. Fleet Management  
[DESCRIPTION & FEATURES HERE]

* **Creation** (_Owner, Administrator, Manager_)  
Can add a new car to the company fleet.  
  
* **Modification** (_Owner, Administrator, Manager, Employee_)  
Can modify car information in the system, e.g.  
  * update mileage based on odometer reading
  * update status like: _in_use_, _available_, _in_repair_, _retired_, _other_..
  * leave a comment like _"Engine being repaired"_.  
  
\- Cars are not assigned to any specific branch.  
\- Customer can return a car to a different branch then the one he took it from (for an additional fee).

### 6. Customer Management  
[DESCRIPTION & FEATURES HERE]
  
* **Creation** (_Owner, Administrator, Manager, Employee_)  
Can create a customer account.  

* **Modification** (_Owner, Administrator, Manager, Employee_)  
Can modify any customer account.  

* **Creation** (_Customer_)  
Can create own account (on-line registration).  

* **Modification** (_Customer_)  
Can modify own account.

\* Automatic e-mail notification upon account creation.  

### 7. Car Bookings  
[DESCRIPTION & FEATURES HERE]

* **Creation** (_Owner, Administrator, Manager, Employee, Customer, HR_)  
Can create a booking for himself - on own account.

* **Creation** (_Owner, Administrator, Manager, Employee_)  
Can create a booking on behalf - on another person's account.

* **Modification** (_Owner, Administrator, Manager, Employee_)  
Can modify any booking, including own.

* **Modification** (_Customer_, _HR_)  
Can modify booking only on own account.  

### 8. Income Reports  
[DESCRIPTION & FEATURES HERE]
  
* **Access** (_Owner, Administrator, Manager_)  
Can access information on company income and generate reports.  
  
### 9. Statistics  
[DESCRIPTION & FEATURES HERE]
  
* **Access** (_Owner, Administrator, Manager, Employee_)  
Can access information on company income and generate reports like:  
  * ....