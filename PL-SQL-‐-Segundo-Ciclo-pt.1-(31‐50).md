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
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/2554e9d9-28e8-4527-8f43-6f9d6e58c301' width='400'>

<br>
<br>

Muestra la tabla completa "autoplsql"

***

### 33. 
```sql
SELECT * FROM AlquilerPLSQL; 
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/0e80a9a4-a0d7-4f5f-9a6a-079ce50ae031' width='600'>

<br>
<br>

Muestra la tabla completa "alquilerplsql"

***

### 34.
```sql
SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente; 
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/12108738-3e9c-4433-92d6-aaa845c40bdd' width='400'>

<br>
<br>

Como se puede ver, retorna error porque la tabla "alquilerplsql" no tiene las columnas _marca_ y _modelo_, pero la tabla "autoplsql" sí las tiene, por lo que intercambiando las tablas,
```sql
SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AutoPLSQL a ON c.id_cliente = a.id_cliente; 
```
tendría este resultado:

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/a7d4daf7-a369-4180-8881-7b8dfa64cefe' width='400'>

<br>
<br>

También retorna error ya que "autoplsql" no tiene la columna _id_cliente_, pero "alquilerplsql" sí, por lo que aunque se intercambien, retornará error. Sin embargo, si se quiere mostrar el nombre del cliente y el modelo y la marca de un auto, entonces se debería hacer otra unión, entre "alquilerplsql" y "autoplsql".

```sql
SELECT c.nombre, au.marca, au.modelo FROM ClientePLSQL c 
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente 
JOIN AutoPLSQL au ON a.id_auto = au.id_auto; 
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/d17d13c2-fc72-4afc-b42a-7cf72e1a03d5' width='400'>

<br>
<br>

Muestra el nombre del cliente y el modelo y la marca de un auto que haya alquilado el cliente.

***

### 35.
```sql
SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto; 
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/05ceaee8-7872-4a0a-80ff-f840cc0c5c24' width='300'>

<br>
<br>

Muestra la marca, el modelo y el año de los autos que han sido alquilados por lo menos una vez.

***

### 36.
```sql
SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1; 
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/bb980767-27c4-4b3c-99ed-5540dd4f6a7e' width='700'>

<br>
<br>

Muestra los detalles de los alquileres hechos por el cliente con id 1, retorna una tabla vacía porque el cliente 1 no ha realizado ningún alquiler.

***

### 37.
```sql
SELECT * FROM AlquilerPLSQL WHERE id_auto = 1; 
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/e1a19b08-8971-495e-8f3c-2d806f45a913' width='700'>

<br>
<br>

Muestra los detalles de los alquileres del auto con id 1, retorna una tabla vacía porque por el momento no se ha alquilado el auto 1.

***

### 38.
```sql
SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1; 
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/40be4d1c-e9cc-4689-8695-2262cfd5ac9d' width='400'>

<br>
<br>

Retorna un error, ya que no existe la columna _id_sucursal_ en la tabla "alquilerplsql". Para poder filtrar por sucursal donde se ha hecho cada alquiler, se debería hacer una unión con la tabla "reservaplsql", ya que esta contiene las columnas _id_reserva_ para poderla unir con "alquilerplsql" (la cual también tiene esa columna), y _id_sucursal_ para poder filtrar por esta.
```sql
SELECT distinct al.* FROM AlquilerPLSQL al JOIN ReservaPLSQL r 
ON al.id_reserva = r.id_reserva WHERE id_sucursal = 1; 
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/91f70e79-5846-404f-b0e7-f5b800ecf8cc' width='600'>

<br>
<br>

Muestra los detalles de los alquileres realizados en la sucursal con id 1.

***

### 39.
```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27'; 
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/c666e611-bc66-4730-b61d-1f40a239b542' width='400'>

<br>
<br>

Retorna error porque el formato de fecha en la tabla "alquilerplsql" es diferente al de la consulta. En las tablas se utiliza el formato 'DD/MM/YYYY'.

```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '27/09/2023'; 
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/cf75df41-d624-4b18-ad44-fb9be2f10efb' width='600'>

<br>
<br>

Muestra los detalles de los alquileres realizados el 27 de septiembre de 2023 (27/09/2023).

***

### 40.
```sql
SELECT COUNT(*) FROM AlquilerPLSQL;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/fdd715c3-9fcc-48ba-a0fb-6c1e286dd463' width='200'>

<br>
<br>

Muestra el total de registros que hay en la tabla "alquilerplsql".

***

### 41.
```sql
SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente 
JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/883bbc15-89d7-4a7e-8e5f-c73086f6f6c5' width='400'>

<br>
<br>

Como en el punto 38, retorna error porque la tabla "alquilerplsql" no tiene la columna _id_sucursal_, por lo que se hará el mismo procedimiento del punto antes mencionado. Además, en el primer ciclo se mencionó que lo mejor al unir las tablas "alquilerplsql" y "reservaplsql" es tener como condiciones que el _id_cliente_ y el _id_reserva_ sean los mismos en las dos, por lo que se hará así.
```sql
SELECT distinct c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente 
JOIN ReservaPLSQL r on a.id_reserva = r.id_reserva and a.id_cliente = r.id_cliente
JOIN SucursalPLSQL s ON r.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/6fa3f2bb-2b1e-4dc9-9900-920a5e7aa8b7' width='200'>

<br>
<br>

Muestra el nombre de los clientes que han hecho alquileres en la sucursal "Sucursal Central", como se ve, la tabla está vacía porque no hay clientes que hayan hecho alquileres en dicha sucursal.

***

### 42. 
```sql
SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto 
WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/ea96c408-0838-44b5-a8de-f4c2aba5b524' width='300'>

<br>
<br>

Muestra la marca y el modelo de los autos que fueron alquilados por el cliente con id 1 el día 27 de septiembre de 2023 (27/09/2023).

El error de formato de la fecha no ha aparecido ya que, como no hay ningún alquiler hecho por el cliente 1, entonces no se ha tomado la molestia el sistema de ver la fecha de inicio.

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/885c9f72-36cf-4e4f-bf89-69dbb2c65ccd' width='600'>

<br>
<br>

Pero, si la condición de la fecha de inicio fuera la única en el código, se retorna el error de formato.

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/d939fe16-e451-4e26-b55a-8142eff3a414' width='600'>

<br>
<br>

<hr width="70%" />

Como un ejemplo de que se debería tener el formato de fecha correcto, se usará el cliente con id 609, que, como se puede ver, sí ha hecho alquileres.

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/8c60cb3f-3856-4cea-80dc-f895a7c7821f' width='600'>

<br>
<br>

Y, usando el código original, se retorna el error.

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/3e0cda92-5e56-4486-8237-8d6d7ba43709' width='600'>

<br>
<br>

Por ello, se cambiará al formato correcto.
```sql
SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto 
WHERE al.id_cliente = 609 AND al.fecha_inicio = '27/09/2023';
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/7fec359c-3e39-4ddd-b245-10d5378e0210' width='300'>

<br>
<br>

Muestra la marca y el modelo de los autos que fueron alquilados por el cliente con id 609 el día 27 de septiembre de 2023 (27/09/2023).

***

### 43. 
```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/b0f6c7b3-2027-4f12-a70b-5602824eb17c' width='550'>

<br>
<br>

Muestra todos los detalles de los alquileres en los que su duración fue mayor a 7 días.

***

### 44. 
```sql
SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a 
ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/174068a4-acf2-4016-b17e-ad3c6f4e3ae7' width='400'>

<br>
<br>

Retorna error ya que en SQL Oracle, el comando LIMIT no existe, en cambio, se utiliza ```WHERE numrows <= NUM```, donde NUM es el número del index de las filas que se quieren observar.
```sql
SELECT nombre, numero_alquileres FROM (SELECT c.nombre, COUNT(*) AS numero_alquileres 
FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre 
ORDER BY numero_alquileres DESC) WHERE rownum <= 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/3dc819ae-ed6a-4fcd-b761-fda285c7f6d9' width='400'>

<br>
<br>

Muestra el nombre del cliente y el número de alquileres hechos por él del cliente que haya hecho la mayor cantidad de alquileres.

***

### 45. 
```sql
SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al 
ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/84a1c799-5c1f-4717-b2bf-508756eec0b3' width='400'>

<br>
<br>

Retorna un error por lo mismo del anterior punto. Haciendo los cambios:

```sql
SELECT marca, modelo, numero_alquileres 
FROM (SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a 
JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo 
ORDER BY numero_alquileres DESC) WHERE rownum <= 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/a71cefca-d722-44d5-b95b-0c93a9a67f08' width='400'>

<br>
<br>

Muestra la marca y el modelo y el número de veces que fue alquilado el auto con mayor cantidad de veces que fue alquilado.

***

### 46. 
```sql
SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al 
ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/45ded68a-2f03-4b4d-94fe-b703adcf2b3e' width='400'>

<br>
<br>

Retorna un error por lo mismo de los anteriores puntos. Haciendo los cambios:

```sql
SELECT nombre, numero_alquileres FROM (SELECT s.nombre, COUNT(*) AS numero_alquileres 
FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal 
GROUP BY s.nombre ORDER BY numero_alquileres DESC) WHERE rownum <= 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/198262d1-1306-4f7f-a1b0-371d8b3eeb0d' width='400'>

<br>
<br>

Sin embargo, retorna otro error ya que, como se ha mencionado en anteriores puntos, la tabla "alquilerplsql" no tiene la columna _id_sucursal_, por lo que se hará lo mismo de antes.
```sql
SELECT nombre, numero_alquileres FROM (SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s 
JOIN ReservaPLSQL r ON s.id_sucursal = r.id_sucursal JOIN AlquilerPLSQL al ON r.id_reserva = al.id_reserva 
GROUP BY s.nombre ORDER BY numero_alquileres DESC) WHERE rownum <= 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/e23a2666-22d2-4ef2-a2da-1d2d03c02b3e' width='400'>

<br>
<br>

Muestra el nombre y número de alquileres de la sucursal con la mayor cantidad de alquileres realizados allí.

***

### 47. 
```sql
SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL 
GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/bf87e5a8-86e5-4b52-8bc2-07cccb9d316a' width='400'>

<br>
<br>

Retorna el mismo error de los anteriores puntos. Haciendo los cambios:
```sql
SELECT mes, numero_alquileres FROM (SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, 
COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) 
ORDER BY numero_alquileres DESC) WHERE rownum <= 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/4f969eaa-c047-4223-9316-e33dbfb78511' width='400'>

<br>
<br>

Muestra el mes y el número de alquileres realizados en ese mes en el que hubo la mayor cantidad de alquileres.

***

### 48. 
```sql
SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL 
GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/0ebd9ccc-24e0-4bcd-b4ba-946b1b2b0455' width='400'>

<br>
<br>

Primero, retorna un error en el que falta un paréntesis, pero a lo que en realidad se refiere a que en ```EXTRACT(DAYOFWEEK FROM fecha_inicio)```, por lo que, al investigar, se encontró que DAYOFWEEK no existe en SQL Oracle. Por ello, se tiene este comando ```TO_CHAR(fecha_inicio, 'Day')```.
```sql
SELECT TO_CHAR(fecha_inicio, 'Day') AS dia_semana, COUNT(*) AS numero_alquileres 
FROM AlquilerPLSQL GROUP BY TO_CHAR(fecha_inicio, 'Day') ORDER BY numero_alquileres DESC LIMIT 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/3af29a97-f75e-4ab7-91d1-68eee429185e' width='400'>

<br>
<br>

Ahora, retorna el mismo error de los anteriores puntos. Haciendo los cambios:
```sql
SELECT dia_semana, numero_alquileres FROM (SELECT TO_CHAR(fecha_inicio, 'Day') AS dia_semana, 
COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY TO_CHAR(fecha_inicio, 'Day') 
ORDER BY numero_alquileres DESC) WHERE rownum <= 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/3f6dddf9-3983-4144-831c-e0ed713f5e2b' width='400'>

<br>
<br>

Muestra el día de la semana y el número de alquileres realizados en ese día del que tiene por el momento la mayor cantidad de alquileres.

***

### 49. 
```sql
SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/4f207daf-e12c-453f-a275-96394a0a21c6' width='400'>

<br>
<br>

Retorna el mismo error de los anteriores puntos. Haciendo los cambios:
```sql
SELECT * FROM (SELECT * FROM AlquilerPLSQL ORDER BY precio DESC) WHERE rownum <= 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/5ca78379-4e33-4110-93a9-5301aa39d3aa' width='400'>

<br>
<br>

Ahora bien, retorna un error porque no existe la columna _precio_ en la tabla "alquilerplsql" ni en ninguna otra.
Si estuviera, el resultado serían los detalles del alquiler más costoso de la tabla.

***

### 50. 
```sql
SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/ec6fbf72-72f7-41f2-8e5e-ab5d827f3ec6' width='400'>

<br>
<br>

Muestra el mismo error de los anteriores puntos, y aunque se arregle, se retornará el mismo error del precio porque, como se dijo anteriormente, esa columna no existe.

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/c3ec1562-8a48-4303-b6e0-935517c59b4e' width='400'>

<br>
<br>

Si estuviera, el resultado serían los detalles del alquiler menos costoso de la tabla.