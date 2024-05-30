Welcome to the School_Zoo_DBS wiki!
Goals
1. Conceptual Model 

Objective: Create a relational conceptual model using ER Dia.
Deliverables:
An archive containing:
cp0-krm.xml: The XML document of the conceptual model.
cp0-krm.pdf: A PDF document containing an image and a brief description of the model along with technical justifications.
Requirements:
Include 5-10 entity types without artificial identifiers.
The model must include:
Simple, structured, and multi-valued attributes.
1:1, 1
, and N
relationships with appropriate cardinalities.
Recursive or reflexive relationships.
Inheritance.
Weak entity types.
Relevant identifiers including composite and multiple identifiers for at least one entity type.

2. Relational Model 

Objective: Transform the conceptual model into a relational model.
Deliverables:
An archive containing:
cp1-krm.png: An image of the (possibly revised) conceptual model.
cp1-krm.xml: The conceptual model in XML format.
cp1-krm.html: The relational model in HTML format.
Requirements:
Enhance the conceptual model with new entities/relationships if necessary.
Use textual notation for tables including foreign keys.
Do not consider NULL values.

3. SQL - Database Creation and Data Queries 

Objective: Convert the relational model into an ER model and generate SQL queries to create and query the database.
Deliverables:
A PDF document containing:
An ER model and relational model diagram.
SQL queries for database creation with integrity constraints.
SQL queries for data retrieval including joins, conditions, aggregation, sorting, paging, set operations, and nested SELECTs.
Requirements:
Create all tables in the student database on slon.felk.cvut.cz.
Ensure all SQL queries are executable on the specified server.
Populate tables with relevant data, including a key table with approximately 32k operational data entries.
Avoid using ALTER TABLE for adding integrity constraints.

4. Advanced Database Technologies 

Objective: Extend the database with advanced technologies.
Deliverables:
A PDF document with a brief commentary and necessary SQL queries.
Demonstrations:
Transaction call and query set with appropriate isolation levels and conflict explanation.
Creation and usage of a view.
Creation and usage of a trigger.
Creation and usage of an index with an analysis of its benefits.

5. JPA Application Foundation 

Objective: Develop a basic Java application using JPA based on the database from CP-3.
Deliverables:
Data model corresponding to the entire database including many-to-many relationships and inheritance.
DAO layer for low-level data access with parameterized queries.
Service layer calling the DAO layer with 5 use cases focusing on write operations and covering transactions from CP-4.

