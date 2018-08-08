# Purpose

Provide an HTTP REST API to an sqlite database file.

# Terminology

Mostly taken from [here](https://hackernoon.com/restful-api-designing-guidelines-the-best-practices-60e1d954e7c9)

- **Resource** is an object or representation of something, which has some associated data with it and there can be set of methods to operate on it. E.g. Animals, schools and employees are resources and delete, add, update are the operations to be performed on these resources.
- **Collections** are set of resources, e.g Companies is the collection of Company resource.

# Sample API

## GET - Request data for a collection/resource

- Idempotent: yes
- Side-effects: no

- `GET /companies` should return a list of all companies.
- `GET /companies/3` should return the data for the company 3.
- `GET /companies/3/employee` should return the data for all employees from company 3. This assumes that the `companies` table has a foreign key to the `employees` table.

## POST - Create a new resource

- Idempotent: no
- Side-effects: yes

- `POST /companies` should create a new company.
- `POST /companies/3/employee` should create a new employee of company 3.

## PUT - Update a resource

- Idempotent: yes
- Side-effects: yes

- `PUT /companies/3` should update the company 3.
- `PUT /companies/3/employees/john` should update the employee john of company 3.

## DELETE - Delete a resource

- Idempotent: no
- Side-effects: yes

- `DELETE /companies` should delete all companies.
- `DELETE /companies/3` should delete company 3.
- `DELETE /companies/3/employees` should delete all employees of company 3.
- `DELETE /companies/3/employees/john` should delete employee john of company 3.

# Random Ideas

- Which [dot commands](https://www.sqlite.org/cli.html#special_commands_to_sqlite3_dot_commands_) should be supported?
- Which is going to be the implementation language?
- We will have to provide an interface to the tables created with the [create table](https://www.sqlite.org/lang_createtable.html) command. However, there are a lot of cases to be discussed (e.g. constraints, uniqueness, foreign keys, etc).
- Each table is going to be a RESTful collection.
- Foreign keys in the URL will be supported, as shown in the API above.