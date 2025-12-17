# Employee Management System 

This project is a Java-based Employee Management System that allows users to manage employee details through a menu-driven application. The system provides the following options:

1. Create Employee

When the user selects the Create option:

    * The user is prompted to enter the employee name.

    * The name is considered invalid if it contains more than two white spaces.

    * The user is prompted to enter the employee age.

    * Age must be between 20 and 60; otherwise, it is invalid.

    * The user is prompted to enter the employee designation.

    * After entering employee details, the user is asked whether they want to add another employee (Y/N).

    * If Yes, the system allows entry of another employee.

    * If No, the system returns to the main menu.

2. Display Employees

When the user selects the Display option:

    * The system displays the following details for all employees:

          Name, Age, Designation, Salary

    * Salary is automatically assigned based on the employee’s designation:

        Product Manager → 20,000

        Manager → 25,000

        Tester → 15,000

3. Raise Salary

When the user selects the Raise Salary option:

    * The user is prompted to enter the employee name.

    * The user is prompted to enter the percentage of salary increment.

    * The allowed percentage range is 1% to 10%.

    * The employee’s salary is updated based on the given percentage.

4. Exit

When the user selects the Exit option:

    *The application terminates and displays a “Thank You” message.
