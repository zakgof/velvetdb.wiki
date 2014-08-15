# Concepts

## Velvet Nodes

A class for storing in VelvetDB should comply with the following rules:
- has a no-arg constructor
- has exactly one key field

Key field can be either:
- a field (or method with no-void return) annotated with @Key if your object has a natural unique key
- a Long field annotated with @AutoKey if you don't have a natural key - key will be generated

`class Book {`
  `@Key private String isbn;`

  `private String title;`
  `private int year;`
  `. . .`
`}`

class Author {
  @AutoKey private Long key;

  private String firstName;
  private String lastName;
}

`

Now, define node relations. 

Author has one-to-many relation to books:
`
BiMultiLinkDef<Author, Book> authorBooks =  BiMultiLinkDef.of(Author.class, Books.class);

// create and store a book
Book book = new Book();
book.setTitle...

IVelvet velvet = ... 
velvet.put(book);

// create an author and store it
Author author = new Author();
author.setName...
velvet.put(author);

// now, connect book with author
authorBooks.connect(velvet, author, book);

// get author's books:
Collection<Book> books = authorBooks.links(velvet, author);
`




Data is stored as Nodes connected with Edges

A node is identified by a kind and a key. Keys are unique within a kind.

Node is a Java object. Nodes of the same kind should be of the same class. 
(It's not necessary for nodes of different kinds to be of different Java classes, but it's recommended):



Nodes can be connected with directed edges. Edges have edge kinds. Edges of a specific kind should only connect nodes of fixed kinds: 
say, edge names 'authorof' should only connect 'book' with 'author'.


VelvetDB has a layered API

Layer Zero

