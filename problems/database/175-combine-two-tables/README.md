# 175 - Combine Two Tables

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Easy](https://img.shields.io/badge/Difficulty-Easy-00B8A3?style=for-the-badge)
![Database](https://img.shields.io/badge/Category-Database-4B8BBE?style=for-the-badge)

## Enunciado

A tabela `Person` registra o nome (`firstName`) e o sobrenome (`lastName`) de cada pessoa. A tabela `Address` armazena a cidade (`city`) e o estado (`state`) de cada endereço. O campo `personId` identifica a pessoa nas duas tabelas.

Retorne o nome, o sobrenome, a cidade e o estado de **todas as pessoas cadastradas em `Person`**. Se uma pessoa não tiver endereço cadastrado em `Address`, exiba `NULL` nas colunas `city` e `state`. O resultado pode estar em qualquer ordem.

[Ver o enunciado completo no LeetCode](https://leetcode.com/problems/combine-two-tables/)

## Soluções

### **Solução 1**

```sql
SELECT 
    p.firstName,
    p.lastName,
    a.city,
    a.state
FROM Person p
LEFT JOIN Address a ON a.personId = p.personId
```
A utilização do LEFT JOIN permite retornar todos os registros da tabela Person, mesmo aqueles que não possuem correspondência na tabela Address.

A cláusula ON define explicitamente a condição de relacionamento entre as tabelas por meio da coluna personId.

### **Solução 2**

```sql
SELECT 
    p.firstName,
    p.lastName,
    a.city,
    a.state
FROM Person p
LEFT JOIN Address a USING (personId)
```
Uma outra forma de resolver o problema é substituindo a cláusula ON por USING, já que a coluna personId possui a mesma nomenclatura em ambas as tabelas.