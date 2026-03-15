![Class Diagram](https://github.com/user-attachments/assets/06976d90-7c2f-4a7a-866a-cbaa59cde3cb)

# Class Diagram Summary 

## Class Roles

This class diagram shows the main parts of the partial Smart Library Management System and how they work together. To begin with, the library class is the primary key because it's the central hub of the whole library system. It manages the main system functions such as processing reservation and borrowing request, sending notification and updating book status. Next is the adiministrator class with which has the highest level of control in the system. This class is respnsible for managing user and librarian accounts and defining library rules and penalties. The librarian class is responsible for adding and removing books, handling borrowing and reservation request and generating reports. The User class allows users to search for books, borrow, return, reserve them and view borrowing information. The book class is responsible for storing the main the details of a book including the bookId, title, author, status, and due date.

## How They are Lnked 

The classes are linked based on the roles each of them plays in the library system. The administrator is linked to library because it controls it and set the rules for it run, which the library to operate off of those rules. 
