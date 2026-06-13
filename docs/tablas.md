# Diseño de Tablas

Una buena estructura de base de datos es clave para que tu aplicación
funcione correctamente y sea fácil de mantener.

## Tipos de datos comunes

| Tipo         | Descripción                          | Ejemplo              |
|--------------|--------------------------------------|----------------------|
| `INT`        | Número entero                        | 42, -10, 0           |
| `VARCHAR(n)` | Texto de longitud variable           | 'Hola mundo'         |
| `DATE`       | Fecha                                | '2024-06-13'         |
| `BOOLEAN`    | Verdadero o falso                    | TRUE / FALSE         |
| `DECIMAL`    | Número con decimales                 | 99.99                |

## Ejemplo: Crear una tabla

```sql
CREATE TABLE usuarios (
    id        INT PRIMARY KEY AUTO_INCREMENT,
    nombre    VARCHAR(100) NOT NULL,
    email     VARCHAR(150) UNIQUE NOT NULL,
    edad      INT,
    creado_en DATE DEFAULT CURRENT_DATE
);
```

## Llaves y relaciones

![Diagrama de relación](img/diagrama.png)

!!! tip "Llave primaria vs llave foránea"
    - **PRIMARY KEY**: identifica de forma única cada fila.
    - **FOREIGN KEY**: conecta una tabla con otra.

## Relación entre tablas

```sql
CREATE TABLE pedidos (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    usuario_id  INT,
    producto    VARCHAR(100),
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);
```

[← Comandos SQL](comandos.md) | [Inicio](index.md)