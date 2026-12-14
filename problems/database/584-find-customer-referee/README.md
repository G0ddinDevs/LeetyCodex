# 584 - Find Customer Referee

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Easy](https://img.shields.io/badge/Difficulty-Easy-00B8A3?style=for-the-badge)
![Database](https://img.shields.io/badge/Category-Database-4B8BBE?style=for-the-badge)

## Enunciado

A tabela `Customer` contém o identificador (`id`), o nome (`name`) e o identificador de quem indicou cada cliente (`referee_id`).

Retorne os nomes dos clientes que **não foram indicados pelo cliente de `id = 2`**, incluindo aqueles que não foram indicados por ninguém (`referee_id` igual a `NULL`). O resultado pode estar em qualquer ordem.

[Ver o enunciado completo no LeetCode](https://leetcode.com/problems/find-customer-referee/)

## Solução

```sql
SELECT name FROM Customer
WHERE referee_id IS NULL
OR referee_id != 2;
```
