# Sistema Web de Cálculo y Monitoreo de IMC

Aplicación web Java EE que permite a un usuario registrarse una sola vez, iniciar sesión, ingresar su masa corporal y obtener su Índice de Masa Corporal (IMC) con su clasificación según la OMS. Cada medición se guarda en MySQL y el histórico se consulta mediante un servicio web RESTful.

**Autor:** Manuel Esau Noriega Rodríguez


---

## Tecnologías

| Componente | Tecnología |
|---|---|
| Lenguaje | Java 8 |
| Arquitectura | MVC (Servlets + JSP) y servicio REST (JAX-RS / Jersey) |
| Servidor de aplicaciones | GlassFish / Payara |
| Base de datos | MySQL (JDBC / JNDI) |
| Construcción | Apache Maven (WAR) |
| Pruebas | JUnit 4 |
| IDE | Apache NetBeans |

## Funcionalidades

- Registro único con nombre completo, edad (≥ 15), sexo, estatura (1.00–2.50 m), usuario y contraseña.
- Inicio de sesión obligatorio para calcular el IMC.
- Captura de la masa corporal (mayor a 0 kg); la estatura se toma del registro.
- Clasificación según la OMS y diagnóstico con rango de peso saludable.
- Tabla con el IMC actual y el histórico de mediciones.
- Histórico consumido por un servicio REST en JSON y XML.

## Contenido de la Wiki

**Acerca de**
- [[Acerca de|Acerca-de]]

**Proyecto**
- [[Arquitectura|Proyecto-Arquitectura]]
- [[Clases|Proyecto-Clases]]
- [[Base de datos|Proyecto-Base-de-Datos]]
- [[API REST|Proyecto-API-REST]]
- [[Reglas de negocio|Proyecto-Reglas-de-Negocio]]

**Guías**
- [[Instalación|Guia-Instalacion]]
- [[Despliegue|Guia-Despliegue]]
- [[Guía de uso|Guia-de-Uso]]

## Inicio rápido

1. Instala JDK 8, NetBeans, GlassFish y MySQL.
2. Ejecuta `database_schema.sql` en MySQL.
3. Abre el proyecto en NetBeans, haz *Clean and Build* y *Run*.
4. Entra a `http://localhost:8080/imc-web-app/`.
