## 1. Consultas Básicas
1.1. Mostrar todos los clientes en la tabla "Cliente".
``` sql
select * from clienteplsql; 

-- Muestra la tabla completa "clienteplsql"
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/3aef441e-bd8d-4c50-b44a-c9e19f57e70c' width='900'>

***

1.2. Mostrar todos los autos en la tabla "Auto".
```sql
select * from autoplsql; 

-- Muestra la tabla completa "autoplsql"
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/dcc13dbc-3a8e-4e00-aea6-5829adfcf97e' width='400'>

***

1.3. Mostrar todos los alquileres en la tabla "Alquiler".
```sql
select * from alquilerplsql; 

-- Muestra la tabla completa "alquilerplsql"
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/81602b85-f798-43a9-9a60-45345adeb584' width='500'>

***
    
1.4. Mostrar todas las sucursales en la tabla "Sucursal".
```sql
select * from sucursalplsql;

-- Muestra la tabla completa "sucursalplsql"
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/d1ffad8b-352a-4156-b42d-12b689ab7dc4' width='800'>

***

1.5. Mostrar todas las reservas en la tabla "Reserva".
```sql
select * from reservaplsql; 

-- Muestra la tabla completa "reservaplsql"
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/d8c98c5d-971e-4be5-87db-4aba021cd56f' width='400'>

***

## 2. Filtros y Ordenamiento
2.1. Mostrar los clientes que se llaman "Juan".
```sql
select * from clienteplsql where nombre like 'Juan%';
    
-- Muestra la tabla "clienteplsql" donde el nombre de los clientes sea Juan.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/f8330768-ad17-4229-a767-57721411e483' width='900'>

***

2.2. Mostrar los autos de marca "Toyota".
```sql
select * from autoplsql where marca like 'Toyota%'; 
     
-- Muestra la tabla "autoplsql" donde la marca de los autos sea Toyota.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/d40f5701-786a-42d2-a68b-0c1cdc8ad00d' width='700'>

<br>
<br>

Como se puede ver, retorna la tabla vacía ya que no hay registros de autos marca Toyota.

***

2.3. Mostrar los alquileres que ocurrieron después de una fecha específica.
```sql
select * from alquilerplsql where fecha_inicio > '25/09/2023'; 
   
-- Muestra toda la tabla "alquilerplsql" donde los alquileres hayan iniciado después de la fecha 25/09/2023.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/04a0aa90-0d90-4585-89b9-24e3f9bafe8e' width='700'>

***

2.4. Mostrar las sucursales ubicadas en "Madrid".
```sql
select * from sucursalplsql where ciudad like 'Madrid%'; 

-- Muestra toda la tabla "sucursalplsql" donde las sucursales se encuentren en Madrid.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/942c096a-1c6b-43fd-a378-1a7129aa48a3' width='700'>

<br>
<br>

Como se puede ver, retorna la tabla vacía ya que no existen sucursales en Madrid en los registros.

***

2.5. Mostrar las reservas realizadas por un cliente específico.
```sql
select * from reservaplsql where id_cliente = 15;
 
-- Muestra toda la tabla "resevaplsql" donde las reservas sean del cliente con el id 15.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/c88cc90e-3797-430c-b157-8face5898c98' width='700'>

***

## 3. Join y Relaciones
3.1. Mostrar los alquileres con los nombres de los clientes y las marcas de los autos.
```sql
select al.id_alquiler, al.id_cliente, c.nombre, al.id_auto, au.marca,         
al.fecha_inicio, al.fecha_fin, al.id_reserva from alquilerplsql al 
inner join clienteplsql c on c.id_cliente = al.id_cliente 
inner join autoplsql au on au.id_auto = al.id_auto; 

-- Muestra todos los alquileres con los nombres de los clientes y las marcas de los autos usando las llaves 
-- foráneas id_cliente e id_auto de las tablas "clienteplsql" y "autoplsql"
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/ea8ac2a4-0389-48b6-86ba-ee43a66cee79' width='900'>

***

3.2. Mostrar los clientes que han realizado reservas en una sucursal específica.
```sql
select c.id_cliente, c.nombre, direccion, telefono, r.id_sucursal, su.nombre as nombre_sucursal from clienteplsql c
inner join reservaplsql r on c.id_cliente = r.id_cliente inner join sucursalplsql su on su.id_sucursal = r.id_sucursal
where r.id_sucursal = '20';

-- Muestra los datos de la tabla de "clienteplsql" donde los clientes hayan reservado en una sucursal en específico, 
-- en este caso en la que le corresponde el id 20. Además, muestra el id y el nombre de dicha sucursal.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/566fd53c-1f7b-432c-a4df-a306c7f2ca8a' width='900'>

***

3.3. Mostrar los autos que han sido alquilados junto con los nombres de los clientes.
```sql
select au.id_auto, marca, modelo, ano, nombre as nombre_cliente from autoplsql au 
inner join alquilerplsql al on au.id_auto = al.id_auto
inner join clienteplsql c on c.id_cliente = al.id_cliente;

-- Muestra los datos de los autos que han sido alquilados y el nombre del cliente que lo alquiló.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/33067684-d2c8-49ff-97e2-ae5bdbb0b60f' width='600'>

***

3.4. Mostrar los detalles de las reservas con los nombres de los clientes y las ciudades de las sucursales.
```sql
select id_reserva, r.id_cliente, c.nombre as nombre_cliente, r.id_sucursal, fecha_reserva, su.ciudad 
from reservaplsql r inner join clienteplsql c on c.id_cliente = r.id_cliente inner join sucursalplsql su 
on su.id_sucursal = r.id_sucursal;

-- Muestra los datos de las reservas con los nombres de los clientes que han hecho reservas y con la ciudad 
-- de la sucursal donde se hicieron las reservas.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/70a57775-01ba-44df-91ac-1e92d618b2ca' width='900'>

***

3.5. Mostrar los clientes que no han realizado ninguna reserva.
```sql
select c.id_cliente,c.nombre,direccion,telefono from clienteplsql c 
left join reservaplsql r on r.id_cliente = c.id_cliente where r.id_reserva is null;   
 
-- Muestra los datos de los clientes que no han hecho ninguna reserva.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/800d6ef1-b3a1-4463-be25-d0573063abc5' width='900'>

***

## 4. Agregación y Agrupamiento
4.1. Contar cuántos autos hay de cada marca en la tabla "Auto".
```sql
select marca,count(marca) as cantidad from autoplsql group by marca; 

-- Muestra una tabla donde se pueda ver la cantidad de autos por marca.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/1f52ad11-395d-45d0-a1c1-dae02a6a0b2d' width='250'>

***

4.2. Calcular la duración promedio de los alquileres.
```sql
select round(avg(fecha_fin-fecha_inicio),2) as tiempo_promedio from alquilerplsql; 

-- Muestra la duración promedio de los alquileres de autos.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/944b7ac7-1479-4bc9-8d15-ffb029fd23e5' width='200'>

***

4.3. Mostrar el número total de reservas realizadas en cada sucursal.
```sql
select nombre as nombre_sucursal, count(id_reserva) as cantidad_reservas from sucursalplsql su 
inner join reservaplsql r on r.id_sucursal = su.id_sucursal group by nombre;

-- Muestra el número total de reservas realizadas en cada sucursal y el nombre de la sucursal.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/29534fbb-0b26-4166-93c3-421c13a34ddc' width='400'>

***

4.4. Encontrar el cliente que ha realizado la mayor cantidad de alquileres.
```sql
select c.id_cliente, nombre, direccion, telefono, cantidad_alquileres from clienteplsql c 
inner join (select c.id_cliente, count(id_alquiler) as cantidad_alquileres from clienteplsql c 
inner join alquilerplsql al on al.id_cliente = c.id_cliente group by c.id_cliente 
order by cantidad_alquileres desc) cant on c.id_cliente = cant.id_cliente where cantidad_alquileres = 
(select MAX(cantidad_alquileres) from (select c.id_cliente, count(id_alquiler) as cantidad_alquileres 
from clienteplsql c inner join alquilerplsql al on al.id_cliente = c.id_cliente 
group by c.id_cliente order by cantidad_alquileres desc));

-- Muestra los datos del cliente y la cantidad  de alquileres realizadas que hayan hecho la mayor 
-- cantidad de alquileres.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/b78e9bf7-d5d5-473d-8d13-80c0cee60b83' width='1200'>

***

4.5. Calcular el promedio de años de los autos en la tabla "Auto".
```sql
select round(avg(ano)) as promedio_anos from autoplsql; 

-- Muestra el promedio de años (redondeado para que muestre un año en específico) de los autos.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/898ee14a-ad1b-42be-882f-12a280464694' width='200'>

***

## 5. Subconsultas
5.1. Mostrar los clientes que han realizado al menos una reserva.
```sql
select c.id_cliente,c.nombre,direccion,telefono from clienteplsql c    
left join reservaplsql r on c.id_cliente = r.id_cliente where r.id_cliente is not null;

-- Muestra los datos de los clientes que están registrados en la tabla "reservaplsql", es decir, los clientes 
-- que han realizado al menos una entrega.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/b29a85e8-150a-42c8-8324-f7d20758632f' width='900'>

***

5.2. Mostrar los autos que no han sido alquilados aún.
```sql
select au.id_auto, marca, modelo, ano from autoplsql au 
left join alquilerplsql al on au.id_auto = al.id_auto 
where id_alquiler is null;

-- Muestra los datos de los autos que no se encuentran registrados en la tabla "alquilerplsql", 
-- es decir que no han sido alquilados aún.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/f43d2ef6-71b8-48f9-8231-53335097d816' width='400'>

***

5.3. Encontrar los clientes que han alquilado el mismo auto más de una vez.
```sql
select c.id_cliente, nombre, direccion, telefono, al.id_auto from clienteplsql c         
inner join alquilerplsql al on c.id_cliente = al.id_cliente 
inner join autoplsql au on au.id_auto = al.id_auto where al.id_auto = 18;

-- Muestra los clientes que han alquilado mismo auto más de una vez, en este caso, el auto con el id 18.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/70274ae8-e817-4d75-a2ab-b29eba989ac7' width='900'>

***

5.4. Mostrar los clientes que han realizado alquileres en la misma ciudad en la que viven.

Primero se tuvo este código:
```sql
select distinct * from clienteplsql c 
inner join alquilerplsql al on c.id_cliente = al.id_cliente 
inner join reservaplsql r on r.id_reserva = al.id_reserva 
inner join sucursalplsql su on su.id_sucursal = r.id_sucursal 
where ciudad = 'Medellín';        
```
Sin embargo, como se puede observar en la imagen, al unir las tablas "reservaplsql" y "alquilerplsql" a través del id_reserva, se encuentra que los id_cliente no coinciden.

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/70136e5e-f7a2-4895-9975-6b300386366d' width='1200'>

<br>
<br>

Por ello, se cambió la unión y fue a través del id_cliente de "reservaplsql" y "alquilerplsql", pero esta vez los id_reserva no coinciden.
```sql
select distinct * from clienteplsql c 
inner join alquilerplsql al on c.id_cliente = al.id_cliente 
inner join reservaplsql r on r.id_cliente = c.id_cliente 
inner join sucursalplsql su on su.id_sucursal = r.id_sucursal 
where ciudad = 'Medellín';
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/547120a4-e570-4035-ae86-3f0e3b1abf78' width='1200'>

<br>
<br>

Dicho esto, se tuvieron dos opciones de consulta, la primera es utilizar el primer código sin tomar en cuenta el segundo id_cliente (el que no coincide, color naranja) y especificando esta vez que son muestre los datos de los clientes mas el id de la sucursal y la ciudad donde se ubica.
```sql
select distinct c.id_cliente, c.nombre, direccion, telefono, 
su.id_sucursal, ciudad from clienteplsql c 
inner join alquilerplsql al on c.id_cliente = al.id_cliente
inner join reservaplsql r on r.id_reserva = al.id_reserva 
inner join sucursalplsql su on su.id_sucursal = r.id_sucursal 
where ciudad = 'Medellín';
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/33d2c515-ab46-45c7-b237-76382b496312' width='1000'>

<br>
<br>

La segunda es utilizar el segundo código y no tener en cuenta si fue la misma reserva (es decir que tengan diferentes id_reserva), y, al igual que la primera opción, mostrando solamente los datos de los clientes mas el id de la sucursal y la ciudad donde se ubica.
```sql
select distinct c.id_cliente, c.nombre, direccion, 
telefono, su.id_sucursal, ciudad from clienteplsql c 
inner join alquilerplsql al on c.id_cliente = al.id_cliente
inner join reservaplsql r on r.id_cliente = c.id_cliente 
inner join sucursalplsql su on su.id_sucursal = r.id_sucursal 
where ciudad = 'Medellín';
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/a189a444-cd2f-4874-bedf-4373a678d812' width='1000'>

<br>
<br>

Como hallazgo, se encontraron inconsistencias entre las tablas (al no tener bien las llaves foráneas de id_cliente y id_reserva) y si se filtraba para que tanto el id_reserva y el id_cliente, retornaba una tabla vacía, teniendo que la ciudad debía ser Medellín.
```sql
select distinct * from clienteplsql c inner join alquilerplsql al on c.id_cliente = al.id_cliente
inner join reservaplsql r on r.id_reserva = al.id_reserva and r.id_cliente = c.id_cliente
inner join sucursalplsql su on su.id_sucursal = r.id_sucursal where ciudad = 'Medellín';
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/e214340f-48d7-4c96-aaef-044c4c51b52f' width='1200'>

<br> 
<br>

Ahora bien, se quiso intentar con una ciudad diferente, donde usando el último código, sí retorna una tabla con registros, por lo que aunque hay inconsistencias al tener varios registros donde los id no coinciden, hay otros que sí lo hacen, así que el caso anterior donde estaba vacía la tabla, era porque no hay registros donde la sucursal sea en Medellín, pero probando con Cartagena, sí hay.
```sql
select distinct c.id_cliente, c.nombre, direccion, telefono, ciudad from clienteplsql c 
inner join alquilerplsql al on c.id_cliente = al.id_cliente 
inner join reservaplsql r on r.id_reserva = al.id_reserva and r.id_cliente = al.id_cliente 
inner join sucursalplsql su on su.id_sucursal = r.id_sucursal where ciudad = 'Cartagena';

-- Muestra los datos de los clientes mas el id de la sucursal y la ciudad en la que se encuentra, en este caso en
-- Cartagena. Se tienen como especificaciones que los id_cliente sean los mismos al unir las tablas "clienteplsql"
-- con "alquilerplsql" y que los id_cliente e id_reserva sean los mismos al unir la tabla de la unión de las dos 
-- antes mencionadas y la tabla "reservaplsql" para que se cumplan correctamente las relaciones.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/d1bafed4-7686-4be4-bec9-9313e0c16f88' width='1200'>

<br> 
<br>

Y como resultado, el mejor código es el último al cumplir las relaciones a través de las llaves foráneas entre las tablas, por lo que de ahora en adelante lo recomendable es usar las especificaciones antes mencionadas cuando se tenga que unir la tabla "alquilerplsql" con la tabla "reservaplsql".

***

5.5. Encontrar los autos que han sido alquilados en la misma sucursal donde se realizó una reserva.

```sql
select distinct au.id_auto, marca, modelo, ano, su.id_sucursal from autoplsql au 
inner join alquilerplsql al on au.id_auto = al.id_auto 
inner join reservaplsql r on r.id_reserva = al.id_reserva and al.id_cliente = r.id_cliente 
inner join sucursalplsql su on su.id_sucursal = r.id_sucursal where su.id_sucursal = 609;

-- Muestra los autos que han sido alquilados en la misma sucursal donde se hizo la reserva, en este caso, 
-- en la sucursal con id 609.
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/11c0ee7c-3a30-4da9-a5a4-223dcf20a62c' width='600'>

***

## 6. Actualizaciones y Eliminaciones
6.1. Actualizar la dirección de un cliente específico.

Primero, se visualiza el registro de un cliente en específico.
```sql
select * from clienteplsql where id_cliente = 15;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/084b21cb-8e2f-4115-8408-41ca6d90916f' width='800'>

<br>
<br>

Luego se hace la actualización y se vuelve a hacer la consulta del registro del cliente en específico.
```sql
update clienteplsql                                     -- Actualiza la dirección de, en este caso, 
set clienteplsql.direccion = 'Cra. 68d #24A - 51'       -- del cliente con id 15.
where id_cliente = 15;

select * from clienteplsql where id_cliente = 15;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/c9acb14a-0cda-4983-8821-96f82eb6d4a8' width='800'>

***

6.2. Eliminar un auto de la tabla "Auto".
Primero, se visualiza el registro de un auto en específico.
```sql
select * from autoplsql where id_auto = 2;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/cfa5005f-b37b-48fd-8bcc-2033d18014fa' width='600'>

<br>
<br>

Luego se hace la eliminación del registro y se vuelve a hacer la consulta del registro del auto en específico.

```sql
delete from autoplsql                            -- Elimina un auto de la tabla "autoplsql", 
where id_auto = 2;                               -- en este caso, el auto con id 2.

select * from autoplsql where id_auto = 2;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/aac51cbb-4913-46e1-b227-51c9575a7646' width='600'>

<br>
<br>

Como se puede observar, el resultado es un error ya que como se eliminó el registro, entonces no se puede hacer una consulta a algo que ya no existe.
***

6.3. Marcar una reserva como completada actualizando la fecha de fin.

Como la tabla "reservaplsql" no tiene alguna variable que tenga en cuenta la fecha final del alquiler, pero la tabla "alquilerplsql" sí, entonces en vez de cambiar la fecha de reserva, se actualizará la fecha de fin de la tabla de alquiler.

```sql
update alquilerplsql                  -- actualiza la fecha fin (si no se tiene registrada) por   
set fecha_fin = CURRENT_DATE          -- la fecha actual si el alquiler o la reserva finalizaron.
where fecha_fin is null;
```

Ahora, como no hay ningún registro donde su fecha de fin no esté, se crearán tres registros para la tabla "alquilerplsql" y tres registros para "reservaplsql" para que se siga manteniendo el orden y las llaves primarias y foráneas que relacionan estas dos tablas, y poder ver cómo funciona el código.

```sql
insert into alquilerplsql (id_alquiler, id_cliente, id_auto, fecha_inicio, id_reserva) values (1000, 625, 4,'15/11/2023',4595);
insert into alquilerplsql (id_alquiler, id_cliente, id_auto, fecha_inicio, id_reserva) values (1001, 626, 5,'15/11/2023',4596);
insert into alquilerplsql (id_alquiler, id_cliente, id_auto, fecha_inicio, id_reserva) values (1002, 627, 6,'15/11/2023',4597);

insert into reservaplsql(id_reserva, id_cliente, id_sucursal, fecha_reserva) values (4595, 625, 10, '14/11/2023');
insert into reservaplsql(id_reserva, id_cliente, id_sucursal, fecha_reserva) values (4596, 626, 12, '14/11/2023');
insert into reservaplsql(id_reserva, id_cliente, id_sucursal, fecha_reserva) values (4597, 627, 14, '14/11/2023');

```
Y se hizo la consulta para poder visualizarlos.

```sql
select distinct * from reservaplsql r right join alquilerplsql al 
on r.id_reserva = al.id_reserva and r.id_cliente = al.id_cliente
where al.fecha_fin is null;
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/a5c81b68-adc0-4e52-92bb-268158de6636' width='900'>

<br>
<br>

Ahora, se ejecuta el código con la actualización y se vuelven a visualizar.

```sql
select * from reservaplsql r right join alquilerplsql al 
on r.id_reserva = al.id_reserva and r.id_cliente = al.id_cliente
where r.id_reserva in (4595,4596,4597);
```

<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/85ae9ff1-dbbf-4ebb-9964-76c3fe69a609' width='900'>

***

6.4. Eliminar todas las reservas realizadas por un cliente específico.

Primero, se visualizan los registros de un cliente en específico en la tabla de reservas.
```sql
select distinct * from reservaplsql where id_cliente = 5;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/41eb6a59-ae9f-4f7c-9422-4558a63c106e' width='600'>

<br>
<br>

Luego se hace la eliminación de los registros de las reservas de dicho cliente y se vuelve a hacer la consulta de los registros del cliente en específico.
```sql
delete from reservaplsql                 -- Elimina todos los registros de la tabla "reservaplsql" (todas las
where id_cliente = 5;                    -- reservas), que hayan sido realizadas por un cliente en específico, 
                                         -- en este caso, los de id 5.

select distinct * from reservaplsql 
where id_cliente = 5;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/279af6d3-97f9-4e98-8df0-1082f628f002' width='600'>

<br>
<br>

Como se puede observar, el resultado es un error ya que como se eliminaron los registros, entonces no se puede hacer una consulta a algo que ya no existe.

***

6.5. Actualizar el año de un auto en la tabla "Auto".

Primero, se visualiza el registro de un auto en específico.
```sql
select * from autoplsql where id_auto = 9;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/891583f0-d3b6-475b-8f48-807614284014' width='600'>

<br>
<br>

Luego se hace la actualización y se vuelve a hacer la consulta del registro del auto en específico.
```sql
update autoplsql                              -- Actualiza el año de un auto en específico, 
set ano = 2022                                -- en este caso, el auto con id 9.
where id_auto = 9;

select * from autoplsql where id_auto = 9;
```
<img src='https://github.com/ds0ff/Bases-de-Datos/assets/98104050/a443c4a5-3c29-4be8-8d09-f23a8576a9a2' width='600'>

