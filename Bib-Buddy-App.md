TODO images when app is finished.

# Home Screen
* TODO describe what the user can do here

# Search Screen
* A user can look for their created shelves, books and notes.
* A user can search for the names of the shelves.
* A user can search for the names of the books.
* A user can search for the names of the notes. 
* A user can sort search results alphabetically (ascending, descending) and by modification dates (latest, oldest).
* A user can filter search results by shelves, books and notes.

 
# Library Screen
## Shelf Overview
* A user sees all created shelves where the books and notes are stored. 
* The number of stored books and notes of a shelf are displayed.
* A user can get help what s/he can do in the shelf overview.
* A user can sort shelves alphabetically (ascending, descending) and by modification dates (latest, oldest).
* A user can create a new shelf to store books and notes.
* A user can rename a shelf.
* A user can delete a shelf with all of its contents (books, notes).
* A user can export the whole library in `BibTeX` format.

## Book Overview
* When clicking on a shelf in the shelf overview a user sees all the books of that shelf.
* A user can get help what s/he can do in the book overview.
* A user can sort books alphabetically (ascending, descending) and by modification dates (latest, oldest).
* A user can change all the information of a book like title, ISBN, and author.
* A user can delete a book with all of its notes.
* A user can export the containing books of the selected shelf.
* A user can import a `BibTeX` file to save the containing books in the selected shelf.
* A user can create a new book by clicking on the + Button. A user can then select how s/he wants to add a book. Three features to add a new book are described below.

### Add Book with Barcode Scanner
* A user can scan the ISBN of a book to add it.
* When the ISBN of book is found in the API the book gets added to the database.
* If not the user gets a message that the ISBN of the book was not found.
* After successfully scanning a barcode, the barcode scanner is closed even if no book was found with the ISBN. If the ISBN exists the data of the added book is shown as the book form so that the user can see and modify incorrect data. (TODO)

### Add Book with Online Search
* A user can type the ISBN of a book to add it.
* When the ISBN is found in the API the current fragment is replaced with the book form to see the information of the book. (TODO)
* If not the user gets a message that the ISBN was not found and the user can type another ISBN to search for.

### Add Book with Book Form
* A user can add a book by manually typing the information of a book in a form. 
* The ISBN, title, subtitle, published year, publisher, volume, edition, additional information and authors of a book can be filled in.
* When the user input contains invalid data the field with the false information is highlighted in red. If it is valid the field is green. When all fields are valid the book gets added and the book overview is shown.
* A user can see the authors of a book when s/he clicks on "Autoren bearbeiten". By doing that the  AuthorFragment with an overview of the authors is shown.

#### Add Author to book with Author Fragment
* In this Fragment a user can add a new author by clicking on the + Button.
* Afterwards a AuthorFormFragment is shown were a user can enter the data of the author with the title, first name and last name of the author.
* After adding the author the Author Fragment is opened where the user gets an overview of the added authors.

## Note Overview
* When clicking on a book in the book overview a user sees all the notes of that book.
* A user can get help what s/he can do in the note overview.
* When clicking on an existing text note the user can edit the note just like a text editor.
* TODO When clicking on an existing audio note the user can play and hear the recorded note.
* TODO When clicking on an existing image note the user sees an image of the taken note.
* A user can add a new note by clicking on the + Button. There are three different possibilities to add a new note which are described in the following.

### Add Note as a text file
* A user can write her/his own thoughts in form of a text. The text can be marked as bold, italic, underline and strikethrough. 
* A user can create bullet points and quotes in the editor. 
* A user can undo and redo their action.

### Add Note as an audio file
* TODO

### Add Note as an image file
* TODO

# Notes Screen
* A user sees all of the created notes. 
* A user can select a note and edit it.
* A user can delete one or multiple notes by selecting them or with swipe to delete.
* A user can sort their notes (ascending, descending) and by modification dates (latest, oldest).