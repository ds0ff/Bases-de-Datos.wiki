### 31.
```sql
SELECT * FROM ClientePLSQL; 
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/688778f5-4070-4d55-bfa9-5bd1776291a8' width='900'>

<br>
<br>

Muestra la tabla completa "clienteplsql"
***

### 32.
```sql
SELECT * FROM AutoPLSQL; 
```

<br>
<br>

***

### 33. 
```sql
SELECT * FROM AlquilerPLSQL; 
```

<br>
<br>

***

### 34.
```sql
SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente; 
```

<br>
<br>

***

### 35.
```sql
SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto; 
```

<br>
<br>

***

### 36.
```sql
SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1; 
```

<br>
<br>

***

### 37.
```sql
SELECT * FROM AlquilerPLSQL WHERE id_auto = 1; 
```

<br>
<br>

***

### 38.
```sql
SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1; 
```

<br>
<br>

***

### 39.
```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27'; 
```

<br>
<br>

***

### 40.
```sql
SELECT COUNT(*) FROM AlquilerPLSQL;
```

<br>
<br>

***

### 41.
```sql
SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente 
JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';
```

<br>
<br>

***

### 42. 
```sql
SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto 
WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';
```

<br>
<br>

***

### 43. 
```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;
```

<br>
<br>

***

### 44. 
```sql
SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a 
ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;
```
<br>
<br>

***

### 45. 
```sql
SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al 
ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;
```

<br>
<br>

***

### 46. 
```sql
SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al 
ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;
```

<br>
<br>

***

### 47. 
```sql
SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL 
GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;
```

***

### 48. 
```sql
SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL 
GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;
```
***

### 49. 
```sql
SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;
```
***

### 50. 
```sql
SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;
```
