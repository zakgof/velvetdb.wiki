_Links_ are relationships between entities.

### One-to-one relationships

Let's assume that each `Person` entity has zero (or no) passport:
```java
    IEntityDef<Long, Person> PERSON = Entities.create(Person.class);
    IEntityDef<String, Passport> PASSPORT = Entities.create(Passport.class);
```
Define one-to-one relationship between author and passport:
```java
    ISingleLinkDef<Long, Person, String, Passport> PERSON_PASSPORT = Links.single(PERSON, PASSPORT);
```
Connect a person with his/her passport (make sure both are already stored in db)
```java
    PERSON_PASSPORT.connect(velvet, person, passport);
    // or by keys:
    PERSON_PASSPORT.connectKeys(velvet, 12345L, "AX563483");
```
_Tip: connecting a person to another passport will destroy the link to the old passport (but the old password will still exist in the database)_

Get a person's passport:
```java
    Passport passport = PERSON_PASSPORT.get(velvet, person);
```
Remove a link between entities:
```java
    PERSON_PASSPORT.disconnect(velvet, person, passport);
    // or by keys:
    PERSON_PASSPORT.disconnectKeys(velvet, 12345L, "AX563483");
```
### One-to-many relationships:

Let's assume that each `Person` could be an author of multiple _Books_ (but a book can have only one author in this example):
```java
    IEntityDef<Long, Person> AUTHOR = Entities.create(Person.class);
    IEntityDef<String, Book> BOOK = Entities.create(Book.class);
```
Define a link:
```java
    IMultiLinkDef<Long, Person, String, Book> AUTHOR_BOOKS = Links.oneToMany(BOOK, AUTHOR);
```
Connecting/disconnecting works the same as for one-to-many relationships, except that connecting an author with multiple books does not overwrite the link:
```java
    AUTHOR_BOOKS.connect(velvet, author, book);

    AUTHOR_BOOKS.disconnect(velvet, author, book);
```    
Tip: Make sure both author and book are already stored in db before connecting them.

Get all the author's books:
```java
    List<Book> books = AUTHOR_BOOK.get(velvet, author);
``` 
### Bidirectional relationships
In the above example you can get author's passport, but you can't get author by passport. To enable queries in both directions, use bidirectional links:
```java
IBiSingleLinkDef<Long, Author, String, Passport> AUTHOR_PASSPORT = Links.biSingle(AUTHOR, PASSPORT);
```
Now use `back()` method to get the relationship from passport to author:

```java
Author author = AUTHOR_PASSPORT.back().single(velvet, passport);
```

You can connect or disconnect via back link as well as via the direct link, the result is identical:
```java
AUTHOR_PASSPORT.back().connect(velvet, passport, author);
```
`AUTHOR_PASSPORT.back().back()` is the original AUTHOR_PASSPORT relationship.

Similarly, you can define a bidirectional one-to-many relationship:
```java
IBiMultiLinkDef<Long, Person, String, Book> AUTHOR_BOOKS = Links.biMulti(AUTHOR, BOOK);
```
Get a book's author:
```java
Person author = AUTHOR_BOOKS.back().get(velvet, book);
```
### Many-to-many relationships:

Very similar to the previous example. Many-to-many can only be bidirectional.
Let's assume a book can have multiple authors and any person can be an author (or a co-author) of multiple books:
```java
IManyToManyLinkDef<Long, Person, String, Passport> AUTHOR_BOOKS = Links.biManyToMany(AUTHOR, BOOK);
```
For a many-to-many links, back() returns also a many-to-many link:

```java
List<Person> authorsOfABook = AUTHOR_BOOKS.back().get(velvet, book);
```
