# Library-Management-System
Library Management System using Python

Project Description

The Library Management System is a Python-based application designed to manage library books easily.

Features

- Add new books.
- View all available books.
- Search books using Book ID.
- Issue books.
- Return books.
- Display book details and availability status.

Technologies Used

- Python

Python Concepts

- Functions
- Lists
- Dictionaries
- While Loop
- For Loop
- Conditional Statements
- User Input

How to Run

1. Install Python.
2. Download or clone this repository.
3. Open the project folder.
4. Run the following command:

"python library_management.py"

Conclusion

This project helps beginners understand Python programming through a real-world library management application.

books = []

def add_book():
    book_id = input("Enter Book ID: ")
    title = input("Enter Book Name: ")
    author = input("Enter Author Name: ")

    book = {
        "id": book_id,
        "title": title,
        "author": author,
        "status": "Available"
    }

    books.append(book)
    print("Book added successfully!")

def view_books():
    if not books:
        print("No books available.")
    else:
        for book in books:
            print("\nBook ID:", book["id"])
            print("Book Name:", book["title"])
            print("Author:", book["author"])
            print("Status:", book["status"])

def search_book():
    book_id = input("Enter Book ID: ")

    for book in books:
        if book["id"] == book_id:
            print("Book Found:", book["title"])
            return

    print("Book not found!")

def issue_book():
    book_id = input("Enter Book ID: ")

    for book in books:
        if book["id"] == book_id:
            if book["status"] == "Available":
                book["status"] = "Issued"
                print("Book issued successfully!")
            else:
                print("Book already issued.")
            return

    print("Book not found!")

def return_book():
    book_id = input("Enter Book ID: ")

    for book in books:
        if book["id"] == book_id:
            if book["status"] == "Issued":
                book["status"] = "Available"
                print("Book returned successfully!")
            else:
                print("Book is already available.")
            return

    print("Book not found!")

while True:
    print("\n===== LIBRARY MANAGEMENT =====")
    print("1. Add Book")
    print("2. View Books")
    print("3. Search Book")
    print("4. Issue Book")
    print("5. Return Book")
    print("6. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_book()
    elif choice == "2":
        view_books()
    elif choice == "3":
        search_book()
    elif choice == "4":
        issue_book()
    elif choice == "5":
        return_book()
    elif choice == "6":
        print("Thank you!")
        break
    else:
        print("Invalid choice!")

