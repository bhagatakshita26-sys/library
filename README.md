# library
#include <iostream>
#include <vector>
#include <string>
#include <ctime> // For date/time handling
#include <iomanip> // For formatting output

// --- Book Class ---
class Book {
public:
    std::string id;
    std::string title;
    std::string author;
    bool isAvailable;

    Book(std::string id, std::string title, std::string author)
        : id(id), title(title), author(author), isAvailable(true) {}

    void display() const {
        std::cout << "ID: " << id << ", Title: " << title << ", Author: " << author
                  << ", Available: " << (isAvailable ? "Yes" : "No") << std::endl;
    }
};

// --- Borrower Class ---
class Borrower {
public:
    std::string id;
    std::string name;
    std::string contact;

    Borrower(std::string id, std::string name, std::string contact)
        : id(id), name(name), contact(contact) {}

    void display() const {
        std::cout << "ID: " << id << ", Name: " << name << ", Contact: " << contact << std::endl;
    }
};

// --- Transaction Class ---
class Transaction {
public:
    std::string transactionId;
    std::string bookId;
    std::string borrowerId;
    time_t issueDate;
    time_t returnDate; // 0 if not returned yet

    Transaction(std::string transId, std::string bId, std::string borrId)
        : transactionId(transId), bookId(bId), borrowerId(borrId), issueDate(time(0)), returnDate(0) {}

    void display() const {
        std::cout << "Transaction ID: " << transactionId << ", Book ID: " << bookId
                  << ", Borrower ID: " << borrowerId << ", Issue Date: " << std::put_time(std::localtime(&issueDate), "%Y-%m-%d")
                  << ", Return Date: ";
        if (returnDate != 0) {
            std::cout << std::put_time(std::localtime(&returnDate), "%Y-%m-%d") << std::endl;
        } else {
            std::cout << "N/A (Not Returned)" << std::endl;
        }
    }
};

// --- Library Management System Class ---
class LibrarySystem {
private:
    std::vector<Book> books;
    std::vector<Borrower> borrowers;
    std::vector<Transaction> transactions;
    int nextTransactionId = 1;

public:
    void addBook(const Book& book) {
        books.push_back(book);
        std::cout << "Book added successfully." << std::endl;
    }

    void addBorrower(const Borrower& borrower) {
        borrowers.push_back(borrower);
        std::cout << "Borrower added successfully." << std::endl;
    }

    void issueBook(const std::string& bookId, const std::string& borrowerId) {
        Book* bookPtr = nullptr;
        for (auto& book : books) {
            if (book.id == bookId) {
                bookPtr = &book;
                break;
            }
        }

        Borrower* borrowerPtr = nullptr;
        for (auto& borrower : borrowers) {
            if (borrower.id == borrowerId) {
                borrowerPtr = &borrower;
                break;
            }
        }

        if (bookPtr && borrowerPtr && bookPtr->isAvailable) {
            bookPtr->isAvailable = false;
            transactions.emplace_back(std::to_string(nextTransactionId++), bookId, borrowerId);
            std::cout << "Book issued successfully." << std::endl;
        } else {
            std::cout << "Error: Book not found, borrower not found, or book is not available." << std::endl;
        }
    }

    void returnBook(const std::string& bookId) {
        Book* bookPtr = nullptr;
        for (auto& book : books) {
            if (book.id == bookId) {
                bookPtr = &book;
                break;
            }
        }

        if (bookPtr && !bookPtr->isAvailable) {
            bookPtr->isAvailable = true;
            for (auto& trans : transactions) {
                if (trans.bookId == bookId && trans.returnDate == 0) {
                    trans.returnDate = time(0);
                    break;
                }
            }
            std::cout << "Book returned successfully." << std::endl;
        } else {
            std::cout << "Error: Book not found or not currently issued." << std::endl;
        }
    }

    void listAllBooks() const {
        std::cout << "\n--- All Books ---" << std::endl;
        for (const auto& book : books) {
            book.display();
        }
    }

    void listAllBorrowers() const {
        std::cout << "\n--- All Borrowers ---" << std::endl;
        for (const auto& borrower : borrowers) {
            borrower.display();
        }
    }

    void listAllTransactions() const {
        std::cout << "\n--- All Transactions ---" << std::endl;
        for (const auto& trans : transactions) {
            trans.display();
        }
    }
};

int main() {
    LibrarySystem library;

    // Adding some sample data
    library.addBook(Book("B001", "The Great Gatsby", "F. Scott Fitzgerald"));
    library.addBook(Book("B002", "1984", "George Orwell"));
    library.addBorrower(Borrower("BR001", "Alice Smith", "alice@example.com"));
    library.addBorrower(Borrower("BR002", "Bob Johnson", "bob@example.com"));

    // Performing some operations
    library.issueBook("B001", "BR001");
    library.issueBook("B002", "BR002");
    library.listAllBooks();
    library.listAllTransactions();

    library.returnBook("B001");
    library.listAllBooks();
    library.listAllTransactions();

    return 0;
}
