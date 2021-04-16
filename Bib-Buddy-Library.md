# Shelf Overview / Library
* In the Library you can see all of your created shelves where the books and notes are stored. 
* The number of stored books and notes of a shelf are displayed.
* If you need help you can select help in the menu. 
* You can sort shelves alphabetically (ascending, descending) and by modification dates (latest, oldest). 
* You can create a new shelf to store books and notes.
* You can rename a shelf by left to right swipe or with the option menu when one shelf is selected.
* You can delete a shelf with all of its contents (books, notes) with right to left swipe or in the options menu when at least one shelf is selected.
* You can share the whole library in BibTeX format where all books, their information and all their text notes (are combined into one note) are exported.

<p align="center">
<img src="https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-bib-buddy/blob/dev/ScreenshotsWiki/Library.png">
</p>

# Book Overview
* When clicking on a shelf in the shelf overview you see all the books of that shelf.
* You can get help what you can do in the book overview.
* You can sort books alphabetically (ascending, descending) and by modification dates (latest, oldest).
* You can change all the information of a book like title, ISBN, and authors.
* You can delete a book with all of its notes.
* You can export the containing books of the selected shelf.
* You can import a BibTeX file to save the containing books in the selected shelf.
* You can create a new book by clicking on the + Button. You can then select how you want to add a book. Three features to add a new book are described below.

<p align="center">
<img src="https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-bib-buddy/blob/dev/ScreenshotsWiki/LibraryBooks.png">
</p>

## Add Book with Barcode Scanner
* You can scan the ISBN of a book to add it.
* When the ISBN of the book is found in the API the book gets added to the database if you click on the confirm button in the book information view.
* If not you get a message that the ISBN of the book was not found.
* After successfully scanning a barcode that exists in the API the book information from the API is shown. You can see and modify incorrect data. Afterwards you can scan another barcode again. Like this you can scan multiple books one after another.

## Add Book with Online Search
* You can type the ISBN of a book to add it.
* When the ISBN is found the current view is replaced with the books information where you can edit and see the book directly. 
* If not you get a message that the ISBN was not found and you can type another ISBN to search for.

## Add Book with Book Form
* You can add a book manually by typing the information of a book in a form. 
* The ISBN, title, subtitle, published year, publisher, edition, additional information and authors of a book can be filled in.
* When your text input contains invalid data the field with the false information is highlighted in red. If it is valid the field is green. When all fields are valid the book gets added and the book overview is shown.
* You can see the authors of a book when s/he clicks on "Autoren bearbeiten". By doing that an overview of the authors is shown where you can add, delete and edit them.

### Add Author to book with Author Fragment
* You can add a new author by clicking on the + Button.
* Afterwards a AuthorFormFragment is shown were you can enter the title, first name and last name of the author.
* After adding the author the you see the author overview.

<p align="center">
<img src="https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-bib-buddy/blob/dev/ScreenshotsWiki/LibraryBookAdd.png">
</p>

# Note Overview
* When clicking on a book in the book overview you see all the notes of that book.
* You can get help what you can do in the note overview in the menu.
* When clicking on an existing text note you can edit the note just like a text editor.
* The audio note can be directly played in this view. You can play and hear the recorded audio note.
* You can add a new note by clicking on the + Button. There are two different possibilities to add a new note which are described in the following.

## Add Note as a text file
* You can write your own thoughts in form of a text. The text can be marked as bold, italic, underline and strikethrough. 
* You can create bullet points and quotes in the editor. 
* You can undo and redo their action.

## Add Note as an audio file
* You can record an audio file if you click on the record button in the middle of the screen. 
* When you use the back button while recording the audio file is saved. 
* When you click on the recording button and after sometime again (when your recording is done) the file is also saved. 
* If you click on the record button again a new audio file will be recorded. Like that multiple audio files can be recorded one after another.

<p align="center">
<img src="https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-bib-buddy/blob/dev/ScreenshotsWiki/LibraryNotesScreen.png">
</p>

