Naming convention will mostly follow the [oracle java SE convention](https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html)

# Precision made on the naming convention

## Acronyms in the name of: methods, variables/constants, classes/interfaces, packages

To keep the naming clear and coherent, **acronyms should be avoided** as much as possible (except for the obvious ones like: URL, XML, HTML, etc...)

In the case where you have to use an acronym, consider it as one word instead of a succession of uppercase letters. For example:

````java
class XMLLoader { // avoid that !!
...
}

class XmlLoader { // do that !!
...
}
````

## Naming constants

The constants section of the documents specifies: 

> ANSI constants should be avoided, for ease of debugging.

This refers to C macros definition where you declare constants like:
````C
#define MAX_LENGTH 10
````
Don't do that since it is only copying the value of the macro everywhere it is called in the code and not creating an instance.Instead, declare every constant like 
````java
final static int MAX_LENGTH = 10
````
