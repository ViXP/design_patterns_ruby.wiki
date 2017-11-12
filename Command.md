### Problem
The client needs to operate the object (or family of objects) during runtime, as well as to cancel the operations one-by-one or all at once. 

### Pattern idea


### Generalization
+ *Command* - 
+ *Receiver* - 
+ *Invoker* -

### Concepts of Object Oriented Programming applied
`polymorphism` `delegation` `encapsulation` `abstraction` `inheritance`

### My example
[**The source code**](https://github.com/ViXP/design_patterns_ruby/tree/master/command)

Simple pseudographical editor which can execute commands specified by user input, undo them and redo them.

### Objects, classes, and interfaces
**Department** - the abstract singleton class which implements the methods of *Receiver*.
**SportsDepartment, NewsDepartment, CultureDepartment, InvestigationsDepartment, PrintDepartment** - the concrete singleton implementations of Department.
**EditorialOrder** - the object, which encapsulates the request data.

### The details of implementation
