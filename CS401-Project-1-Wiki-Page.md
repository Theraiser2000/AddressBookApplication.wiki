```diff
+ Section A: Description
+ A.1)State of System: 
```
All asked pieces of code are fully functional. Load from file is fully functional, adding to the AddressBook is fully functional, removing from AddressBook is fully functional, searching AddressBook is fully functional, Display in alphabetical order sorts the AddressBook and is fully functional, and the application will quit when the quit option is selected. The only lacking section would be the error handling, which is minimal.

```diff
+ A.2)List of Classes: 
```
For ease of reading, algorithm analysis of the choices (from Menu to whichever functions are called) will be analyzed at the end of this section.

The AddressBookApplication class contains the main function, and is simply used to run the Menu class.
The AddressBook class utilizes a list of AddressEntry objects, and has the functionality to add, remove, or sort within its list.
The AddressEntry class is the primary object dealt with in this application, representing an Address.

As for the Menu class, this class contains the given user functions. 

While most algorithms are O(n) (loading, adding, removing, and searching), the sort function is highly inefficient, taking O(n^2). This is because it uses Selection Sort, as opposed to a more efficient sorting method. 

```diff
+ Section B: JavaDoc URL: 
```
https://github.com/Theraiser2000/AddressBookApplication/tree/master/Project%201%20JavaDoc

```diff
+ Section C: UML/Design:
+ C.1) UML Class Hierarchy Diagram: 
```
https://github.com/Theraiser2000/AddressBookApplication/blob/master/company.uml

```diff
+ Section D: Working Screenshots: 
+ D.1) Work Instance 1: 
+ D.2) Work Instance 2: 
+ D.3) Work Intsance 3: 
+ D.4) Work Instance 4: 
```
https://github.com/Theraiser2000/AddressBookApplication/blob/master/Project%201%20Output.docx

```diff
+ Section E:
```
https://github.com/Theraiser2000/AddressBookApplication/blob/master/CommitHistory.PNG
I'm not sure if this is what is supposed to be shown in terms of screenshots, or where to find the "code tree". Will ask through Zoom about it later.

```diff
+ Section F:
```
https://www.youtube.com/watch?v=8TTqZOfssaM