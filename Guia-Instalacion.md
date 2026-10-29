## Requisitos

| Software | Versión |
|---|---|
| JDK | 8 (recomendado para GlassFish 4/5) u 11 |
| IDE | Apache NetBeans 12+ (o NetBeans 8.2) |
| Servidor de aplicaciones | GlassFish 4.1.x / 5.x o Payara 5.x |
| Base de datos | MySQL 5.7+ o 8.0+ |
| Construcción | Apache Maven 3.6+ |
| Navegador | Chrome, Firefox o Edge con soporte de JavaScript ES6 y `fetch` |

## Pasos

### 1. Obtener el proyecto
Descarga o clona el repositorio y ábrelo después en NetBeans.

### 2. Crear la base de datos
1. Abre MySQL Workbench, DBeaver o la consola: `mysql -u root -p`.
2. Ejecuta el script:
   ```sql
   SOURCE database_schema.sql;
   ```
3. Verifica que existan las tablas:
   ```sql
   USE imc_system_db;
   SHOW TABLES;
   ```
   Deben aparecer `clasificaciones_imc`, `registros_imc` y `usuarios`.

> El script comienza con `DROP DATABASE IF EXISTS imc_system_db;`, así que borra la base si ya existía.

### 3. Verificar las credenciales de MySQL
Si no hay un DataSource JNDI configurado, `ConexionBD` se conecta a:

```
jdbc:mysql://localhost:3306/imc_system_db   usuario: root   contraseña: (vacía)
```

Si tu MySQL tiene contraseña, configura el DataSource JNDI (ver [[Despliegue|Guia-Despliegue]]) o cambia `MYSQL_PASS` en `ConexionBD.java`.

> Si no puede conectarse a MySQL, `ConexionBD` intenta Derby y, si eso también falla, los DAO guardan en memoria sin avisar. Comprueba siempre en la base que los datos llegan a MySQL.

### 4. Registrar GlassFish en NetBeans
En **Services > Servers > Add Server**, selecciona GlassFish o Payara y su carpeta de instalación.

### 5. Compilar
En NetBeans, clic derecho sobre el proyecto y **Clean and Build**. También por línea de comandos:
```
mvn clean package
```
Esto ejecuta las pruebas JUnit y genera `target/imc-web-app.war`.

Continúa con la [[Guía de despliegue|Guia-Despliegue]].
