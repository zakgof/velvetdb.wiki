_Entity_ is a Java class with a defined primary key.

Let's define entity using this POJO class:

```java
    public class Book {
        private String isbn;
        private String title;
        private int year;

        public String getIsbn() {
            return isbn;
        }
        ...
    }
```
### Explicit primary keys

Primary key can be defined using a `Function` that returns a key from entity:
```java
    IEntityDef<String, Book> BOOK = Entities.from(Book.class).make(String.class, Book::getIsbn);
```
or annotating a key field or a key returning method:
```java
   public class Book {
        @Key private String isbn;
        or
        @Key public String getIsbn() {
            return isbn;
        }
        ...
   }
  
   IEntityDef<String, Book> BOOK = Entities.create(Book.class);
```
### Keyless entities

If your entity does not have a natural key, velvetdb can generate a unique `long` for you. Just define your entity as _keyless_:
```java  
   IKeylessEntityDef<Book> BOOK = Entities.keyless(Book.class);
```
Once you save a keyless entity to database, its key is generated:
```java  
   long key = BOOK.put(velvet, book);

   Book book2 = BOOK.get(velvet, key); // Same book
   long key2 = BOOK.keyOf(book); // Same key
```
### Basic CRUD operations

Store your book in database:
```java
    BOOK.put(velvet, book);
```
Get a book by its key (ISBN):
```java
    Book book = BOOK.get(velvet, "978-3-16-148410-0");
```
Get all books or all keys:
```java
   List<Book> books = BOOK.batchGetAllList(velvet);
   List<String> isbns = BOOK.batchGetAllKeys(velvet);
```
Update
```java
      book.setTitle("New Title");
      BOOK.put(velvet, book);
```
Delete
```java
      BOOK.delete(velvet, "978-3-16-148410-0");
```
More entity API:
```java
     // How many books are there ?
     long booksCount = BOOK.size();

     // What are the key and entity classes ?
     Class<Book> entityClass = BOOK.getValueClass();
     Class<String> keyClass = BOOK.getKeyClass();

```