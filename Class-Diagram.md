![Class Diagram](https://github.com/user-attachments/assets/17982d85-263b-4c45-b7f8-63ad238397a3)

# Class Diagram Summary 

## Class Roles

This class diagram shows the main parts of the partial Smart Library Management System and how they work together. To begin with, the library class is the primary key because it's the central hub of the whole library system. It manages the main system functions such as processing reservation and borrowing request, sending notification and updating book status. Next is the adiministrator class with which has the highest level of control in the system. This class is respnsible for managing user and librarian accounts and defining library rules and penalties. The librarian class is responsible for adding and removing books, handling borrowing and reservation request and generating reports. The User class allows users to search for books, borrow, return, reserve them and view borrowing information. The book class is responsible for storing the main the details of a book including the bookId, title, author, status, and due date.

## How They are Lnked 

* The Administor class is in charge of the whole Library System.
* The Library class employs the Librarian class. 
* Librarian is responsible for managing the Book class. 
* The Library system also has the User class which is responsible borrowing and reserving books.
* Both the Librarian class and User class interact with Books, just using them in different ways. 
