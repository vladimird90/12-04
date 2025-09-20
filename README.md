# Домашнее задание к занятию «SQL. Часть 2» - Дьяков Владимир

### Задание 1

Одним запросом получите информацию о магазине, в котором обслуживается более 300 покупателей, и выведите в результат следующую информацию: 
- фамилия и имя сотрудника из этого магазина;
- город нахождения магазина;
- количество пользователей, закреплённых в этом магазине.

**Решение:**

```sql
SELECT s2.first_name, s2. last_name, c.city, COUNT(c2.customer_id)  
FROM store s
JOIN staff s2 ON s.store_id = s2.store_id
JOIN address a ON s.address_id = a.address_id
JOIN city c ON a.city_id = c.city_id
JOIN customer c2 ON s.store_id = c2.store_id
GROUP BY s2.staff_id, c.city_id
HAVING COUNT(c2.customer_id) > 300;
```

---

### Задание 2

Получите количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.

**Решение:**

```sql
SELECT COUNT(*)
FROM film
WHERE `length` > (
	SELECT AVG(`length`)
	FROM film
);
```

---

### Задание 3

Получите информацию, за какой месяц была получена наибольшая сумма платежей, и добавьте информацию по количеству аренд за этот месяц.

**Решение:**

```sql
SELECT SUM(p.amount), DATE_FORMAT(p.payment_date, '%M %Y'), COUNT(r.rental_id)
FROM payment p
JOIN rental r ON p.rental_id = r.rental_id 
GROUP BY DATE_FORMAT(p.payment_date, '%M %Y')
ORDER BY SUM(p.amount) DESC
LIMIT 1;
```

---

### Задание 4*

Посчитайте количество продаж, выполненных каждым продавцом. Добавьте вычисляемую колонку «Премия». Если количество продаж превышает 8000, то значение в колонке будет «Да», иначе должно быть значение «Нет».

**Решение:**

```sql
SELECT s.first_name, s.last_name, COUNT(*),
	CASE
		WHEN count(*) > 8000 THEN 'Yes'
		ELSE 'No'
	END AS bonus
FROM payment p
JOIN staff s ON p.staff_id = s.staff_id
GROUP BY s.staff_id;
```

---

### Задание 5*

Найдите фильмы, которые ни разу не брали в аренду.

**Решение:**

```sql
SELECT f.title
FROM rental r
RIGHT JOIN inventory i ON r.inventory_id  = i.inventory_id
RIGHT JOIN film f ON i.film_id = f.film_id
WHERE r.rental_id IS NULL;
```