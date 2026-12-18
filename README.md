# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |
# Date : 
# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:#include <stdio.h>

// Function with parameter and no return value
void display(int n);

int main() {
    int input;

    printf("Enter an integer: ");
    scanf("%d", &input);

    for (int i = 0; i < 5; i++) {
        display(input);
    }
    printf("\n");

    return 0;
}

void display(int n) {
    static float base = 100.25;
    printf("%.2f   ", base + n);
    base += 100.25;
}
# Output:
<img width="887" height="117" alt="image" src="https://github.com/user-attachments/assets/452d2069-373e-41dc-90c1-496094dd5106" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:#include <stdio.h>

// Function declarations
int add(int a, int b);
int subtract(int a, int b);
int multiply(int a, int b);
int divide(int a, int b);

int main() {
    int num1, num2, choice, result;
    int (*operation)(int, int); // Function pointer declaration

    // Input two integers
    printf("Enter two integers: ");
    scanf("%d %d", &num1, &num2);

    // Display menu
    printf("Choose an operation:\n");
    printf("1. Add\n");
    printf("2. Subtract\n");
    printf("3. Multiply\n");
    printf("4. Divide\n");
    printf("Enter your choice (1-4): ");
    scanf("%d", &choice);

    // Assign function pointer based on user's choice
    switch (choice) {
        case 1:
            operation = add;
            break;
        case 2:
            operation = subtract;
            break;
        case 3:
            operation = multiply;
            break;
        case 4:
            if (num2 == 0) {
                printf("Error: Division by zero is not allowed.\n");
                return 1;
            }
            operation = divide;
            break;
        default:
            printf("Error: Invalid choice.\n");
            return 1;
    }

    // Call the function using the function pointer
    result = operation(num1, num2);

    // Display the result
    printf("Result = %d\n", result);

    return 0;
}

// Function definitions
int add(int a, int b) {
    return a + b;
}

int subtract(int a, int b) {
    return a - b;
}

int multiply(int a, int b) {
    return a * b;
}

int divide(int a, int b) {
    return a / b;
}
# Output:
<img width="593" height="256" alt="image" src="https://github.com/user-attachments/assets/66c770c9-ac1b-4d8d-a81e-6c36725d6b1b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:#include <stdio.h>

// Structure definition for employee details
struct employee {
    int eno;
    char ename[50];
    float salary;
};

int main() {
    int n, i;
    float high;

    printf("Enter the number of employees: ");
    scanf("%d", &n);

    if (n <= 0) {
        printf("Invalid number of employees.\n");
        return 1;
    }

    struct employee emp[n];

    // Input details for n employees
    for (i = 0; i < n; i++) {
        printf("\nEnter details for employee %d:\n", i + 1);
        printf("Employee Number: ");
        scanf("%d", &emp[i].eno);

        printf("Employee Name: ");
        scanf(" %[^\n]", emp[i].ename); // Reads name including spaces

        printf("Salary: ");
        scanf("%f", &emp[i].salary);
    }

    // Initialize high with the salary of the first employee
    high = emp[0].salary;

    // Find the highest salary
    for (i = 1; i < n; i++) {
        if (emp[i].salary > high) {
            high = emp[i].salary;
        }
    }

    // Display employee(s) with the highest salary
    printf("\nEmployee(s) with the highest salary (%.2f):\n", high);
    for (i = 0; i < n; i++) {
        if (emp[i].salary == high) {
            printf("Emp No: %d | Name: %s | Salary: %.2f\n",
                   emp[i].eno, emp[i].ename, emp[i].salary);
        }
    }

    return 0;
}
# Output:
<img width="508" height="280" alt="image" src="https://github.com/user-attachments/assets/904c89f3-62f4-493f-8548-79daa92180fd" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# Program:#include <stdio.h>

// Structure definition to store current date, birth date, and calculated age
struct date {
    int c_date, c_month, c_year;
    int b_date, b_month, b_year;
    int cal_date, cal_month, cal_year;
};

// Function declaration: passes structure by reference and returns pointer to it
struct date* findAge(struct date *d);

int main() {
    struct date d;

    // Initialize current date and birth date (you can also use scanf to read them)
    d.c_date = 18;
    d.c_month = 12;
    d.c_year = 2026;

    d.b_date = 2;
    d.b_month = 11;
    d.b_year = 2008;

    // Pass structure by reference
    struct date *res = findAge(&d);

    printf("Current Date: %02d/%02d/%04d\n", d.c_date, d.c_month, d.c_year);
    printf("Birth Date:   %02d/%02d/%04d\n", d.b_date, d.b_month, d.b_year);
    printf("Present Age:  %d years, %d months, %d days\n",
           res->cal_year, res->cal_month, res->cal_date);

    return 0;
}

struct date* findAge(struct date *d) {
    // Days in each month (index 0 unused; 1 = Jan .. 12 = Dec)
    int month[] = {0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};

    // Handle leap year for February if needed
    int year_for_feb = (d->c_month == 1) ? (d->c_year - 1) : d->c_year;
    if ((year_for_feb % 4 == 0 && year_for_feb % 100 != 0) || (year_for_feb % 400 == 0)) {
        month[2] = 29;
    }

    // Borrow days from previous month if birth day > current day
    if (d->b_date > d->c_date) {
        int prev_month = (d->c_month == 1) ? 12 : (d->c_month - 1);
        d->c_date += month[prev_month];
        d->c_month -= 1;
    }

    // Borrow months from previous year if birth month > current month
    if (d->b_month > d->c_month) {
        d->c_year -= 1;
        d->c_month += 12;
    }

    // Calculate age
    d->cal_date = d->c_date - d->b_date;
    d->cal_month = d->c_month - d->b_month;
    d->cal_year = d->c_year - d->b_year;

    return d;
}
# Output:
<img width="626" height="122" alt="image" src="https://github.com/user-attachments/assets/1ea7435a-6ee0-4549-83f3-716e9fcb270e" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:#include <stdio.h>

// Structure definition to store current date, birth date, and calculated age
struct date {
    int c_date, c_month, c_year;
    int b_date, b_month, b_year;
    int cal_date, cal_month, cal_year;
};

// Function declaration: passes structure by reference and returns pointer to it
struct date* findAge(struct date *d);

int main() {
    struct date d;

    // Initialize current date and birth date (you can also use scanf to read them)
    d.c_date = 18;
    d.c_month = 12;
    d.c_year = 2026;

    d.b_date = 2;
    d.b_month = 11;
    d.b_year = 2008;

    // Pass structure by reference
    struct date *res = findAge(&d);

    printf("Current Date: %02d/%02d/%04d\n", d.c_date, d.c_month, d.c_year);
    printf("Birth Date:   %02d/%02d/%04d\n", d.b_date, d.b_month, d.b_year);
    printf("Present Age:  %d years, %d months, %d days\n",
           res->cal_year, res->cal_month, res->cal_date);

    return 0;
}

struct date* findAge(struct date *d) {
    // Days in each month (index 0 unused; 1 = Jan .. 12 = Dec)
    int month[] = {0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};

    // Handle leap year for February if needed
    int year_for_feb = (d->c_month == 1) ? (d->c_year - 1) : d->c_year;
    if ((year_for_feb % 4 == 0 && year_for_feb % 100 != 0) || (year_for_feb % 400 == 0)) {
        month[2] = 29;
    }

    // Borrow days from previous month if birth day > current day
    if (d->b_date > d->c_date) {
        int prev_month = (d->c_month == 1) ? 12 : (d->c_month - 1);
        d->c_date += month[prev_month];
        d->c_month -= 1;
    }

    // Borrow months from previous year if birth month > current month
    if (d->b_month > d->c_month) {
        d->c_year -= 1;
        d->c_month += 12;
    }

    // Calculate age
    d->cal_date = d->c_date - d->b_date;
    d->cal_month = d->c_month - d->b_month;
    d->cal_year = d->c_year - d->b_year;

    return d;
}
# Output:
<img width="577" height="143" alt="image" src="https://github.com/user-attachments/assets/5a3fe32c-94f4-4328-a6f7-7984416b7769" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


