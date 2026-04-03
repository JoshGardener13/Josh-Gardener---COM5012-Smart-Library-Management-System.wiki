# Pseudocode – Smart Library Management System CW1

## Book Pseudocode

    ENUM BookStatus
        Available
        Borrowed
        Reserved

    CLASS Book
      PRIVATE:
        bookID
        title
        author
        status
        dueDate
        reservationDate
        borrowedByUserID
        reservedByUserID

    CONSTRUCTOR Book(id, title, author)
        SET bookID = id
        SET title = title
        SET author = author
        SET status = Available
        SET dueDate = null
        SET reservationDate = null
        SET borrowedByUserID = ""
        SET reservedByUserID = ""

     METHOD getBookID()
         RETURN bookID

     METHOD getTitle()
         RETURN title

     METHOD getAuthor()
         RETURN author

     METHOD getStatus()
         RETURN status

     METHOD getDueDate()
         RETURN dueDate

     METHOD getBorrowedByUserID()
         RETURN borrowedByUserID

     METHOD getReservedByUserID()
         RETURN reservedByUserID

     METHOD setTitle(newTitle)
         SET title = newTitle

     METHOD setAuthor(newAuthor)
         SET author = newAuthor

     METHOD isBorrowed()
         RETURN borrowedByUserID is not empty

     METHOD hasReservation()
         RETURN reservedByUserID is not empty

     METHOD isReservedFor(userID)
         RETURN reservedByUserID = userID

     METHOD markBorrowed(userID, due)
         SET borrowedByUserID = userID
         SET dueDate = due
         CLEAR reservedByUserID
         CLEAR reservationDate
         CALL refreshStatus()

     METHOD markReserved(userID, reservedOn)
         SET reservedByUserID = userID
         SET reservationDate = reservedOn
         CALL refreshStatus()

     METHOD setReservationReadyDate(dateReady)
         SET reservationDate = dateReady
         CALL refreshStatus()

     METHOD clearBorrow()
         CLEAR borrowedByUserID
         CLEAR dueDate
         CALL refreshStatus()

     METHOD clearReservation()
         CLEAR reservedByUserID
         CLEAR reservationDate
         CALL refreshStatus()

     METHOD refreshStatus()
         IF borrowedByUserID is not empty
             SET status = Borrowed
         ELSE IF reservedByUserID is not empty
             SET status = Reserved
         ELSE
             SET status = Available







## Account and User Pseudocode

    ABSTRACT CLASS Account
    PROTECTED:
        id
        name
        password

    CONSTRUCTOR Account(id, name, password)
        SET id = id
        SET name = name
        SET password = password

    METHOD getID()
        RETURN id

    METHOD getName()
        RETURN name

    METHOD getPassword()
        RETURN password

    METHOD setName(newName)
        SET name = newName

    METHOD setPassword(newPassword)
        SET password = newPassword

    METHOD login(enteredID, enteredPassword)
        RETURN id = enteredID AND password = enteredPassword

    ABSTRACT METHOD roleName()
    ABSTRACT METHOD showCapabilities()


    CLASS User EXTENDS Account
        PRIVATE:
         borrowedBooks
         reservedBooks
         outstandingPenalty

    CONSTRUCTOR User(id, name, password)
        CALL Account constructor

    METHOD roleName()
        RETURN "Member"

    METHOD addBorrowedBook(bookID)
        ADD bookID if not already in borrowedBooks

    METHOD removeBorrowedBook(bookID)
        REMOVE bookID from borrowedBooks

    METHOD addReservedBook(bookID)
        ADD bookID if not already in reservedBooks

    METHOD removeReservedBook(bookID)
        REMOVE bookID from reservedBooks

    METHOD borrowedCount()
        RETURN number of borrowedBooks

    METHOD hasBorrowedBook(bookID)
        RETURN true if bookID is in borrowedBooks

    METHOD hasReservedBook(bookID)
        RETURN true if bookID is in reservedBooks

    METHOD addPenalty(amount)
        outstandingPenalty = outstandingPenalty + amount

    METHOD getOutstandingPenalty()
        RETURN outstandingPenalty

    METHOD getBorrowedBooks()
        RETURN borrowedBooks

    METHOD getReservedBooks()
        RETURN reservedBooks










## Librarian and Administrator Pseudocode

     CLASS Librarian EXTENDS Account
       METHOD roleName()
         RETURN "Librarian"

     METHOD showCapabilities()
         DISPLAY add, update, remove books
         DISPLAY handle borrowing requests
         DISPLAY generate reports


    CLASS Administrator EXTENDS Account
     METHOD roleName()
         RETURN "Administrator"

     METHOD showCapabilities()
         DISPLAY manage member accounts
         DISPLAY manage librarian accounts
         DISPLAY set borrowing rules
         DISPLAY set late penalties
         DISPLAY review reportsCLASS Librarian EXTENDS Account
     METHOD roleName()
         RETURN "Librarian"

     METHOD showCapabilities()
         DISPLAY add, update, remove books
         DISPLAY handle borrowing requests
         DISPLAY generate reports


    CLASS Administrator EXTENDS Account
     METHOD roleName()
         RETURN "Administrator"

     METHOD showCapabilities()
         DISPLAY manage member accounts
         DISPLAY manage librarian accounts
         DISPLAY set borrowing rules
         DISPLAY set late penalties
         DISPLAY review reports








## Library Pseudocode

    CLASS Library
      PRIVATE:
        borrowingLimit = 5
        reservationExpiryDays = 3
        borrowingDays = 14
        latePenaltyPerDay = 1.00

        books
        users
        librarians
        administrators
        notifications

    METHOD loadSampleData()
        ADD administrator A001
        ADD librarian L001
        ADD members U001 and U002
        ADD sample books

    METHOD findBookByID(bookID)
        SEARCH books
        RETURN matching book or null

    METHOD findUserByID(userID)
        SEARCH users
        RETURN matching user or null

    METHOD findLibrarianByID(librarianID)
        SEARCH librarians
        RETURN matching librarian or null

    METHOD findAdministratorByID(adminID)
        SEARCH administrators
        RETURN matching administrator or null

    METHOD addNotification(message, recipientID)
        STORE notification in log

    METHOD accountIDExists(accountID)
        RETURN true if found in users, librarians, or administrators

    METHOD expireReservations()
        FOR each book
            IF book has reservation AND book is not borrowed
                CALCULATE how many days since reservation became available
                IF days >= 3
                    REMOVE reserved book from user
                    CLEAR reservation from book
                    ADD expiry notifications

    METHOD getOverdueDays(book)
        IF book has no due date
            RETURN 0
        IF today <= due date
            RETURN 0
        RETURN number of overdue days

    METHOD statusLabel(book)
        IF borrowed and reserved
            RETURN "Borrowed (Reserved)"
        ELSE IF borrowed
            RETURN "Borrowed"
        ELSE IF reserved
            RETURN "Reserved"
        ELSE
            RETURN "Available"

    METHOD printBookDetails(book)
        DISPLAY book ID, title, author, status
        IF borrowed
            DISPLAY borrower ID
        IF due date exists
            DISPLAY due date
        IF reserved
            DISPLAY reserved member
            IF ready for collection
                DISPLAY collection deadline
            ELSE IF still borrowed
                DISPLAY waiting for borrower to return

    METHOD searchBooksByTitle(title)
        RETURN all books whose title contains title text

    METHOD searchBooksByAuthor(author)
        RETURN all books whose author contains author text

    METHOD checkAvailability(bookID)
        FIND book
        IF not found
            DISPLAY "Book not found"
        ELSE
            DISPLAY full book details

    METHOD processBorrowRequest(userID, bookID)
        CALL expireReservations()

        FIND member
        FIND book

        IF member not found
            DISPLAY error
            RETURN false

        IF book not found
            DISPLAY error
            RETURN false

        IF member already borrowed this book
            DISPLAY error
            RETURN false

        IF member borrowed count >= borrowingLimit
            DISPLAY borrowing limit reached
            RETURN false

        IF book is already borrowed
            DISPLAY error
            RETURN false

        IF book is reserved for another member
            DISPLAY error
            RETURN false

        SET due date = today + 14 days
        MARK book borrowed by member
        ADD book to member borrowed list
        REMOVE book from member reserved list
        ADD borrow notifications
        DISPLAY success and due date
        RETURN true

    METHOD returnBook(userID, bookID)
        CALL expireReservations()

        FIND member
        FIND book

        IF member or book not found
            DISPLAY error
            RETURN false

        IF book is not borrowed by this member
            DISPLAY error
            RETURN false

        CALCULATE overdue days
        IF overdue
            penalty = overdue days * latePenaltyPerDay
            ADD penalty to member

        REMOVE book from member borrowed list
        CLEAR book borrow data

        IF book was reserved by another member
            SET reservation ready date = today
            NOTIFY reserved member that book is available

        ADD return notifications
        DISPLAY success
        RETURN true

    METHOD reserveBook(userID, bookID)
        CALL expireReservations()

        FIND member
        FIND book

        IF member or book not found
            DISPLAY error
            RETURN false

        IF member already borrowed this book
            DISPLAY error
            RETURN false

        IF book is available now
            DISPLAY borrow instead of reserve
            RETURN false

        IF book already has reservation
            DISPLAY error
            RETURN false

        MARK book reserved by member
        ADD book to member reserved list
        ADD reservation notifications
        DISPLAY success
        RETURN true

    METHOD addBookRecord(bookID, title, author)
        IF inputs invalid OR book ID already exists
            RETURN false
        ADD new book
        RETURN true

    METHOD updateBookRecord(bookID, title, author)
        FIND book
        IF book not found OR data invalid
            RETURN false
        UPDATE title and author
        RETURN true

    METHOD removeBookRecord(bookID)
        FIND book
        IF not found
            RETURN false
        IF borrowed OR reserved
            RETURN false
        REMOVE book from system
        RETURN true

    METHOD addUserAccount(userID, name, password)
        IF ID already exists OR data invalid
            RETURN false
        ADD member account
        RETURN true

    METHOD updateUserAccount(userID, name, password)
        FIND member
        IF not found OR data invalid
            RETURN false
        UPDATE member details
        RETURN true

    METHOD removeUserAccount(userID)
        FIND member
        IF not found
            RETURN false
        IF member still has borrowed or reserved books
            RETURN false
        REMOVE member
        RETURN true

    METHOD addLibrarianAccount(librarianID, name, password)
        IF ID already exists OR data invalid
            RETURN false
        ADD librarian
        RETURN true

    METHOD updateLibrarianAccount(librarianID, name, password)
        FIND librarian
        IF not found OR data invalid
            RETURN false
        UPDATE librarian details
        RETURN true

    METHOD removeLibrarianAccount(librarianID)
        FIND librarian
        IF not found
            RETURN false
        REMOVE librarian
        RETURN true

    METHOD setBorrowingLimit(limit)
        IF limit between 1 and 5
            borrowingLimit = limit

    METHOD setLatePenalty(penalty)
        IF penalty >= 0
            latePenaltyPerDay = penalty

    METHOD loginUser(userID, password)
        RETURN member if credentials are correct

    METHOD loginLibrarian(librarianID, password)
        RETURN librarian if credentials are correct

    METHOD loginAdministrator(adminID, password)
        RETURN administrator if credentials are correct

    METHOD showUserBorrowingInfo(userID)
        FIND member
        DISPLAY:
            user ID
            name
            role
            borrowed books
            reserved books
            outstanding penalty
            overdue books

    METHOD showMemberNotifications(user)
        DISPLAY due soon notifications
        DISPLAY overdue notifications
        DISPLAY reservation notifications
        DISPLAY stored member-specific notifications

    METHOD showSystemNotifications()
        DISPLAY all system notifications

    METHOD generateLibraryReport()
        COUNT available books
        COUNT borrowed books
        COUNT reserved books
        COUNT overdue books
        COUNT users, librarians, administrators
        DISPLAY library totals and current rules

    METHOD generateOverdueReport()
        FOR each borrowed book
            IF overdue
                DISPLAY book ID, title, borrower, due date, overdue days

    METHOD generateMemberActivityReport()
        FOR each member
            DISPLAY number borrowed
            DISPLAY number reserved
            DISPLAY overdue count
            DISPLAY penalty total

    METHOD showRules()
        DISPLAY:
            max borrowing limit
            borrowing period
            reservation expiry
            late penalty

    METHOD listAccounts()
        DISPLAY all members
        DISPLAY all librarians
        DISPLAY all administrators









## Menus Pseudocode

    METHOD userMenu(currentUser)
       LOOP until logout
          EXPIRE reservations
          DISPLAY member options:
              1 view borrowing info
              2 search by title
              3 search by author
              4 check availability
              5 borrow book
              6 return book
              7 reserve book
              8 view notifications
              9 view all books
              10 logout
         READ choice
         PERFORM matching action


    METHOD librarianMenu(currentLibrarian)
       LOOP until logout
          EXPIRE reservations
          DISPLAY librarian options:
              1 add book
              2 update book
              3 remove book
              4 view all books
              5 handle borrow request
              6 generate library report
              7 generate overdue report
              8 generate member activity report
              9 view notifications
              10 logout
          READ choice
          PERFORM matching action


    METHOD administratorMenu(currentAdministrator)
      LOOP until logout
          EXPIRE reservations
          DISPLAY administrator options:
             1 create member account
             2 update member account
             3 remove member account
             4 create librarian account
             5 update librarian account
             6 remove librarian account
             7 list all accounts
             8 set borrowing limit
             9 set late penalty
             10 view library report
             11 view overdue report
             12 view member activity report
             13 view library rules
             14 view notifications
             15 logout
        READ choice
        PERFORM matching action








## Main Program Pseudocode

     MAIN
        CREATE Library object
        CALL loadSampleData()

        DISPLAY system setup
        DISPLAY sample member logins
        DISPLAY sample librarian login
        DISPLAY sample administrator login

    LOOP until exit
        EXPIRE reservations
        DISPLAY main menu:
            1 login as member
            2 login as librarian
            3 login as administrator
            4 search by title
            5 search by author
            6 check availability
            7 view all books
            8 exit

        READ choice

        IF choice = 1
            READ member ID and password
            IF login succeeds
                OPEN userMenu
            ELSE
                DISPLAY invalid login

        ELSE IF choice = 2
            READ librarian ID and password
            IF login succeeds
                OPEN librarianMenu
            ELSE
                DISPLAY invalid login

        ELSE IF choice = 3
            READ administrator ID and password
            IF login succeeds
                OPEN administratorMenu
            ELSE
                DISPLAY invalid login

        ELSE IF choice = 4
            READ title keyword
            DISPLAY search results

        ELSE IF choice = 5
            READ author keyword
            DISPLAY search results

        ELSE IF choice = 6
            READ book ID
            DISPLAY availability

        ELSE IF choice = 7
            DISPLAY all books

        ELSE IF choice = 8
            DISPLAY goodbye
            STOP

