Persistence is the key element of the most of software projects, their performance, reliability and code complexity strongly depends on the choice of the persistence framework.

Primary goal of velvetdb is to provide natual Java API for data persistence without needs for boilerplate code. Approach that velvetdb offers is based on the following fundamental principles:
 
1. Relationship is not of a part of entity. An author does not embed a list of his books, author.getBooks() is wrong.
2. Boilerplate code is evil.

Well, velvetdb does break it's own principles. You still can't use any class as an entity: velvetdb entity class needs a no-arg constructor and a key field or a key returning method. Also, velvet offers (handy yet optional) annotations. However we strive to keep limitations as minimal as possible.

velveldb's data model principles:

1. Entity is a POJO. Entity is a unit of persistence. Your can't save or retrieve a sinlge field and part of an entity, you have to save or load a whole entity.
2. Every entity knows it's unique key (key is unique among entities of the same kind - same Java class).
3. Entities can be connected by links forming relationships.
4. Range queries are available using entity keys (primary indexes) or other comparable entity fields (secondary indexes)

In Java world data to be persisted should naturally be represented by POJOs. No property maps, no columns, Java class is a King. Moreover, the class content and structure should never be dictated by persistence framework (and generating Java classes is a crime). Ultimately, we'd want to let any Java class to be stored as an entity, however velvetdb still implies some limitations.

The need to provide a key as a part of entity may look like a strong limitation of the above principle.