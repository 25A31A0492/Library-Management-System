# Library-Management-System
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Book {
    int id;
    char title[50];
    char author[50];
    int quantity;
};

struct Issue {
    int book_id;
    char student[50];
};

void addBook();
void displayBooks();
void searchBook();
void issueBook();
void returnBook();

int main() {
    int choice;

    do {
        printf("\n===== Library Management System =====\n");
        printf("1. Add Book\n");
        printf("2. Display Books\n");
        printf("3. Search Book\n");
        printf("4. Issue Book\n");
        printf("5. Return Book\n");
        printf("0. Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch(choice) {
            case 1: addBook(); break;
            case 2: displayBooks(); break;
            case 3: searchBook(); break;
            case 4: issueBook(); break;
            case 5: returnBook(); break;
            case 0: exit(0);
            default: printf("Invalid choice!\n");
        }
    } while(choice != 0);

    return 0;
}

void addBook() {
    struct Book b;
    FILE *fp = fopen("books.dat", "ab");

    printf("\nEnter Book ID: ");
    scanf("%d", &b.id);
    printf("Enter Title: ");
    scanf(" %[^\n]", b.title);
    printf("Enter Author: ");
    scanf(" %[^\n]", b.author);
    printf("Enter Quantity: ");
    scanf("%d", &b.quantity);

    fwrite(&b, sizeof(b), 1, fp);
    fclose(fp);
    printf("Book added successfully!\n");
}

void displayBooks() {
    struct Book b;
    FILE *fp = fopen("books.dat", "rb");

    if (fp == NULL) {
        printf("No books found!\n");
        return;
    }

    printf("\nID\tTitle\t\tAuthor\t\tQty\n");
    while (fread(&b, sizeof(b), 1, fp)) {
        printf("%d\t%s\t\t%s\t\t%d\n", b.id, b.title, b.author, b.quantity);
    }
    fclose(fp);
}

void searchBook() {
    struct Book b;
    int id, found = 0;
    FILE *fp = fopen("books.dat", "rb");

    printf("\nEnter Book ID to search: ");
    scanf("%d", &id);

    while (fread(&b, sizeof(b), 1, fp)) {
        if (b.id == id) {
            printf("Book Found!\n");
            printf("Title: %s\nAuthor: %s\nQuantity: %d\n",
                   b.title, b.author, b.quantity);
            found = 1;
            break;
        }
    }
    if (!found)
        printf("Book not found!\n");

    fclose(fp);
}

void issueBook() {
    struct Book b;
    struct Issue i;
    FILE *fp = fopen("books.dat", "rb+");
    FILE *fi = fopen("issue.dat", "ab");
    int id, found = 0;

    printf("\nEnter Book ID to issue: ");
    scanf("%d", &id);

    while (fread(&b, sizeof(b), 1, fp)) {
        if (b.id == id && b.quantity > 0) {
            printf("Enter Student Name: ");
            scanf(" %[^\n]", i.student);

            b.quantity--;
            i.book_id = id;

            fseek(fp, -sizeof(b), SEEK_CUR);
            fwrite(&b, sizeof(b), 1, fp);
            fwrite(&i, sizeof(i), 1, fi);

            printf("Book issued successfully!\n");
            found = 1;
            break;
        }
    }

    if (!found)
        printf("Book not available or not found!\n");

    fclose(fp);
    fclose(fi);
}

void returnBook() {
    struct Book b;
    struct Issue i;
    FILE *fp = fopen("books.dat", "rb+");
    FILE *fi = fopen("issue.dat", "rb");
    FILE *temp = fopen("temp.dat", "wb");
    int id, found = 0;

    printf("\nEnter Book ID to return: ");
    scanf("%d", &id);

    while (fread(&i, sizeof(i), 1, fi)) {
        if (i.book_id == id && !found) {
            found = 1;
        } else {
            fwrite(&i, sizeof(i), 1, temp);
        }
    }

    if (found) {
        while (fread(&b, sizeof(b), 1, fp)) {
            if (b.id == id) {
                b.quantity++;
                fseek(fp, -sizeof(b), SEEK_CUR);
                fwrite(&b, sizeof(b), 1, fp);
                break;
            }
        }
        printf("Book returned successfully!\n");
    } else {
        printf("Issue record not found!\n");
    }

    fclose(fp);
    fclose(fi);
    fclose(temp);
    remove("issue.dat");
    rename("temp.dat", "issue.dat");
}
