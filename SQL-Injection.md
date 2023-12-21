### Where do SQL injection vulnerabilities usually occur?

SQL injection vulnerabilities can occur at any location within the query and within different query types. 

However, most of them occur within the `WHERE` clause of a `SELECT` query. Consider the example below.

Default URL:
```
https://insecure-website.com/products?category=Gifts
```
Default back-end SQL query:
```
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```
Tampered URL:
```
https://insecure-website.com/products?category=Gifts'--
```
Tampered back-end SQL query:
```
SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
```
Tampered URL:
```
https://insecure-website.com/products?category=Gifts'+OR+1=1--
```
Tampered back-end SQL query:
```
SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1
```
#### Some other common locations where SQL injection arises are:

- In `UPDATE` statements, within the updated values or the `WHERE` clause.
- In `INSERT` statements, within the inserted values.
- In `SELECT` statements, within the table or column name.
- In `SELECT` statements, within the ORDER BY clause.