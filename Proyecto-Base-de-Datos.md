**Motor:** MySQL 5.7+ / 8.0
**Esquema:** `imc_system_db` (`utf8mb4`, `utf8mb4_unicode_ci`)
**Script:** `database_schema.sql`

## Modelo entidad-relación

```
clasificaciones_imc          (catálogo independiente)

usuarios (1) ────────< registros_imc (N)
```

<img width="1808" height="592" alt="diagrama_bd_er" src="https://github.com/user-attachments/assets/48c9c701-9cd7-4d43-bd42-a898db48217f" />


## Tabla `usuarios`
Datos demográficos, credenciales y estatura base.

| Columna | Tipo | Restricciones |
|---|---|---|
| `id_usuario` | INT | PK, AUTO_INCREMENT |
| `nombre_completo` | VARCHAR(100) | NOT NULL |
| `username` | VARCHAR(50) | NOT NULL, UNIQUE, indexado |
| `password_hash` | VARCHAR(255) | NOT NULL |
| `edad` | INT | NOT NULL, `CHECK (edad >= 15)` |
| `sexo` | ENUM('M','F') | NOT NULL |
| `estatura` | DECIMAL(4,2) | NOT NULL, `CHECK (estatura BETWEEN 1.00 AND 2.50)` |
| `fecha_registro` | DATETIME | DEFAULT CURRENT_TIMESTAMP |

## Tabla `registros_imc`
Histórico cronológico de cálculos.

| Columna | Tipo | Restricciones |
|---|---|---|
| `id_registro` | INT | PK, AUTO_INCREMENT |
| `id_usuario` | INT | NOT NULL, FK a `usuarios(id_usuario)`, `ON DELETE CASCADE ON UPDATE CASCADE` |
| `masa_corporal` | DECIMAL(5,2) | NOT NULL, `CHECK (masa_corporal > 0)` |
| `estatura` | DECIMAL(4,2) | NOT NULL, `CHECK (estatura BETWEEN 1.00 AND 2.50)` |
| `valor_imc` | DECIMAL(4,2) | NOT NULL |
| `clasificacion` | VARCHAR(50) | NOT NULL |
| `fecha_medicion` | DATETIME | DEFAULT CURRENT_TIMESTAMP, indexado |

Índices: `idx_reg_usuario` (`id_usuario`) e `idx_reg_fecha` (`fecha_medicion`).

## Tabla `clasificaciones_imc`
Catálogo de referencia con los rangos de la OMS: `codigo`, `nombre_categoria`, `limite_inferior`, `limite_superior`, `color_hex` y `nivel_riesgo`. Contiene las seis categorías. La aplicación Java no consulta esta tabla; usa la enumeración `ClasificacionIMC`.

## Justificación del diseño
- **Dos tablas principales con relación 1 a N.** Un usuario tiene muchas mediciones; los datos fijos no se repiten en cada medición.
- **`username` único e indexado.** Garantiza que no haya dos cuentas iguales y acelera el login.
- **Estatura guardada también en `registros_imc`.** Cada medición conserva la estatura con la que se calculó.
- **Restricciones `CHECK`.** Repiten las reglas de negocio (edad ≥ 15, estatura entre 1 y 2.5 m, masa > 0), de modo que la base mantiene la integridad aunque falle una validación de la aplicación.
- **`ON DELETE CASCADE`.** Si se elimina un usuario, se eliminan sus mediciones y no quedan registros huérfanos.
- **Índices por usuario y por fecha.** Cubren la consulta más frecuente: el historial de un usuario ordenado por fecha.
- **Catálogo de clasificaciones.** Mantiene los rangos de la OMS como datos de referencia.

## Creación automática de tablas
Si las tablas no existen, `ConexionBD` crea `usuarios` y `registros_imc` al abrir la primera conexión. Esas versiones son más simples que `database_schema.sql`: no incluyen los `CHECK` ni `clasificaciones_imc`. Para el diseño completo, ejecuta siempre el script.

## Datos iniciales
El script inserta un usuario de prueba (`menr97`, contraseña `admin123`, 1.75 m) con tres mediciones históricas.
