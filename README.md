# SQL Homework Assignment

## Задание 1
**Цель:** Получить информацию о магазине с более чем 300 покупателями.

### SQL Запрос:
```sql
SELECT 
    s.store_id AS "ID магазина",
    CONCAT(st.last_name, ' ', st.first_name) AS "Сотрудник",
    c.city AS "Город",
    COUNT(cu.customer_id) AS "Количество клиентов"
FROM store s
JOIN staff st ON s.manager_staff_id = st.staff_id
JOIN address a ON s.address_id = a.address_id
JOIN city c ON a.city_id = c.city_id
JOIN customer cu ON s.store_id = cu.store_id
GROUP BY s.store_id, st.last_name, st.first_name, c.city
HAVING COUNT(cu.customer_id) > 300;
```

### Результат:
![Задание 1](task-1.png)

---

## Задание 2
**Цель:** Получить количество фильмов с продолжительностью выше средней.

### SQL Запрос:
```sql
SELECT 
    COUNT(*) AS "Количество фильмов с продолжительностью выше средней"
FROM film
WHERE length > (SELECT AVG(length) FROM film);
```

### Результат:
![Задание 2](task-2.png)

---

## Задание 3
**Цель:** Найти месяц с наибольшей суммой платежей и количество аренд.

### SQL Запрос:
```sql
SELECT 
    DATE_FORMAT(payment_date, '%Y-%m') AS "Месяц",
    SUM(amount) AS "Общая сумма платежей",
    COUNT(*) AS "Количество аренд",
    ROUND(SUM(amount) / COUNT(*), 2) AS "Средний чек"
FROM payment
GROUP BY DATE_FORMAT(payment_date, '%Y-%m')
ORDER BY SUM(amount) DESC
LIMIT 1;
```

### Результат:
![Задание 3](task-3.png)

---

## Установка и настройка
- **СУБД:** MySQL 8.0.44
- **База данных:** Sakila
- **ОС:** Ubuntu 24.04 в Oracle VirtualBox
