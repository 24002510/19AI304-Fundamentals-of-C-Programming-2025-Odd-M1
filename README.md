# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 14-10-2026
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:
#include <stdio.h>

int main()
{
    // Integer literal
    printf("Integer literal   : %d\t Size: %zu bytes\n", 10, sizeof(10));

    // Float literal (3.14 is a double by default in C; 3.14f would be a float)
    printf("Float literal     : %f\t Size: %zu bytes\n", 3.14, sizeof(3.14));

    // Character literal (in C, 'A' is of type int)
    printf("Character literal : %c\t Size: %zu bytes\n", 'A', sizeof('A'));

    // String literal (size includes the '\0' null terminator)
    printf("String literal    : %s\t Size: %zu bytes\n", "Hello C", sizeof("Hello C"));

    return 0;
}
# Output:
<img width="1546" height="626" alt="Screenshot 2026-12-13 123728" src="https://github.com/user-attachments/assets/eb9c9084-dacd-4aef-942f-be21446da571" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
