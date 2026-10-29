# Guía de uso

Abre `http://localhost:8080/imc-web-app/`.

## 1. Registrarse (solo una vez)
1. En el login, pulsa **Regístrate aquí**.
2. Completa los datos:

| Campo | Regla |
|---|---|
| Nombre completo | Obligatorio |
| Nombre de usuario | Obligatorio y único |
| Contraseña | Obligatoria |
| Edad | 15 años o más |
| Sexo | Masculino o Femenino |
| Estatura | Entre 1.00 m y 2.50 m |

3. Pulsa **Registrar Cuenta**. Si todo es válido, entras directamente a la calculadora.

Si una regla no se cumple, se muestra un mensaje de error y los datos escritos se conservan.

## 2. Iniciar sesión
Escribe tu usuario y contraseña y pulsa **Iniciar Sesión**. Sin sesión, `/calculadora` e `/historial` redirigen al login.

## 3. Calcular el IMC
1. En **Calculadora**, escribe tu masa corporal en kg (por ejemplo, `70.50`).
2. Pulsa **Calcular y Registrar IMC**.
3. La pantalla muestra:
   - el valor del IMC,
   - la categoría de la OMS,
   - el diagnóstico y el rango de peso saludable para tu estatura.

No se aceptan valores en 0 ni negativos. La estatura no se vuelve a pedir: se usa la registrada.

## 4. Consultar el historial
1. Entra a **Mi Historial**.
2. Verás:
   - tarjetas con el número de mediciones, el último IMC, el último peso y la estatura base,
   - una tabla con ID, fecha y hora, peso, estatura, IMC y categoría de cada medición.
3. La tabla se llena automáticamente al abrir la página, consultando el servicio `/api/historico/{idUsuario}`.
4. **Sincronizar vía REST JAX-RS** vuelve a cargar la tabla desde el servicio.
5. **Ver / Ocultar Respuesta JSON** muestra la respuesta cruda de la API.

## 5. Cerrar sesión
Pulsa **Cerrar Sesión**. La sesión se invalida y vuelves al login.

## Usuarios de prueba

| Usuario | Contraseña | Estatura | Origen |
|---|---|---|---|
| `menr97` | `admin123` | 1.75 m | Insertado por `database_schema.sql` |
| `jperez`, `mlopez`, `cgarcia` | `admin123` | 1.75 / 1.62 / 1.80 m | Precargados en memoria por el respaldo de los DAO |

Para pruebas confiables, registra un usuario nuevo y comprueba sus datos en MySQL.