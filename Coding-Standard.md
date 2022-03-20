**Coding Standard for (JAVA)**

# Naming Conventions:
## Variable Name:
Variable names should be in Camel Casing convention.

**Example:**   
listOfValues

For Boolean type variables start with “is”. (if it’s not necessary then you can use a general naming convention).

**Example:**   
isUser = True


## Constants Name:
Constants are usually defined on a module level and written in all capital letters with underscores separating words.

**Examples:**   
MAX_OVERFLOW


## Method Name:

Method name should be in camel casing.

**Example:**   
public void myMethod()    
{     
System.out.printf(“This blood group has been successfully saved”);     
}     

## Class Name:
Class names should normally use the Pascal Casing convention.

**Example:**    
class BloodDonor

## Exception Names:
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).

# Indentation:
Use 1 tab per indentation level.

1 tab = 4 spaces

**Example:**   
if (thisThing and anotherThing)      
{      
DoSomething();    
}

# Things to remember During coding      
    
* File-based resource names must only contain lowercase a-z, 0-9, or underscore characters. Otherwise it will show error in android studio.
* Try to comment out where appropriate while doing code (Android studio comment shortcut "CTRL + SHIFT + /"). This will be helpful while doing documentation.