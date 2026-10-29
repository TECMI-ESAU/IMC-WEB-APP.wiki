La aplicación tiene **17 elementos Java**: 13 clases, 3 interfaces y 1 enumeración. Además hay 6 páginas JSP, una hoja de estilos y una clase de pruebas (`ImcCalculatorServiceTest`).

## Resumen por rol MVC

| Rol | Elementos | Total |
|---|---|---|
| Modelo (entidades) | `Usuario`, `RegistroIMC`, `ResultadoIMC`, `ClasificacionIMC` | 4 |
| Modelo (lógica y persistencia) | `IImcCalculatorService`, `ImcCalculatorServiceImpl`, `IUsuarioDAO`, `UsuarioDAOImpl`, `IRegistroImcDAO`, `RegistroImcDAOImpl`, `ConexionBD` | 7 |
| Vista | `index.jsp`, `login.jsp`, `registro.jsp`, `calculadora.jsp`, `historial.jsp`, `error.jsp`, `styles.css` | 6 JSP + 1 CSS |
| Controlador | `AuthServlet`, `CalculadoraImcServlet`, `HistorialServlet`, `AuthFilter`, `HistoricoRestService`, `RestApplicationConfig` | 6 |

## Modelo (`com.imcapp.model`)

| Clase | Qué hace |
|---|---|
| `Usuario` | Entidad con id, nombre completo, usuario, contraseña, edad, sexo, estatura y fecha de registro. Se guarda en la sesión al iniciar sesión. |
| `RegistroIMC` | Una medición del histórico: id, usuario, masa corporal, estatura, IMC, clasificación y fecha. Lleva anotaciones JAXB para serializarse a JSON o XML. |
| `ResultadoIMC` | Objeto de transferencia con el resultado de un cálculo: IMC, clasificación, diagnóstico y rango de peso saludable. Lo usa `calculadora.jsp`. |
| `ClasificacionIMC` | Enumeración con las seis categorías de la OMS, sus límites, color y nivel de riesgo. |

## Lógica de negocio (`com.imcapp.service`)

| Elemento | Qué hace |
|---|---|
| `IImcCalculatorService` | Contrato: `calcularIMC`, `evaluarClasificacion`, `generarResultado`, `validarEdad`, `validarEstatura`, `validarMasaCorporal`. |
| `ImcCalculatorServiceImpl` | Aplica la fórmula de Quetelet, clasifica el IMC y valida: edad ≥ 15, estatura entre 1.00 y 2.50 m, masa > 0. Lanza `IllegalArgumentException` si los datos no son válidos. |

## Persistencia (`com.imcapp.dao` y `com.imcapp.util`)

| Elemento | Qué hace |
|---|---|
| `IUsuarioDAO` / `UsuarioDAOImpl` | `autenticar`, `registrar`, `obtenerPorId` y `existeUsername` sobre la tabla `usuarios`, con `PreparedStatement`. |
| `IRegistroImcDAO` / `RegistroImcDAOImpl` | `insertarRegistro`, `listarPorUsuario`, `obtenerUltimoRegistro` y `obtenerPorId` sobre `registros_imc`. |
| `ConexionBD` | Obtiene conexiones (JNDI o JDBC directo), crea las tablas si faltan y cierra recursos. |

## Controlador

| Clase | Qué hace |
|---|---|
| `AuthServlet` (`/auth`) | Login, registro y logout. Valida los datos del registro con el servicio y comprueba que el usuario sea único con el DAO. |
| `CalculadoraImcServlet` (`/calculadora`) | Recibe la masa corporal, la valida, toma la estatura de la sesión, calcula, guarda la medición y envía el resultado a la vista. |
| `HistorialServlet` (`/historial`) | Carga el historial y la última medición del usuario y muestra `historial.jsp`. |
| `AuthFilter` | Bloquea `/calculadora` e `/historial` si no hay sesión iniciada. |
| `RestApplicationConfig` | Configuración JAX-RS con `@ApplicationPath("/api")`. |
| `HistoricoRestService` | Servicio REST en `/api/historico`. Ver [[API REST|Proyecto-API-REST]]. |

## Vista

| Archivo | Función |
|---|---|
| `index.jsp` | Redirige a la calculadora si hay sesión, o al login si no. |
| `login.jsp` | Formulario de inicio de sesión. |
| `registro.jsp` | Formulario de registro único con los datos biométricos. |
| `calculadora.jsp` | Formulario de masa corporal, tabla de referencia OMS y tarjeta de resultado. |
| `historial.jsp` | Tabla del histórico, tarjetas de resumen y consulta al servicio REST con `fetch`. |
| `error.jsp` | Página de errores 404 y 500. |
| `css/styles.css` | Estilos de todas las vistas. |

## Dependencias entre clases

```
JSP -> Servlets
AuthServlet          -> IUsuarioDAO, IImcCalculatorService
CalculadoraImcServlet -> IImcCalculatorService, IRegistroImcDAO
HistorialServlet     -> IRegistroImcDAO
HistoricoRestService -> IRegistroImcDAO, IUsuarioDAO, IImcCalculatorService
UsuarioDAOImpl, RegistroImcDAOImpl -> ConexionBD, modelo
ImcCalculatorServiceImpl -> ClasificacionIMC, ResultadoIMC
```

Los controladores dependen de las **interfaces** (`IUsuarioDAO`, `IRegistroImcDAO`, `IImcCalculatorService`), no de las implementaciones, aunque las instancian ellos mismos.

## Pruebas
`ImcCalculatorServiceTest` (JUnit 4) cubre 10 casos: la fórmula, las seis clasificaciones, los valores inválidos de peso y estatura, y la generación del resultado completo.
