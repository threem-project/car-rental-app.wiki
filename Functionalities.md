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

Access to particular functionalities of the application and what the user sees depends on the assigned _role_.

[DESCRIPTION & TABLE HERE]

### 2. Company Information  
[DESCRIPTION & FEATURES HERE]

* **Modification** (_Owner, Administrator_)  
Can edit some of the information, which was initially provided during the installation, like: company address, name, domain, name of owner etc. (DB: main_office table).

### 3. Branch Management  
[DESCRIPTION & FEATURES HERE]

* **Creation** (_Owner_)  
Can create a new company branch.  
  
* **Modification** (_Owner, Administrator, Manager_)  
Can modify branch information.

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