# Comandos SQL

Estos son los comandos fundamentales que se usan en el día a día.

## SELECT — Consultar datos

El comando más usado. Permite leer datos de una tabla.

=== "Consulta básica"
```sql
    SELECT nombre, edad
    FROM usuarios;
```

=== "Con condición"
```sql
    SELECT nombre, edad
    FROM usuarios
    WHERE edad > 18;
```

=== "Con orden"
```sql
    SELECT nombre, edad
    FROM usuarios
    ORDER BY edad DESC;
```

!!! note "Buena práctica"
    Evita usar `SELECT *` en producción. Especifica siempre las columnas
    que necesitas para mejorar el rendimiento.

---

## INSERT — Insertar datos

Agrega nuevos registros a una tabla.

```sql
INSERT INTO usuarios (nombre, edad, email)
VALUES ('Ana García', 25, 'ana@email.com');
```

---

## UPDATE — Actualizar datos

Modifica registros existentes.

```sql
UPDATE usuarios
SET edad = 26
WHERE nombre = 'Ana García';
```

!!! warning "Cuidado con UPDATE"
    Siempre usa `WHERE` al actualizar. Sin él, modificarás **todos**
    los registros de la tabla.

---

## DELETE — Eliminar datos

```sql
DELETE FROM usuarios
WHERE edad < 18;
```

!!! danger "Precaución"
    Al igual que UPDATE, un DELETE sin WHERE elimina **todos** los datos
    de la tabla. ¡Haz un respaldo antes!

---

[← Inicio](index.md) | [Diseño de Tablas →](tablas.md)