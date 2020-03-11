```diff
+ Section A: Description
```

```diff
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
Posting of JavaDoc code to your server account. Turn in URL to website. Every class, its variables and methods MUST be documented/described --not just listed.

```diff
+ Section C: UML/Design: 
```
```diff
+ C.1) UML Class Hierarchy Diagram: 
```
showing Hierarchy and Cardinality and Object Associations for this project.

```diff
+ Section D: Working Screenshots: 
```
screenshots showing your Java Application working (capture screen dumps into a word document) for the following cases:

```diff
+ D.1) Work Instance 1: 
```
Read in entries from database followed by listing. The database must contain a minimum of 5 addresses. Place screenshots of database table and output shown in GUI of program here.

```diff
+ D.2) Work Instance 2: 
```
immediately following D.1 do an addition of new AddressEntry object followed by a listing
Show result in ADRESSBOOKENTRY database table.
Place screenshots of UPDATED (has a new entry) database table AND output shown in GUI of program here.

```diff
+ D.3) Work Intsance 3: 
```
immediately folllowing D.2 do a removal of a entry followed by a listing
Place screenshots of UPDATED (has removed an entry) ADDRESSBOOKENTRY database table AND output shown in GUI of program here.

```diff
+ D.4) Work Instance 4: 
```
immediately followin D.3 do a find using input that should retrieve at least one entry. Now do a find using input that should retrieve no entries.
Place screenshots of each find here.


```diff
+ Section E: (Unfinished)
```
Commit History Screen shows showing the GitHub repository commits, Show Code tree

```diff
+ Section F: (Unfinished)
```
Demonstrate Project, Create YouTUBE video and give link in this section