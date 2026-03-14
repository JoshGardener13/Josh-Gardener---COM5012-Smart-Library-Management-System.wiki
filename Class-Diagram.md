<img width="1161" height="1217" alt="Class Diagram" src="https://github.com/user-attachments/assets/df51befe-1628-4ef7-84b6-756c21256909" />

# Class Diagram Summary 

## Class Roles

This class diagram shows the main parts of the partial Smart Library Management System and how they work together. To begin with, Library is the primary class because it controls the main functions which are finding, borrowing, returning and reserving books while also sending notifications and updating the status of them. The librarian class is responsible for updating book details, removing and adding books, processing borrowing request and generating reports. The User class allow members search for books, borrow, return, reserve and view borrowing information. The book class is responsible for storing the main the details of a book including the bookId, title, author, status, and due date. The administrator class handle task such as managing accounts, setting system rules and enforcing penalties. 

## How They are Lnked 

The classes are linked based on the roles each of them plays in the library. The library and user classes are linked because in manages user actions like borrowing, returning, reserving, and searching for books. The library class is also linked to the book class reason being the system tracks book details, due dates, availability, and status updates. The library and librarian classes are link because the librarian uses the the library to manage books and process request. The administratior and library classes are linked because that administrator controls rules, penalties, and account management for the whole system. The user and book classes are linked because users borrow, return, reserve, and search for books. The librarian and book classes are linked becasue librarians add, udate, and remove book records. The librarian and user classes are linked because the librarian is an special type of user just with more responsibilities. 

