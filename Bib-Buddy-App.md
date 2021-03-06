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
* A user sees all created shelves where a user can save books and notes. 
* The number of books and notes of a shelf are displayed.
* A user can get help what s/he can do in the shelf overview.
* TODO A user can sort shelves alphabetically (ascending, descending) and by modification dates (latest, oldest).
* A user can create a new shelf to store books and notes.
* A user can rename the name of a shelf.
* A user can delete a shelf with all of its content (books, notes).
* A user can export the whole library in `BibTeX` format.

## Book Overview
* When clicking on a shelf in the shelf overview a user sees all the books of that shelf.
* A user can get help what s/he can do in the book overview.
* TODO A user can sort books alphabetically (ascending, descending) and by modification dates (latest, oldest).
* A user can change all the information of a book like title, ISBN, and author.
* A user can delete a book with all of its notes.
* TODO A user can export books. ...
* A user can create a new book by clicking on the + Button. A user can then select how s/he wants to add a book. Three features to add a new book is described below.

### Add Book with Barcode Scanner
* A user can scan the ISBN of a book to add it.
* When the ISBN of book is found in the API the book gets added to the database.
* If not the user gets a message that the ISBN of the book was not found.
* TODO After successfully scanning a barcode, the barcode scanner is closed and the book overview is opened so that the user can see the book overview even if no book was found with the ISBN.

### Add Book with Online Search
* A user can type the ISBN of a book to add it.
* When the ISBN is found in the API the current fragment is replaced with the book overview fragment and the book gets added.
* If not the user gets a message that the ISBN was not found and the user can type another ISBN to search for.

### Add Book with Book Form
* A user can add a book by manually typing the information of a book in a form. 
* The ISBN, title, subtitle, published year, publisher, volume, edition, additional information and authors of a book can be filled in.
* When the user input contains invalid data the field with the false information is highlighted in red. If it is valid the field is green. When all fields are valid the book gets added and the book overview is shown.
* TODO Adding authors of a book
* TODO what else to do in the book form


## Note Overview
* When clicking on a book in the book overview a user sees all the notes of that book.
* A user can get help what s/he can do in the note overview.
* A user can add a new note by clicking on the + Button.

### Add Note as a text file
* TODO describe what a user can do in the text note editor.

### Add Note as an audio file
* TODO

### Add Note as an image file
* TODO

# Notes Screen
* A user sees all of the created notes. 
* A user can select a note and edit it.
* TODO A user can sort their notes (ascending, descending) and by modification dates (latest, oldest).