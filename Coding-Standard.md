# Coding Standard (Python)

### Variable Name:

Variable name should Start in upper case. For multiple word variable it should be like “Lower_case_with_underscores”.

**Example:**

Speed_of_car

My_name

for Boolean type variable start with “is/has/have”. (if it’s not necessary then you can use general naming convention).

**Examples** 

is_student = True

### Constants Name:

Constants are usually defined on a module level and written in all capital letters with underscores separating words.

**Examples**

MAX_OVERFLOW

TOTAL

### Method Name:

Method name should in lower case. For multiple word variable the should in “lower_case_with_underscores”.

**Example:**

def function_one():

….print("Hello world")

### Package and Module Names:

Package or module name should in lower case and short. For multiple word variable the should in “lower_case_with_underscores”.

### Class Name:

Class names should normally use the Camel Casing convention.

**Example:**

class MyClass:

….x = 5

### Exception Names:

Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).

### Indentation:

Use 4 spaces per indentation level.

**Example:**

foo = long_function_name(var_one, var_two,

                         var_three, var_four)

Add 4 spaces (an extra level of indentation) to distinguish arguments from the rest.



def long_function_name(
        
                       var_one, var_two, var_three,
       
                       var_four):
   
                       print(var_one)