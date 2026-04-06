This project is a partial implentation of the Smart Library Management System.  The systems main functions focuses on book borrowing, returning, reserving and basic librarian book management. The purpose of this system is to help manage library books efficiently while showing key Object-Oriented Programming concepts. 

The system will include the following roles:
* User
* Librarian
* Administrator
* Book
* Library 

The system will allow:
* Book seraching
* Checking availability
* Borrowing books
* Returning books
* Reserving books
* Account management
* Report generation
* Book record management
* Report generation 
* Rule management
* Status tracking 
* Notifications


### FUNCTIONAL REQUIREMENTS 
## User Functions:

The system will allow users to:
* to log into an account.

* view borrowing inforamtion, including:
  -books currently borrowed 
  -due dates
  -reserved books
  -overdue books

* search for books by:
  -title
  -author

* check whether a book is:
  -available
  -borrowed
  -reserved

* borrow a book if:
  -the book is available 
  -the user has not reached the borrowing limit 

* prevent users from borrowing more than 5 books at a time.

* return a borrowed book.

* reserve a book if it's currently being borrowed.

* expire a reservation if it is not collected within 3 days.

* notify members about:
  -due dates
  -overdue books
  -available reversed books

## Librarian Functions:

The system will allow the librarian to:

* login into an account. 

* manage book records.

* add a new book to the system.

* update the details of an existing book.

* remove a book from the system.

* handle book borrowing requests.

* generate simple reports

* generate reports showing overdue books.


## Administor Functions:

The system will allow the administor to:
* login into an account.

* create, update, and manage member accounts.

* create, update, and manage librarian accounts.

* define library rules, such as maximum borrowing limits.

* create late return penalties

## System Functions:

The system will:
* automatically update the status of each book; whether it being:
  -available 
  -borrowed
  -reserved

* assign a due date when a book is borrowed

* update a book's status when it is returned.

* update a book's status when it is reserved

* provide different functions depending on whether the user is a member, librarian, or administrator.

* store basic information for each user, such as:
  -userID
  -name
  -role
  -borrowing information 

* store basic information for each book, including:
  -bookID
  -title
  -author
  -status
  -due date

### NON-FUNCTIONAL REQUIREMENTS 

The system should:
* provide a clear and easy to use interface.

* use simple menu-based navigation so that users can carry out tasks easily.

* the output shown to user should be clear and understandable.

* process borrowing and reserving actions quickly.

* return book search results quickly.

* operate without crashing during use.

* should update book statuses accurately and consistently.

* should keep borrowing, reservation, and returning information correct at all times.

* only allow authorized users to access their functions.

* should protect user information from unauthorized access.

* writtten in indivual parts so that it can be updated easily.

* the code should be easy to read and maintain.

* designed so that more features can be added in the future.

* check user input and prevent invalid actions.

* display helpful error messages when an invalid action is attempted.















 











