## Entities

Velvetdb stores your data as entities connected with relationships.
Entity is a POJO with a unique key. In velvetdb every entity instance embed its key.

Tip: keys should only be unique within a entity kind. 

Declare your entity class: it must have a no-arg constructor and a key field:

public class Book {
   @Key
   private String isbn;
   private String title;
   private int year;
}

Don't have a natural unique key ? Let velvetdb autogenerate it:

public class Author {
   @AutoKey
   private Long id;
   private String firstName;
   private String lastName;
   . . .
}

Tip: tired of boilerplate getters/setters/constructors ? use lombok !

Define your entities:
IEntityDef<String, Book> BOOK = Entities.pojo(Book.class);
IEntityDef<Long, Book> AUTHOR = Entities.pojo(Author.class);

velvetdb provides key-value storage operations: 

Store your book in database:
BOOK.put(velvet, book);

Get book by key (isbn):
Book book = BOOK.get(velvet, "978-3-16-148410-0");

Get all books:
List<Book> book = BOOK.all(velvet);
or all book keys (isbns):
List<String> book = BOOK.allKeys(velvet);

Delete
BOOK.delete(velvet, "978-3-16-148410-0");

Update
book.setTitle("New Title");
BOOK.put(velvet, book);

##Relationships

One to one relationship.

Let's assume that each author has zero or one passport:

public class Passport {
   @Key 
   private String number;
   private LocalDate expires;
   . . . 
}
IEntityDef<String, Passport> PASSPORT = Entities.create(Passport.class);

Define one-to-one relationship between author and passport:
ISingleLinkDef<Long, Author, String, Passport> AUTHOR_PASSPORT = Links.single(AUTHOR, PASSPORT);

Connect author with his/her passport (make sure both are already stored in db)
AUTHOR_PASSPORT.connect(velvet, author, passport);
or by keys:
AUTHOR_PASSPORT.connectKeys(velvet, 12345L, "AX563483");
Tip: connection author with another passport will destroy the link to old passport.

Get author's passport:
Passport passport = AUTHOR_PASSPORT.single(velvet, author);

Remove relationship between entities:
AUTHOR_PASSPORT.disconnect(velvet, author, passport);
or by keys:
AUTHOR_PASSPORT.disconnectKeys(velvet, 12345L, "AX563483");

One to many:

IMultiLink<Long, Author, String, Book> AUTHOR_BOOKS = Links.oneToMany(BOOK, AUTHOR);

Connect.disconnect is same as for one-to-many relationships book, except that connecting multiple books to a single author does not overwrite the link:

AUTHOR_BOOK.connect(velvet, author, book);
or by keys
AUTHOR_BOOK.connectKey(velvet, 12345L, "978-3-16-148410-0");
Tip: Make sure both author and book are already stored in db before connecting them.

Get all author's books:
List<Book> book = AUTHOR_BOOK.multi(velvet, author);

Remove relationship between entities:
AUTHOR_BOOK.disconnect(velvet, author, book);

##Bidirectional relationships
In the above example you can get author's passport, but you can't get author by passport. To enable queries in both directions, use bidirectional links:

IBiSingleLinkDef<Long, Author, String, Passport> AUTHOR_PASSPORT = Links.biSingle(AUTHOR, PASSPORT);

Now use back() method to get the relationship from passport to author:

Author author = AUTHOR_PASSPORT.back().single(velvet, passport);

You can connect or disconnect via back link as well as via the direct link, result is identical:
AUTHOR_PASSPORT.back().connect(velvet, passport, author);

AUTHOR_PASSPORT.back().back() is the original AUTHOR_PASSPORT relationship.

Similarly, you can define a bidirectional one-to-many relationship:

IBiMultiLink<Long, Author, String, Book> AUTHOR_BOOKS = Links.biOneToMany(AUTHOR, BOOK);

Get book's author:
Author author = AUTHOR_BOOKS.back().single(velvet, book);