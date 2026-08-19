# SQL Learning Notes — Practical Notes and Examples
This repository collects notes on the main SQL commands used in relational databases. Its purpose is to serve as study material and a quick reference, with concepts, practical examples, and expected results.

The content is organized as:
- Concept
- SQL example
- Expected result

## Database used in examples

### customers

| id | name   | city     |
|----|--------|----------|
| 1  | Ana    | Mineiros |
| 2  | Pedro  | Goiânia  |
| 3  | Carlos | Mineiros |

### products

| id | name     | price | stock | category_id |
|----|----------|-------|-------|-------------|
| 1  | Notebook | 3500  | 5     | 1 |
| 2  | Mouse    | 80    | 30    | 1 |
| 3  | Teclado  | 150   | 20    | 1 |

### categories

| id | name |
|----|------|
| 1 | Electronics |
| 2 | Office |

## SELECT

### Concept
The SELECT statement is used to query data from a table, returning all columns or only specific ones.

### Example
```sql
SELECT * FROM products;
```
### Result

| id | name     | price | stock | category_id |
| -- | -------- | ----- | ----- | ----------- |
| 1  | Notebook | 3500  | 5     | 1           |
| 2  | Mouse    | 80    | 30    | 1           |
| 3  | Teclado  | 150   | 20    | 1           |

### Example

```sql
SELECT name, price FROM products;
```

### Result

| name     | price |
| -------- | ----- |
| Notebook | 3500  |
| Mouse    | 80    |
| Teclado  | 150   |

## WHERE

### Concept

The WHERE clause is used to filter rows based on a condition.

### Example

```sql
SELECT * FROM products
WHERE price > 100;
```

### Result

| id | name     | price | stock | category_id |
| -- | -------- | ----- | ----- | ----------- |
| 1  | Notebook | 3500  | 5     | 1           |
| 3  | Teclado  | 150   | 20    | 1           |

## AND / OR

### Concept

The AND and OR operators allow combining multiple conditions.

AND returns rows when all conditions are true.
OR returns rows when at least one condition is true.

### Example

```sql
SELECT * FROM products
WHERE price > 100 AND stock > 10;
```

### Result

| id | name    | price | stock | category_id |
| -- | ------- | ----- | ----- | ----------- |
| 3  | Teclado | 150   | 20    | 1           |

### Example

```sql
SELECT * FROM products
WHERE price > 100 OR stock > 25;
```

### Result

| id | name     | price | stock | category_id |
| -- | -------- | ----- | ----- | ----------- |
| 1  | Notebook | 3500  | 5     | 1           |
| 2  | Mouse    | 80    | 30    | 1           |
| 3  | Teclado  | 150   | 20    | 1           |

## LIKE

### Concept

The LIKE operator allows pattern matching on text fields.

% represents multiple characters
_ represents a single character

### Example

```sql
SELECT * FROM customers
WHERE name LIKE 'P%';
```

### Result

| id | name  | city    |
| -- | ----- | ------- |
| 2  | Pedro | Goiânia |

## BETWEEN

### Concept

BETWEEN filters values within a range.

### Example

```sql
SELECT * FROM products
WHERE price BETWEEN 100 AND 2000;
```

### Result

| id | name    | price | stock | category_id |
| -- | ------- | ----- | ----- | ----------- |
| 3  | Teclado | 150   | 20    | 1           |

## IN

### Concept

The IN operator filters multiple values.

### Example

```sql
SELECT * FROM customers
WHERE city IN ('Mineiros', 'Goiânia');
```

### Result

| id | name   | city     |
| -- | ------ | -------- |
| 1  | Ana    | Mineiros |
| 2  | Pedro  | Goiânia  |
| 3  | Carlos | Mineiros |

## ORDER BY

### Concept

ORDER BY sorts results ascending or descending.

### Example

```sql
SELECT * FROM products
ORDER BY price DESC;
```

### Result

| id | name     | price | stock | category_id |
| -- | -------- | ----- | ----- | ----------- |
| 1  | Notebook | 3500  | 5     | 1           |
| 3  | Teclado  | 150   | 20    | 1           |
| 2  | Mouse    | 80    | 30    | 1           |

## LIMIT

### Concept

LIMIT restricts the number of rows returned.

### Example

```sql
SELECT * FROM products
LIMIT 2;
```

### Result

| id | name     | price | stock | category_id |
| -- | -------- | ----- | ----- | ----------- |
| 1  | Notebook | 3500  | 5     | 1           |
| 2  | Mouse    | 80    | 30    | 1           |

## COUNT

### Concept

COUNT returns the number of rows.

### Example

```sql
SELECT COUNT(*) FROM products;
```

### Result

```
3
```

## AVG

### Concept

AVG calculates the average of values.

### Example

```sql
SELECT AVG(price) FROM products;
```

### Result

```
1243.33
```

## SUM

### Concept

SUM performs the sum of values.

### Example

```sql
SELECT SUM(stock) FROM products;
```

### Result

```
55
```

## GROUP BY

### Concept

GROUP BY groups rows for use with aggregate functions.

### Example

```sql
SELECT category_id, COUNT(*)
FROM products
GROUP BY category_id;
```

### Result

| category_id | count |
| ----------- | ----- |
| 1           | 3     |

## Alias (AS)

### Concept

AS allows renaming columns or tables.

### Example

```sql
SELECT name AS product_name, price AS product_price
FROM products;
```

### Result

| product_name | product_price |
| ------------ | ------------- |
| Notebook     | 3500          |
| Mouse        | 80            |
| Teclado      | 150           |

## Subquery

### Concept

A subquery is a query inside another query.

### Example

```sql
SELECT *
FROM products
WHERE price > (
SELECT AVG(price) FROM products
);
```

### Result

| id | name     | price | stock | category_id |
| -- | -------- | ----- | ----- | ----------- |
| 1  | Notebook | 3500  | 5     | 1           |

## INNER JOIN

### Concept

INNER JOIN returns only rows with matches between tables.

### Example

```sql
SELECT products.name, categories.name
FROM products
INNER JOIN categories
ON categories.id = products.category_id;
```

### Result

| name     | name        |
| -------- | ----------- |
| Notebook | Electronics |
| Mouse    | Electronics |
| Teclado  | Electronics |

## LEFT JOIN

### Concept

LEFT JOIN returns all rows from the left table.

### Example

```sql
SELECT products.name, categories.name
FROM products
LEFT JOIN categories
ON categories.id = products.category_id;
```

## INSERT

### Concept

INSERT adds new rows.

### Example

```sql
INSERT INTO customers (name, city)
VALUES ('João', 'Mineiros');
```

### Result

A new row is inserted into the customers table.

## UPDATE

### Concept

UPDATE modifies existing rows.

### Example

```sql
UPDATE products
SET price = 100
WHERE id = 2;
```

### Result

Product updated.

## DELETE

### Concept

DELETE removes rows.

### Example

```sql
DELETE FROM products
WHERE id = 3;
```

### Result

Row deleted.

## Best practices

* Avoid SELECT *
* Always use WHERE in UPDATE
* Always use WHERE in DELETE
* Use aliases to improve readability
* Prefer JOIN over subqueries when possible
* Standardize column names
* Use ORDER BY when necessary

## Conclusion

This repository covers the main SQL commands used in relational databases, including queries, filters, sorting, aggregations, subqueries, and data manipulation. The examples demonstrate practical usage of each command and serve as study material and a quick reference for application development using SQL.
