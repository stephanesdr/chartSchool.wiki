``` go
Feature : Attendance creation
```
```go
   Scenario : Teacher invite a student who already have an account
     As an registered teacher
     I want to invite a student
     Because I want them to have access to my class
     Given I have created a class and I am in its page
     And I write the email of the student who already have an account in the invit field
     And I click on "Add"
     Then the attendance for this student is created
     And they get an email to warn them
```
```go
   Scenario : Teacher invite a student who doesn't have an account
     As an registered teacher
     I want to invite a student
     Because I want them to have access to my class
     Given I have created a class and I am in its page
     And I write the email of the student who doesnt have an account in the invit field
     And I click on "Add"
     Then the person get an email telling him to create an account
     And they create an account
     And they get attended to the class 
```
``` go
Feature : Attendance creation
```
```go
   Scenario : Teacher invite a group of students
     As an registered teacher
     I want to invite a group of students
     Because I want this group to have access to my class
     Given I have created a course and I am in its page
     And I click on "Add this group"
     Then the attendance for students of this group is created
     And they get an email to warn them
```
