# Acerca de

## Propósito
La aplicación permite dar seguimiento al Índice de Masa Corporal (IMC) de una persona a lo largo del tiempo. El usuario se registra una sola vez con sus datos fijos; después solo necesita ingresar su masa corporal en cada medición.

## ¿Cómo calcula el IMC?
Se usa la fórmula de Quetelet:

```
IMC = masa corporal (kg) / estatura (m)²
```

El resultado se redondea a dos decimales y se clasifica según la OMS:

| Categoría | Rango de IMC |
|---|---|
| Bajo Peso | menor a 18.50 |
| Peso Normal (Saludable) | 18.50 – 24.99 |
| Sobrepeso (Preobesidad) | 25.00 – 29.99 |
| Obesidad Grado I | 30.00 – 34.99 |
| Obesidad Grado II | 35.00 – 39.99 |
| Obesidad Grado III | 40.00 o más |

Junto con la categoría, el sistema muestra un diagnóstico y el rango de peso saludable para la estatura del usuario (IMC entre 18.5 y 24.99).

## Flujo general
1. El usuario se registra con nombre completo, edad, sexo, estatura, usuario y contraseña.
2. Inicia sesión con su usuario y contraseña. Sin sesión no puede calcular.
3. Ingresa su masa corporal. No se aceptan valores en 0 ni negativos.
4. El sistema calcula el IMC, lo guarda en la base de datos y muestra el resultado.
5. En el historial, una tabla muestra el IMC actual y las mediciones anteriores. Los datos se obtienen del servicio REST.

## Tecnologías

| Componente | Tecnología |
|---|---|
| Lenguaje | Java 8 |
| Vista | JSP + JSTL + CSS |
| Controlador | Servlets y filtro (Servlet 4.0) |
| Servicio web | JAX-RS con Jersey 2.35 (JSON y XML) |
| Persistencia | JDBC, MySQL 8 y conector `mysql-connector-java` 8.0.33 |
| Servidor | GlassFish / Payara |
| Construcción | Maven (empaquetado WAR) |
| Pruebas | JUnit 4.13.2 (10 pruebas sobre la lógica de cálculo) |

## Datos del proyecto
- **Nombre del artefacto:** `imc-web-app` 1.0.0
- **Materia:** Computación Avanzada en Java – Tecmilenio
- **Autor:** Manuel Esau Noriega Rodríguez
- **Video de presentación técnica:** [enlace de YouTube]
