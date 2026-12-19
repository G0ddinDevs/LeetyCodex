# 586 - Customer Placing the Largest Number of Orders

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Easy](https://img.shields.io/badge/Difficulty-Easy-00B8A3?style=for-the-badge)
![Database](https://img.shields.io/badge/Category-Database-4B8BBE?style=for-the-badge)

## Enunciado

Cada linha da tabela `Orders` representa um pedido. A coluna `order_number` identifica o pedido de forma única, e a coluna `customer_number` identifica o cliente que o fez.

Retorne o `customer_number` do cliente que fez **o maior número de pedidos**. Os casos de teste garantem que apenas um cliente tenha feito mais pedidos que todos os demais.

[Ver o enunciado completo no LeetCode](https://leetcode.com/problems/customer-placing-the-largest-number-of-orders/)

## Solução

```sql
SELECT customer_number FROM Orders
GROUP BY customer_number
ORDER BY COUNT(customer_number) DESC LIMIT 1
```
