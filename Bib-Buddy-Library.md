# Shelf Overview / Library
* A user can see all of their created shelves where the books and notes are stored. 
* The number of stored books and notes of a shelf are displayed.
* If a user needs help s/he can select the help in the menu. 
* A user can sort shelves alphabetically (ascending, descending) and by modification dates (latest, oldest).
* A user can create a new shelf to store books and notes.
* A user can rename a shelf by left to right swipe or with the option menu when one shelf is selected.
* A user can delete a shelf with all of its contents (books, notes) with right to left swipe or in the options menu when at least one shelf is selected.
* A user can share the whole library in BibTeX format where all books, their information and all their text notes are combined into one note are exported.

<p align="center">
<img src="https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-bib-buddy/blob/dev/ScreenshotsWiki/Library.png">
</p>

# Book Overview
* When clicking on a shelf in the shelf overview a user sees all the books of that shelf.
* A user can get help what s/he can do in the book overview.
* A user can sort books alphabetically (ascending, descending) and by modification dates (latest, oldest).
* A user can change all the information of a book like title, ISBN, and author.
* A user can delete a book with all of its notes.
* A user can export the containing books of the selected shelf.
* A user can import a BibTeX file to save the containing books in the selected shelf.
* A user can create a new book by clicking on the + Button. A user can then select how s/he wants to add a book. Three features to add a new book are described below.

<p align="center">
<img src="https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-bib-buddy/blob/dev/ScreenshotsWiki/LibraryBooks.png">
</p>

## Add Book with Barcode Scanner
* A user can scan the ISBN of a book to add it.
* When the ISBN of the book is found in the API the book gets added to the database if the user clicks on the confirm button in the book information view.
* If not the user gets a message that the ISBN of the book was not found.
* After successfully scanning a barcode that exists in the API the book information from the API is shown. A user can see and modify incorrect data. Afterwards a user can scan another barcode again. Like this a user can scan multiple books after another.

## Add Book with Online Search
* A user can type the ISBN of a book to add it.
* When the ISBN is found in the API the current fragment is replaced with the book form to see the information of the book. 
* If not the user gets a message that the ISBN was not found and the user can type another ISBN to search for.

## Add Book with Book Form
* A user can add a book by manually typing the information of a book in a form. 
* The ISBN, title, subtitle, published year, publisher, edition, additional information and authors of a book can be filled in.
* When the user input contains invalid data the field with the false information is highlighted in red. If it is valid the field is green. When all fields are valid the book gets added and the book overview is shown.
* A user can see the authors of a book when s/he clicks on "Autoren bearbeiten". By doing that the  AuthorFragment with an overview of the authors is shown.

### Add Author to book with Author Fragment
* In this Fragment a user can add a new author by clicking on the + Button.
* Afterwards a AuthorFormFragment is shown were a user can enter the data of the author with the title, first name and last name of the author.
* After adding the author the Author Fragment is opened where the user gets an overview of the added authors.

<p align="center">
<img src="https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-bib-buddy/blob/dev/ScreenshotsWiki/LibraryBookAdd.png">
</p>

# Note Overview
* When clicking on a book in the book overview a user sees all the notes of that book.
* A user can get help what s/he can do in the note overview.
* When clicking on an existing text note the user can edit the note just like a text editor.
* The audio note can be directly played in this view. The user can play and hear the recorded audio note.
* A user can add a new note by clicking on the + Button. There are two different possibilities to add a new note which are described in the following.

## Add Note as a text file
* A user can write her/his own thoughts in form of a text. The text can be marked as bold, italic, underline and strikethrough. 
* A user can create bullet points and quotes in the editor. 
* A user can undo and redo their action.

## Add Note as an audio file
* A user can record an audio file if s/he clicks on the record button in the middle of the screen. 
* When a user uses the back button while recording the audio file is saved. 
* When a user clicks on the recording button and after after sometime again the file is also saved. 
* If a user clicks on the record button again a new audio file will be recorded. Like that multiple audio files can be recorded one after another.

<p align="center">
<img src="https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-bib-buddy/blob/dev/ScreenshotsWiki/LibraryNotesScreen.png">
</p>

