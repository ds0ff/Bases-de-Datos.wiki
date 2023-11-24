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


***

### 76.
```sql
CREATE VIEW vista_sucursales_mas_alquileres AS SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s 
JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC; 
```

<img src='' width='900'>

<br>
<br>


***

### 77.
```sql
CREATE VIEW vista_meses_mas_alquileres AS SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres 
FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC; 
```

<img src='' width='900'>

<br>
<br>


***

### 78.
```sql
CREATE VIEW vista_dias_semana_mas_alquileres AS SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, 
COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) 
ORDER BY numero_alquileres DESC; 
```

<img src='' width='900'>

<br>
<br>


***

### 79. 
```sql
CREATE VIEW vista_alquileres_mas_caros AS SELECT * FROM AlquilerPLSQL ORDER BY precio DESC; 
```

<img src='' width='900'>

<br>
<br>


***

### 80.
```sql
CREATE VIEW vista_alquileres_mas_baratos AS SELECT * FROM AlquilerPLSQL ORDER BY precio ASC;
```

<img src='' width='900'>

<br>
<br>


***

### 81. 
```sql
CREATE TRIGGER trg_insert_auto
BEFORE INSERT ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  UPDATE AutoPLSQL
    SET numero_disponibles = numero_disponibles + 1
  WHERE id_auto = NEW.id_auto;
END;
```

<img src='' width='900'>

<br>
<br>


***

### 82.
```sql
CREATE TRIGGER trg_delete_auto
BEFORE DELETE ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  UPDATE AutoPLSQL
    SET numero_disponibles = numero_disponibles - 1
  WHERE id_auto = OLD.id_auto;
END;
```

<img src='' width='900'>

<br>
<br>


***

### 83.
```sql 
CREATE TRIGGER trg_update_auto
BEFORE UPDATE ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  IF NEW.numero_disponibles != OLD.numero_disponibles THEN
    UPDATE AutoPLSQL
      SET numero_disponibles = NEW.numero_disponibles
      WHERE id_auto = NEW.id_auto;
  END IF;
END;
```

<img src='' width='900'>

<br>
<br>


***

### 84.
```sql 
CREATE TRIGGER trg_insert_cliente
BEFORE INSERT ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  UPDATE ClientePLSQL
    SET numero_clientes = numero_clientes + 1;
END;
```

<img src='' width='900'>

<br>
<br>


***

### 85.
```sql
CREATE TRIGGER trg_delete_cliente
BEFORE DELETE ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  UPDATE ClientePLSQL
    SET numero_clientes = numero_clientes - 1;
END;
```

<img src='' width='900'>

<br>
<br>


***

### 86.
```sql
CREATE TRIGGER trg_update_cliente
BEFORE UPDATE ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  IF NEW.numero_alquileres != OLD.numero_alquileres THEN
    UPDATE ClientePLSQL
      SET numero_alquileres = NEW.numero_alquileres
      WHERE id_cliente = NEW.id_cliente;
  END IF;
END;
```

<img src='' width='900'>

<br>
<br>


***

### 87.
```sql
CREATE PROCEDURE proc_calcular_precio_alquiler
(
  IN id_alquiler INT,
  IN id_auto INT,
  IN fecha_inicio DATE,
  IN fecha_fin DATE
)
AS
BEGIN
  -- Calcular el precio del alquiler
  DECLARE
    precio_base NUMERIC(10, 2);
    dias_alquiler INT;
  BEGIN
    precio_base := (SELECT precio FROM AutoPLSQL WHERE id_auto = id_auto);
    dias_alquiler := (fecha_fin - fecha_inicio) + 1;
    SET NEW.precio = precio_base * dias_alquiler;
  END;
END;
```

<img src='' width='900'>

<br>
<br>


***

### 88. 
```sql
CREATE PROCEDURE proc_listar_alquileres_cliente
(
  IN id_cliente INT
)
AS
BEGIN
  -- Listar los alquileres del cliente
  SELECT *
  FROM AlquilerPLSQL
  WHERE id_cliente = id_cliente;
END;
```

<img src='' width='900'>

<br>
<br>


***

### 89.
```sql 
CREATE PROCEDURE proc_listar_autos_sucursal
(
  IN id_sucursal INT
)
AS
BEGIN
  -- Listar los autos de la sucursal
  SELECT *
  FROM AutoPLSQL
  WHERE id_sucursal = id_sucursal;
END;
```

<img src='' width='900'>

<br>
<br>


***

### 90. 
```sql
CREATE PROCEDURE proc_agregar_auto
(
  IN marca VARCHAR(255),
  IN modelo VARCHAR(255),
  IN ano INT,
  IN numero_disponibles INT
)
AS
BEGIN
  -- Insertar un nuevo auto
  INSERT INTO AutoPLSQL (marca, modelo, ano, numero_disponibles)
  VALUES (marca, modelo, ano, numero_disponibles);
END;
```

<img src='' width='900'>

<br>
<br>


***

### 91. 
```sql
CREATE PROCEDURE proc_eliminar_auto
(
  IN id_auto INT
)
AS
BEGIN
  -- Eliminar un auto
  DELETE FROM AutoPLSQL
  WHERE id_auto = id_auto;
END;
```

<img src='' width='900'>

<br>
<br>


***