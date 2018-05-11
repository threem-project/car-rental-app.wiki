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

### 2. Company Information  

Data like company name, owner, address, domain name & logo, initially provided during [installation](https://github.com/threem-project/car-rental-app/wiki/Installation).

* **Update** (_Owner_)  
Can update some of the information.

### 3. Branch Management
* **Create** (_Owner_)  
Can create a new company branch.  
  
* **Update** (_Owner, Administrator, Manager_)  
Can modify branch information.  

### 4. Employee Management  

* **Create** (_Owner, Administrator, Manager, HR_)  
  * role
  * status
  * default password (auto-generated)

* **Update**  (_Owner, Administrator, Manager, HR_)  
Can modify:  
  * all information on own account  
  * all information on other employee's account  

! Not good, needs re-thinking. We don't want _Manager_ to be able to change information of _Owner_.  

    
* **Update** (_Employee_)  
Can modify some information on own account.

### 5. Fleet Management  

* **Create** (_Owner, Administrator, Manager_)  
Can add a new car to the company fleet.  
  
* **Update** (_Owner, Administrator, Manager, Employee_)  
Can update car information in the system.
  

### 6. Customer Management  
  
* **Create** (_Owner, Administrator, Manager, Employee_)  
Can create a customer account.  

* **Update** (_Owner, Administrator, Manager, Employee_)  
Can update any customer account.  

* **Create** (_Customer_)  
Can create own account (on-line registration).  

* **Update** (_Customer_)  
Can update own account.

\* Automatic e-mail notification upon account creation.  

### 7. Car Bookings  

* **Create** (_Owner, Administrator, Manager, Employee, Customer, HR_)  
Can create a booking for himself - on own account.

* **Create** (_Owner, Administrator, Manager, Employee_)  
Can create a booking on behalf - on another person's account.

* **Update** (_Owner, Administrator, Manager, Employee_)  
Can update any booking, including own.

* **Update** (_Customer_, _HR_)  
Can update booking only on own account.  

### 8. Income
  
How income is influenced by actions.

  
### 9. Statistics  
  
* **Read** (_Owner, Administrator, Manager, Employee_)  
Can read information and generate reports on income and other data. 
  