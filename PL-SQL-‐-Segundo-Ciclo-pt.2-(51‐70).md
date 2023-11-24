### 51.
```sql
SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%'; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/3cc91072-6c2b-40ed-a162-6348f49e2359' width='900'>

<br>
<br>

Muestra todos los detalles de los clientes que tienen como nombre "Juan", no importa si es el primer o el segundo nombre.
***

### 52.
```sql
SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/a55b85f1-79be-4a40-9ef3-969cfdebe42a' width='400'>

<br>
<br>

Retorna un error porque no hay ninguna columna que contenga el precio de cada auto en la tabla "autoplsql" ni en nunguna otra tabla.

Ahora bien, si sí existiera, la línea de código muestra la marca, el modelo y el año de los autos que tengan un precio menor a 10000.
***

### 53.
```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/fa17d0ff-c746-439f-983f-859d9b3d66f2' width='400'>

<br>
<br>

Retorna un error porque el formato de la fecha de la columna _fecha_inicio_ es diferente a la ingresada en la consulta, por lo que al arreglarla, tiene este resultado:

```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio 
BETWEEN TO_DATE('2023-09-01','YYYY-MM-DD') 
AND TO_DATE('2023-09-30','YYYY-MM-DD'); 

```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/318df734-ab7d-4254-9e6d-91c4f7ba4e69' width='500'>

<br>
<br>

Muestra todos los detalles de la tabla "alquilerplsql" donde la fecha de inicio de los alquileres sea entre el primero de septiembre de 2023 (01/09/2023) y el 30 de septiembre de 2023 (30/09/2023), es decir, que hayan sido en el mes de septiembre del año 2023.

***

### 54.
```sql
SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a 
ON c.id_cliente = a.id_cliente WHERE c.direccion LIKE '%Bogotá%'; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/0a7efeb6-f2b4-43c7-b294-c67ba750a836' width='400'>

<br>
<br>

Retorna error porque en la tabla "alquilerplsql" no están las columnas _marca_ y _modelo_, pero la tabla "autoplsql" sí, por lo que se debe hacer otra unión para que en la consulta estén incluidas las dos tablas antes mencionadas y la tabla "clienteplsql".

```sql
SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL al  
ON c.id_cliente = al.id_cliente JOIN AutoPLSQL a ON al.id_auto = a.id_auto 
WHERE c.direccion LIKE '%Bogotá%';  
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/1bb0230c-5da5-405d-8574-1e5472e2b8d9' width='400'>

<br>
<br>

Muestra el nombre de los clientes y la marca y el modelo de los autos que haya alquilado, donde la dirección del cliente sea en Bogotá. En este caso, no hay ningún cliente que resida en Bogotá y haya alquilado uno o más autos.
***

### 55.
```sql
SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al 
ON a.id_auto = al.id_auto WHERE al.id_reserva = 1;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/9c104ca0-2eef-4ed1-acd3-1efdbdd49580' width='300'>

<br>
<br>

Muestra la marca, el modelo y el año de los autos que hayan sido alquilados y que su reserva tenga como id 1.
***

### 56.
```sql
SELECT * FROM AlquilerPLSQL WHERE id_cliente IN (1, 2, 3); 

```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/26aa3971-f9f9-4187-8972-571ff8a85544' width='600'>

<br>
<br>

Muestra todos los detalles de los alquileres hechos por los clientes con id 1, 2 y 3.
***

### 57.
```sql
SELECT * FROM AlquilerPLSQL WHERE id_auto IN (1, 2, 3); 

```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/3eaf0f0a-a9b3-4a0d-97d4-edf75dc5d876' width='600'>

<br>
<br>

Muestra todos los detalles de los alquileres de los autos con id 1, 2 y 3.
***

### 58.
```sql
SELECT * FROM AlquilerPLSQL WHERE id_sucursal IN (1, 2, 3); 

```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/c20bd646-e5ed-4f6f-8da4-27711b9ae67e' width='400'>

<br>
<br>

Retorna error porque la tabla "alquilerplsql" no tiene la columna _id_sucursal_, pero la tabla "reservaplsql" sí, por lo que se debe hacer una unión con la tabla antes mencionada.

```sql
SELECT al.* FROM AlquilerPLSQL al JOIN ReservaPLSQL r 
ON al.id_reserva = r.id_reserva WHERE r.id_sucursal IN (1, 2, 3); 

```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/61c4042d-bfcb-47f7-b900-ea96119bc15b' width='500'>

<br>
<br>

Muestra todos los detalles de la tabla "alquilerplsql" donde la sucursal donde se hizo la reserva sea con id 1, 2 y 3.
***

### 59.
```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_cliente IN (1, 2, 3); 

```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/78acc821-a257-46d6-ae06-339680cb2986' width='400'>

<br>
<br>

Retorna error porque el formato de la fecha en la consulta no coincide con el de la columna _fecha_inicio_.

```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN TO_DATE('2023-09-01','YYYY-MM-DD') 
AND TO_DATE('2023-09-30','YYYY-MM-DD') AND id_cliente IN (1, 2, 3); 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/4cab6107-cadf-4c57-b291-de799e0c88d6' width='600'>

<br>
<br>

Muestra todos los detalles de la tabla "alquilerplsql" donde la fecha de inicio de los alquileres hayan sido entre el primero de septiembre de 2023 (01/09/2023) y el 30 de septiembre de 2023 (30/09/2023), es decir, que hayan sido en el mes de septiembre del año 2023, y además los id de los clientes sean 1, 2 o 3.
***

### 60.
```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_auto IN (1, 2, 3); 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/e74d4003-36e0-4f0c-84e4-cc47715be3af' width='400'>

<br>
<br>

Retorna error porque el formato de la fecha en la consulta no coincide con el de la columna _fecha_inicio_.

```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN TO_DATE('2023-09-01','YYYY-MM-DD') 
AND TO_DATE('2023-09-30','YYYY-MM-DD') AND id_auto IN (1, 2, 3); 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/fb14ce57-7cc0-4324-b43f-69ba049d674b' width='600'>

<br>
<br>

Muestra todos los detalles de la tabla "alquilerplsql" donde la fecha de inicio de los alquileres hayan sido entre el primero de septiembre de 2023 (01/09/2023) y el 30 de septiembre de 2023 (30/09/2023), es decir, que hayan sido en el mes de septiembre del año 2023, y además los id de los autos alquilados sean 1, 2 o 3.
***

### 61.
```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_sucursal IN (1, 2, 3); 

```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/827d7f68-7c1a-4394-b846-3b4a36e7a592' width='400'>

<br>
<br>

Retorna error porque la tabla "alquilerplsql" no tiene la columna _id_sucursal_, pero la tabla "reservaplsql" sí, por lo que se debe hacer una unión con la tabla antes mencionada.

```sql
SELECT al.* FROM AlquilerPLSQL al JOIN ReservaPLSQL r ON al.id_reserva = r.id_reserva 
WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_sucursal IN (1, 2, 3); 
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/fae7fd91-07f6-45ea-8f6b-bc6ac5dcc53d' width='400'>

<br>
<br>

Ahora, retorna otro error porque el formato de la fecha en la consulta no coincide con el de la columna _fecha_inicio_.

```sql
SELECT al.* FROM AlquilerPLSQL al JOIN ReservaPLSQL r ON al.id_reserva = r.id_reserva 
WHERE fecha_inicio  BETWEEN TO_DATE('2023-09-01','YYYY-MM-DD') AND TO_DATE('2023-09-30','YYYY-MM-DD')  
AND id_sucursal IN (1, 2, 3); 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/350b1d2a-197c-47bf-831f-b060c856a720' width='600'>

<br>
<br>

Muestra todos los detalles de la tabla "alquilerplsql" donde la fecha de inicio de los alquileres hayan sido entre el primero de septiembre de 2023 (01/09/2023) y el 30 de septiembre de 2023 (30/09/2023), es decir, que hayan sido en el mes de septiembre del año 2023, y además las sucursales donde se hicieron los alquileres sean las de id 1, 2 y 3.
***

### 62.
```sql
SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a 
ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/0c81788c-63ec-46bb-a163-f0a4cc7c95ec' width='400'>

<br>
<br>

Retorna error ya que en SQL Oracle, el comando LIMIT no existe, en cambio, se utiliza ```FETCH FIRST NUM ROW ONLY```, donde NUM es el número del index de las filas que se quieren observar; en este caso, se usará el número 1.

```sql
SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c 
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre 
ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/5b8dead5-1009-48a7-b723-8c384cae520d' width='500'>

<br>
<br>

Muestra el nombre y la cantidad de alquileres que ha realizado del cliente que haya hecho la mayor cantidad de alquileres.
***

### 63.
```sql
SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al 
ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/df4cca60-8991-4d24-a879-e1451357014e' width='400'>

<br>
<br>

Retorna error ya que en SQL Oracle, el comando LIMIT no existe, en cambio, se utiliza ```FETCH FIRST NUM ROW ONLY```, donde NUM es el número del index de las filas que se quieren observar; en este caso, se usará el número 1.

```sql
SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a 
JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo 
ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/9470f9af-5710-49c5-9f6c-9251eb64717c' width='500'>

<br>
<br>

Muestra la marca, el modelo y el número de alquileres del auto que más ha sido alquilado.
***

### 64.
```sql
SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al 
ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/c957f9f7-9bca-4394-afff-49ae23cf3b04' width='400'>

<br>
<br>

Retorna error ya que en SQL Oracle, el comando LIMIT no existe, en cambio, se utiliza ```FETCH FIRST NUM ROW ONLY```, donde NUM es el número del index de las filas que se quieren observar; en este caso, se usará el número 1.

```sql
SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s 
JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre 
ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/4a5ea985-f194-4d91-a603-41276041e153' width='400'>

<br>
<br>

Ahora, retorna otro error porque la tabla "alquilerplsql" no tiene la columna _id_sucursal_, pero la tabla "reservaplsql" sí, por lo que se hará una unión a través de _id_reserva_.

```sql
SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN ReservaPLSQL r 
ON s.id_sucursal = r.id_sucursal JOIN AlquilerPLSQL al ON r.id_reserva = al.id_reserva 
GROUP BY s.nombre ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/66279c9d-7e47-4674-82fd-4250e86cfa82' width='500'>

<br>
<br>

Muestra el nombre y la cantidad de alquileres hechos de la sucursal con mayor número de alquileres hechos allí.
***

### 65.
```sql
SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL 
GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/9497df9d-23f9-45ab-a186-1e11443a5115' width='400'>

<br>
<br>

Retorna error ya que en SQL Oracle, el comando LIMIT no existe, en cambio, se utiliza ```FETCH FIRST NUM ROW ONLY```, donde NUM es el número del index de las filas que se quieren observar; en este caso, se usará el número 1.

```sql
SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL 
GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/5a377c70-eb3d-4ce5-b9e1-f9aadf34f1bf' width='500'>

<br>
<br>

Muestra el mes y la cantidad de alquileres del mes con mayor número de alquileres hechos.
***

### 66.
```sql
SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres 
FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1; 
```

<img src='' width='900'>

<br>
<br>

Retorna error porque la función DATEOFWEEK ya no funciona en Oracle SQL, por lo que se utilizará ```TO_CHAR(fecha_inicio, 'D')```.

```sql
SELECT TO_CHAR(fecha_inicio, 'D') AS dia_semana, COUNT(*) AS numero_alquileres 
FROM AlquilerPLSQL GROUP BY TO_CHAR(fecha_inicio, 'D') ORDER BY numero_alquileres DESC LIMIT 1; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/cf6c7a18-0a08-4098-8580-d622a95f1d5a' width='400'>

<br>
<br>

Ahora, retorna otro error ya que en SQL Oracle, el comando LIMIT no existe, en cambio, se utiliza ```FETCH FIRST NUM ROW ONLY```, donde NUM es el número del index de las filas que se quieren observar; en este caso, se usará el número 1.

```sql
SELECT TO_CHAR(fecha_inicio, 'D') AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL 
GROUP BY TO_CHAR(fecha_inicio, 'D') ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/d4853cef-a31f-46c5-a841-5dbfc304e501' width='500'>

<br>
<br>

Muestra el día de la semana y la cantidad de alquileres del día con mayor número de alquileres hechos. 
***

### 67.
```sql
SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/8504fa78-a365-4f51-8b64-6c090a608474' width='400'>

<br>
<br>

Retorna error ya que en SQL Oracle, el comando LIMIT no existe, en cambio, se utiliza ```FETCH FIRST NUM ROW ONLY```, donde NUM es el número del index de las filas que se quieren observar; en este caso, se usará el número 1.

```sql
SELECT * FROM AlquilerPLSQL ORDER BY precio DESC FETCH FIRST 1 ROW ONLY; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/dee70955-73bf-443c-a337-cfe55df7ebd2' width='400'>

<br>
<br>

Retorna otro error porque no hay ninguna columna que contenga el precio de cada auto en la tabla "autoplsql" ni en nunguna otra tabla.

Ahora bien, si sí existiera, la línea de código mostraría todos los detalles de la tabla "alquilersql" donde el precio del alquiler haya sido el más costoso.
***

### 68.
```sql
SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/72f4cf8b-a40a-45ea-9603-48f8d073e340' width='400'>

<br>
<br>

Retorna error ya que en SQL Oracle, el comando LIMIT no existe, en cambio, se utiliza ```FETCH FIRST NUM ROW ONLY```, donde NUM es el número del index de las filas que se quieren observar; en este caso, se usará el número 1.

```sql
SELECT * FROM AlquilerPLSQL ORDER BY precio ASC FETCH FIRST 1 ROW ONLY;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/00c88917-958e-4aa4-ab91-178d3cb11703' width='400'>

<br>
<br>

Retorna otro error porque no hay ninguna columna que contenga el precio de cada auto en la tabla "autoplsql" ni en nunguna otra tabla.

Ahora bien, si sí existiera, la línea de código mostraría todos los detalles de la tabla "alquilersql" donde el precio del alquiler haya sido el más económico.
***

### 69.
```sql
SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%' AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/1c8c31c9-738f-4435-9ad9-2a38e20c59b8' width='400'>

<br>
<br>

Retorna error porque la columna _fecha_inicio_ no se encuentra en la tabla "clienteplsql", pero sí en la tabla "alquilerplsql", por lo que se debe hacer la unión de estas dos a través del id del cliente (_id_cliente_).

```sql
SELECT c.* FROM ClientePLSQL c JOIN AlquilerPLSQL al ON c.id_cliente = al.id_cliente 
WHERE nombre LIKE '%Juan%' AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/36b83ace-9bbc-436d-88dd-c948aec3bbb0' width='400'>

<br>
<br>

Ahora, retorna otro error porque el formato de la fecha en la consulta no coincide con el de la columna _fecha_inicio_.

```sql
SELECT c.* FROM ClientePLSQL c JOIN AlquilerPLSQL al ON c.id_cliente = al.id_cliente 
WHERE nombre LIKE '%Juan%' AND fecha_inicio BETWEEN TO_DATE('2023-09-01','YYYY-MM-DD') 
AND TO_DATE('2023-09-30','YYYY-MM-DD'); 
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/ea49b6be-168d-4a38-a586-5e5b1c7e8a34' width='500'>

<br>
<br>

Muestra todos los datos de lo s clientes que se llamen Juan (sin importar si es el primer o segundo nombre) y que haya realizado alquileres entre el primero de septiembre de 2023 (01/09/2023) y el 30 de septiembre de 2023 (30/09/2023), es decir, que hayan sido en el mes de septiembre del año 2023.
***

### 70.
```sql
SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000 
AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30';
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/8750dcab-78c4-48c5-a4e8-da44cd97cdba' width='400'>

<br>
<br>

Retorna error porque la tabla "autoplsql" no tiene la columna _fecha_inicio_, pero la tabla "alquilerplsql" sí, por lo que se debe hacer la unión de las dos a través del _id_auto_.

```sql
SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto 
WHERE precio < 10000 AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30';

```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/18ca5332-cfbf-4356-914a-b5cfa94a1237' width='400'>

<br>
<br>

Retorna otro error porque no hay ninguna columna que contenga el precio de cada auto en la tabla "autoplsql" ni en nunguna otra tabla. Además, al final del comando, las fechas de la consulta no tienen el mismo formato que el de la columna _fecha_inicio_.

```sql
SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto 
WHERE precio < 10000 AND fecha_inicio BETWEEN TO_DATE('2023-09-01','YYYY-MM-DD') 
AND TO_DATE('2023-09-30','YYYY-MM-DD');
```

Si la columna _precio_ existiera, mostraría la marca, el modelo y el año de los autos con un precio menor a 10000 y que además hayan sido alquilados entre el primero de septiembre de 2023 (01/09/2023) y el 30 de septiembre de 2023 (30/09/2023), es decir, que hayan sido en el mes de septiembre del año 2023.
***

