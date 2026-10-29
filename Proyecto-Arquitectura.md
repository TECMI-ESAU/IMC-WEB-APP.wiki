La aplicación sigue el patrón **Model-View-Controller (MVC)** y expone además un **servicio web RESTful** con JAX-RS.

## Capas

```
+------------------------------------------------------------------+
| VISTA (JSP)                                                      |
|  index, login, registro, calculadora, historial, error           |
+------------------------------------------------------------------+
            |  HTTP (GET/POST)                  ^  forward / JSON
            v                                   |
+------------------------------------------------------------------+
| CONTROLADOR Y SERVICIO REST                                      |
|  AuthFilter, AuthServlet, CalculadoraImcServlet,                 |
|  HistorialServlet, HistoricoRestService, RestApplicationConfig   |
+------------------------------------------------------------------+
            |  llamadas Java                    ^  objetos de modelo
            v                                   |
+------------------------------------------------------------------+
| MODELO Y LÓGICA DE NEGOCIO                                       |
|  Usuario, RegistroIMC, ResultadoIMC, ClasificacionIMC            |
|  IImcCalculatorService / ImcCalculatorServiceImpl                |
+------------------------------------------------------------------+
            |  SQL                              ^  ResultSet
            v                                   |
+------------------------------------------------------------------+
| ACCESO A DATOS (DAO)                                             |
|  IUsuarioDAO / UsuarioDAOImpl                                    |
|  IRegistroImcDAO / RegistroImcDAOImpl, ConexionBD                |
+------------------------------------------------------------------+
            |  JDBC (MySQL, puerto 3306)
            v
+------------------------------------------------------------------+
| BASE DE DATOS MySQL: imc_system_db                               |
+------------------------------------------------------------------+
```

## Paquetes (`com.imcapp`)

| Paquete | Responsabilidad |
|---|---|
| `model` | Entidades de dominio y enumeración de clasificaciones |
| `dao` | Interfaces y implementaciones JDBC de acceso a datos |
| `service` | Lógica de negocio: cálculo, clasificación y validaciones |
| `controller` | Servlets que atienden las peticiones web |
| `filter` | Filtro que protege las rutas privadas |
| `rest` | Servicio web JAX-RS |
| `util` | Gestión de conexiones a la base de datos |

## Rutas

| URL | Componente | Protegida por `AuthFilter` |
|---|---|---|
| `/auth` | `AuthServlet` (login, registro, logout) | No |
| `/calculadora`, `/calculadora.jsp` | `CalculadoraImcServlet` | Sí |
| `/historial`, `/historial.jsp` | `HistorialServlet` | Sí |
| `/api/*` | Jersey (`HistoricoRestService`) | No |
| `/login.jsp`, `/registro.jsp` | Vistas públicas | No |

`AuthFilter` revisa que exista un `Usuario` en la sesión (atributo `usuario` o `usuarioLogueado`). Si no lo hay, redirige a `login.jsp`.

## Conexión a la base de datos
`ConexionBD` intenta conectarse en este orden:
1. DataSource JNDI (`java:comp/env/jdbc/imc_db`, `jdbc/imc_db` o `jdbc/__default`).
2. MySQL local: `localhost:3306/imc_system_db`.
3. Apache Derby en red (`localhost:1527`).
4. Apache Derby embebido.

Si las tablas no existen, las crea al abrir la primera conexión.

## Flujo de un cálculo

```
calculadora.jsp -> POST /calculadora
  -> AuthFilter (verifica sesión)
  -> CalculadoraImcServlet
       -> ImcCalculatorServiceImpl (valida y calcula)
       -> RegistroImcDAOImpl (guarda en MySQL)
  -> forward a calculadora.jsp con el resultado
```

## Diagrama de clases
<img width="2202" height="1392" alt="diagrama_clases" src="https://github.com/user-attachments/assets/ddd8d885-4074-49c9-a206-495f340600c0" />