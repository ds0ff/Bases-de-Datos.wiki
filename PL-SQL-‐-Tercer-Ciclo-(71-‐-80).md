### 71.
```sql
CREATE VIEW vista_clientes_alquilados_sucursal AS SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c 
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal 
WHERE s.nombre = 'Sucursal Central';
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/9bb1a5e7-69b6-4c50-8bc8-ca240507a38d' width='800'>

<br>
<br>

Retorna error porque la tabla "alquilerplsql" no tiene la columna _id_sucursal_, por lo que no se puede hacer esa unión con la tabla "sucursalplsql"; sin embargo, la tabla "reservaplsql" sí, por lo que primero se debe hacer una unión entre las tablas "alquilerplsql" y "reservaplsql" a través de _id_reserva_, y luego hacer la unión entre "reservaplsql" y "sucursalplsql" a través de _id_sucursal_.

```sql
CREATE VIEW vista_clientes_alquilados_sucursal AS SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c 
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN ReservaPLSQL r ON r.id_reserva = a.id_reserva 
JOIN SucursalPLSQL s ON r.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central'; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/963623ea-5cbe-4b65-bd97-b6095d8a126f' width='800'>

<br>
<br>

Ahora, retorna otro error porque la tabla "alquilerplsql" no tiene ni la marca ni el modelo de los autos, pero la tabla "autoplsql" sí, por lo que se debe hacer una unión entre estas dos desde _id_auto_.

```sql
CREATE VIEW vista_clientes_alquilados_sucursal AS SELECT c.nombre, a.marca, a.modelo 
FROM ClientePLSQL c JOIN AlquilerPLSQL al JOIN AutoPLSQL a ON al.id_auto = a.id_auto 
ON c.id_cliente = al.id_cliente JOIN ReservaPLSQL r ON r.id_reserva = al.id_reserva 
JOIN SucursalPLSQL s ON r.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';

-- LLamándola:
SELECT * FROM vista_clientes_alquilados_sucursal;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/7f640915-06dd-4a21-ab91-731d6fd978b9' width='400'>

<br>
<br>

Muestra el nombre de los clientes y la marca y el modelo de los autos que hayan alquilado en la sucursal "Sucursal Central".
***

### 72. 
```sql
CREATE VIEW vista_autos_alquilados_cliente_fecha AS SELECT a.marca, a.modelo FROM AutoPLSQL a 
JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27'; 
```

```sql
-- Modificación porque la vista ya existe
CREATE OR REPLACE VIEW vista_autos_alquilados_cliente_fecha AS SELECT a.marca, a.modelo 
FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = 1 
AND al.fecha_inicio = TO_DATE('2023-09-27','YYYY-MM-DD'); 
                      -- Se especificó el formato de la fecha 
                      -- para que funcione correctamente

-- Llamándola:
SELECT * FROM vista_autos_alquilados_cliente_fecha;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/ce55938f-5de0-4f4c-8c72-5725d2a514a3' width='400'>

<br>
<br>

Muestra la marca y el modelo de los autos que fueron alquilados el 27 de septiembre de 2023 (27/09/2023) por el cliente con id 1.
***

### 73.
```sql
CREATE VIEW vista_alquileres_mas_7dias AS SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7; 
```

```sql
-- Modificación porque la vista ya existe
CREATE OR REPLACE VIEW vista_alquileres_mas_7dias AS 
SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7; 

-- Llamándola:
SELECT * FROM vista_alquileres_mas_7dias;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/685bdb07-d406-4db6-927b-efb1f62895e8' width='500'>

<br>
<br>

Muestra todos los detalles de los alquileres que duraron menos de una semana (7 días).
***

### 74.
```sql
CREATE VIEW vista_clientes_mas_alquileres AS SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c 
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC; 
```

```sql
-- Modificación porque la vista ya existe 
CREATE OR REPLACE VIEW vista_clientes_mas_alquileres AS 
SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c 
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre 
ORDER BY numero_alquileres DESC;

-- Llamándola:
SELECT * FROM vista_clientes_mas_alquileres;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/111c0d2c-3613-4468-880a-1394e7dd3eed' width='300'>

<br>
<br>

Muestra el nombre y la cantidad de alquileres de los clientes, organizado desde el que más hasta el que menos alquileres han hecho.
***

### 75. 
```sql
CREATE VIEW vista_autos_mas_alquileres AS 
SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a 
JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo 
ORDER BY numero_alquileres DESC; 
```

```sql
-- Modificación porque la vista ya existe
CREATE OR REPLACE VIEW vista_autos_mas_alquileres AS 
SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a 
JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo 
ORDER BY numero_alquileres DESC; 

-- Llamándola:
SELECT * FROM vista_autos_mas_alquileres;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/8737143b-f210-4a6e-8a63-665af3412c40' width='300'>

<br>
<br>

Muestra la marca, el modelo y la cantidad de alquileres de los autos, organizado desde el mayor hasta el menor número de alquileres.
***

### 76.
```sql
CREATE VIEW vista_sucursales_mas_alquileres AS SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s 
JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC; 
```

```sql
-- Modificación porque la vista ya existe
CREATE OR REPLACE VIEW vista_sucursales_mas_alquileres AS 
SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s 
JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal 
GROUP BY s.nombre ORDER BY numero_alquileres DESC; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/c17cd1d8-73a7-40de-bc62-1c141c2ca0d8' width='800'>

<br>
<br>

Retorna error porque la tabla "alquilerplsql" no tiene la columna _id_sucursal_, por lo que no se puede hacer esa unión con la tabla "sucursalplsql"; sin embargo, la tabla "reservaplsql" sí, por lo que primero se debe hacer una unión entre las tablas "alquilerplsql" y "reservaplsql" a través de _id_reserva_, y luego hacer la unión entre "reservaplsql" y "sucursalplsql" a través de _id_sucursal_.

```sql
CREATE OR REPLACE VIEW vista_sucursales_mas_alquileres AS SELECT s.nombre, COUNT(*) AS numero_alquileres 
FROM SucursalPLSQL s JOIN ReservaPLSQL r ON r.id_sucursal = s.id_sucursal JOIN AlquilerPLSQL al 
ON r.id_reserva = al.id_reserva GROUP BY s.nombre ORDER BY numero_alquileres DESC; 

-- Llamándola:
SELECT * FROM vista_sucursales_mas_alquileres;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/f0c670f0-6603-4e07-b16a-4b9922d142b2' width='300'>

<br>
<br>

Muestra el nombre y la cantidad de alquileres de las sucursales, organizado de mayor a menor número.
***

### 77.
```sql
CREATE VIEW vista_meses_mas_alquileres AS 
SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL 
GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC; 
```

```sql
-- Modificación porque la vista ya existe
CREATE OR REPLACE VIEW vista_meses_mas_alquileres AS 
SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL 
GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC; 

-- Llamándola:
SELECT * FROM vista_meses_mas_alquileres;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/8dfb11b6-dfca-4d51-a6e1-6f058405eb46' width='300'>

<br>
<br>

Muestra la cantidad de alquileres hechos por mes, del mayor al menor.
***

### 78.
```sql
CREATE VIEW vista_dias_semana_mas_alquileres AS 
SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres 
FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC; 
```

```sql
CREATE OR REPLACE VIEW vista_dias_semana_mas_alquileres AS 
SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres 
FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/f7693ebd-5e68-4c86-87bd-b7b6486d1928' width='800'>

<br>
<br>

Retorna un error en el que falta un paréntesis, pero a lo que en realidad se refiere a que en ```EXTRACT(DAYOFWEEK FROM fecha_inicio)```, por lo que, al investigar, se encontró que DAYOFWEEK no existe en SQL Oracle. Por ello, se tiene este comando ```TO_CHAR(fecha_inicio, 'Day')```.

```sql
CREATE OR REPLACE VIEW vista_dias_semana_mas_alquileres AS 
SELECT TO_CHAR(fecha_inicio, 'Day') AS dia_semana, COUNT(*) AS numero_alquileres 
FROM AlquilerPLSQL GROUP BY TO_CHAR(fecha_inicio, 'Day') ORDER BY numero_alquileres DESC; 

--Llamándola:
SELECT * FROM vista_dias_semana_mas_alquileres;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/77c4b92b-507b-4314-a860-1429fe827c5f' width='300'>

<br>
<br>

Muestra la cantidad de alquileres hechos por día de la semana, de mayor a menor número de alquileres.
***

### 79. 
```sql
CREATE VIEW vista_alquileres_mas_caros AS SELECT * FROM AlquilerPLSQL ORDER BY precio DESC; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/10b6fb89-1aae-4d25-a812-398e887b1d81' width='800'>

<br>
<br>

Retorna error porque en la tabla "alquilerplsql" no existe la columna _precio_, ni en ninguna otra tabla.

Si sí existiera, mostraría todos los detalles de los alquileres ordenados de mayor a menor precio.
***

### 80.
```sql
CREATE VIEW vista_alquileres_mas_baratos AS SELECT * FROM AlquilerPLSQL ORDER BY precio ASC;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/e0ce022a-3cd1-4914-8d82-648436d15ab3' width='800'>

<br>
<br>

Retorna error porque en la tabla "alquilerplsql" no existe la columna _precio_, ni en ninguna otra tabla.

Si sí existiera, mostraría todos los detalles de los alquileres ordenados de menor a mayor precio.
***
