## Opción A: desde NetBeans

1. **File > Open Project…** y selecciona la carpeta del proyecto.
2. Comprueba que GlassFish esté en **Services > Servers**.
3. Clic derecho sobre el proyecto y **Clean and Build**.
4. Clic derecho y **Run** (o **Deploy**). NetBeans inicia el servidor y abre el navegador en:

```
http://localhost:8080/imc-web-app/
```

## Opción B: WAR manual
1. Ejecuta `mvn clean package`.
2. Abre la consola de GlassFish: `http://localhost:4848`.
3. En **Applications > Deploy**, sube `target/imc-web-app.war`.

## Opción C: DataSource JNDI en GlassFish (opcional)

1. Entra a `http://localhost:4848`.
2. En **JDBC > JDBC Connection Pools**, crea el pool `ImcDbPool`:
   - Resource Type: `javax.sql.DataSource`
   - Database Driver Vendor: `MySQL`
   - Propiedades: `User`, `Password`, `ServerName=localhost`, `PortNumber=3306`, `DatabaseName=imc_system_db`
3. Pulsa **Ping** para comprobar la conexión.
4. En **JDBC > JDBC Resources**, crea el recurso:
   - JNDI Name: `jdbc/imc_db`
   - Pool Name: `ImcDbPool`

`ConexionBD` busca el DataSource en este orden: `java:comp/env/jdbc/imc_db`, `jdbc/imc_db`, `jdbc/__default`. Si no encuentra ninguno, usa JDBC directo.

## Configuración relevante

| Archivo | Contenido |
|---|---|
| `pom.xml` | Dependencias (Java EE 8 Web API como `provided`, Jersey, MySQL, JSTL, Gson, JUnit) y empaquetado WAR |
| `WEB-INF/web.xml` | Filtro `AuthFilter`, servlets y servlet de Jersey en `/api/*` |
| `WEB-INF/glassfish-web.xml` | Configuración de contexto en GlassFish |
| `META-INF/context.xml` | Ruta de contexto `/imc-web-app` |

## Verificación del despliegue

| Prueba | Resultado esperado |
|---|---|
| Abrir `http://localhost:8080/imc-web-app/` | Aparece el login |
| Abrir `/imc-web-app/calculadora` sin iniciar sesión | Redirige al login |
| Abrir `/imc-web-app/api/historico/1` | Responde con JSON (o 404 si el usuario no existe) |
| `SELECT * FROM registros_imc;` tras un cálculo | La medición aparece en MySQL |

## Problemas frecuentes

| Síntoma | Causa probable |
|---|---|
| Los datos no aparecen en MySQL | No hubo conexión a MySQL y se usó el respaldo en memoria. Revisa el log del servidor y las credenciales de `ConexionBD`. |
| Error 404 en `/api/...` | La aplicación no se desplegó con el contexto `imc-web-app`, o el servlet de Jersey no arrancó. |
| Caracteres extraños en acentos | Verifica que los archivos estén en UTF-8 y que la base use `utf8mb4`. |
| El puerto 8080 está ocupado | Cambia el puerto del servidor o cierra el programa que lo usa. |
