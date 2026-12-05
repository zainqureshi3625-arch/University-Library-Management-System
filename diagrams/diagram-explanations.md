# Diagram Explanations

University Library Management System

All four diagrams follow the Software Requirements Specification (SRS). The requirement numbers (FR-01 to FR-10) are the same as in the SRS.

## 1. Use Case Diagram

File: `Use_Case_Diagram.drawio`

The use case diagram shows who uses the library system and what each person can do. The actors are the Student, the Faculty Member, the Librarian and the Library Administrator. The use cases are the ten functional requirements of the SRS: maintain book and copy records (FR-01), search books (FR-02), register members (FR-03), issue a book (FR-04), record a return (FR-05), reserve a book (FR-06), view borrowed books (FR-07), send reminders and overdue notices (FR-08), view the overdue list (FR-09) and log in with role-based access (FR-10).

## 2. Class Diagram

File: `Class_Diagram.drawio`

The class diagram shows the main parts of the system and how they are connected. The classes are Book, BookCopy, Reservation, Loan, Member, Librarian, Administrator and User. A book has one or more copies, and each copy has a status (available, borrowed or reserved). Member, Librarian and Administrator are kinds of User, so they all log in and see only the tasks of their role (FR-10). A member makes reservations (FR-06), and a loan records the issue date, the due date and the late return (FR-04, FR-05). The LibraryManagementSystem class sends the reminders and overdue notices and finds the overdue books (FR-08, FR-09).

## 3. Sequence Diagram: Borrowing a Book

File: `sequence-diagram.drawio`

The sequence diagram shows the steps in order when a librarian issues a book. The librarian sends the request to the system. The system checks that the member is registered (FR-03) and that the book copy is available (FR-01). If both checks pass, the system creates the loan, the loan sets the due date from the loan period (FR-04), and the copy status changes to Borrowed. The librarian then sees a confirmation with the due date. If a check fails, the librarian sees an error message.

## 4. Activity Diagram: Returning a Book and Overdue Books

File: `Activity_Diagram.drawio`

The activity diagram shows the flow of work with choices. When a book is returned, the librarian records the return and the system checks if the return date is after the due date. A late return is marked as late (FR-05). Then the system checks if another member has a reservation. If yes, the copy becomes Reserved for that member (FR-06). If no, the copy becomes Available. The second part of the diagram shows the overdue process: the system finds the overdue books, sends an overdue notice to the member (FR-08) and shows the list of overdue books to the librarian (FR-09).
