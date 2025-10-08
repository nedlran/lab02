# Лабораторна робота №2

**Тема:** Створення складних SQL-запитів\
**База даних:** `lab01-technomart` (Supabase, schema `public`)\
**Рівень:** 1\
**Виконала:** студентка Старикова Юлія

------------------------------------------------------------------------

## 🎯 Мета роботи

Набути практичних навичок створення складних SQL-запитів із
використанням: - з'єднань таблиць (`JOIN`) - агрегатних функцій (`SUM`,
`AVG`, `COUNT`) - групування (`GROUP BY`, `HAVING`) - підзапитів (`IN`,
`EXISTS`)

------------------------------------------------------------------------

## 1️ INNER JOIN -- товари, категорії, постачальники

``` sql
SELECT p.product_id,
       p.product_name,
       c.category_name,
       s.company_name AS supplier,
       p.unit_price
FROM products p
JOIN categories c ON p.category_id = c.category_id
JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY c.category_name, p.product_name;
```

**Результат:** отримано повний перелік товарів із назвами категорій та
постачальників.\
![Скріншот 1](screenshots/1.png)


------------------------------------------------------------------------

## 2️ LEFT JOIN -- клієнти та кількість їх замовлень

``` sql
SELECT c.customer_id,
       c.contact_name,
       r.region_name,
       COUNT(o.order_id) AS order_count,
       COALESCE(SUM(o.freight), 0) AS total_freight
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN regions r ON c.region_id = r.region_id
GROUP BY c.customer_id, c.contact_name, r.region_name
ORDER BY order_count DESC;
```

**Результат:** усі клієнти, навіть без замовлень.\
![Скріншот 2](screenshots/2.png)

------------------------------------------------------------------------

## 3️ Багатотабличне з'єднання -- деталі замовлень

``` sql
SELECT o.order_id,
       o.order_date,
       cu.contact_name,
       p.product_name,
       c.category_name,
       s.company_name AS supplier,
       oi.quantity,
       oi.unit_price,
       (oi.quantity * oi.unit_price * (1 - COALESCE(oi.discount,0))) AS line_total
FROM orders o
JOIN customers cu ON o.customer_id = cu.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
JOIN categories c ON p.category_id = c.category_id
JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY o.order_date DESC
LIMIT 100;
```

**Результат:** повна інформація по замовленнях.\
![Скріншот 3](screenshots/3.png)

------------------------------------------------------------------------

## 4️ Агрегація -- товари за категоріями

``` sql
SELECT c.category_name,
       COUNT(p.product_id) AS product_count,
       ROUND(AVG(p.unit_price)::numeric, 2) AS avg_price
FROM categories c
LEFT JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_name
ORDER BY product_count DESC;
```

**Результат:** кількість і середня ціна товарів по категоріях.\
![Скріншот 4](screenshots/4.png)

------------------------------------------------------------------------

## 5️ Агрегація з HAVING -- доходи по регіонах

``` sql
SELECT r.region_name,
       SUM(oi.quantity * oi.unit_price * (1 - COALESCE(oi.discount,0))) AS total_revenue,
       COUNT(DISTINCT o.order_id) AS orders_count
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN customers cu ON o.customer_id = cu.customer_id
LEFT JOIN regions r ON cu.region_id = r.region_id
GROUP BY r.region_name
HAVING SUM(oi.quantity * oi.unit_price) > 10000
ORDER BY total_revenue DESC;
```

**Результат:** регіони з доходом понад 10 000.\
![Скріншот 5](screenshots/5.png)

------------------------------------------------------------------------

## 6️ Підзапит у WHERE -- клієнти з замовленнями 2024 року

``` sql
SELECT customer_id, contact_name
FROM customers
WHERE customer_id IN (
    SELECT DISTINCT customer_id
    FROM orders
    WHERE EXTRACT(YEAR FROM order_date) = 2024
);
```

**Результат:** клієнти, які робили замовлення у 2024.\
![Скріншот 6](screenshots/6.png)

------------------------------------------------------------------------

## 7️ Підзапит у SELECT -- загальний продаж товару

``` sql
SELECT p.product_id,
       p.product_name,
       COALESCE((
           SELECT SUM(oi.quantity * oi.unit_price * (1 - COALESCE(oi.discount,0)))
           FROM order_items oi
           WHERE oi.product_id = p.product_id
       ), 0) AS total_sales
FROM products p
ORDER BY total_sales DESC;
```

**Результат:** сума продажів по кожному товару.\
![Скріншот 7](screenshots/7.png)

------------------------------------------------------------------------

## ✅ Висновки

-   Освоєно всі типи JOIN (INNER, LEFT, MULTIPLE).\
-   Використано агрегати, `GROUP BY`, `HAVING`.\
-   Застосовано підзапити в `WHERE` та `SELECT`.\
-   Дані успішно отримані та протестовані у Supabase.

------------------------------------------------------------------------
