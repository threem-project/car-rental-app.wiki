## Contents

1. [Tools & Technologies](#1-tools--technologies)
2. [Software Architecture](#2-software-architecture)
3. [Branching strategy](#3-branching-strategy)
4. [Database Model](#4-database-model)
5. [Endpoints specifications] (#5-endpoints-specification)

## 1. Tools & Technologies

**Tools**  
IntelliJ IDEA, GitBash..

**Technologies**  
JAVA 8, Spring, Hibernate, MySQL, Tomcat, H2, Angular?..
Lombok, Sonarcube? testing -> JUNit..

## 2. Architecture  
  
### Objects and layers  

[[resources/images/objects_and_layers.png]]  
  
### Project structure  

[[resources/images/project_structure.png]]  
   
## 3. Branching strategy

**Production Branch** - _master_, protected, not possible to make direct push  
**Development Branch** - _develop_, protected, not possible to make direct push  
 
[[resources/images/gitflow.png]]

### Guidelines

1. Whenever you start working on a new piece of code (or refactoring), you must have a Trello task number first.
2. Create a new branch named like  
`feature/XX_functionality_description`  
`fix/XX_fix_description`  
where XX is the Trello task numer.
3. Commit/push/commit/push/commit/push till the break of dawn.
4. Do a pull request to _develop_ branch.
5. Another team member will review your code and accept/reject.
6. Never push code without unit tests!  
  
## 4. Database Model
Actual DB model version is 4
[[resources/images/database_model_v4.png]]

## 5. Endpoints specifications
https://app.swaggerhub.com/apis/threeM/car-rental-app-API/1.0.0#/