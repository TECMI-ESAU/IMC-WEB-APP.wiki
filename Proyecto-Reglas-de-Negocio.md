# Reglas de negocio y validaciones

| # | Regla | Dónde se valida |
|---|---|---|
| 1 | **Registro único.** Nombre completo, usuario, contraseña, edad, sexo y estatura se capturan una sola vez, al registrarse. | `AuthServlet`, `registro.jsp` |
| 2 | **Usuario único.** No pueden existir dos cuentas con el mismo nombre de usuario. | `UsuarioDAOImpl.existeUsername`, `UNIQUE` en la base |
| 3 | **Edad mínima de 15 años.** Edades menores no son válidas. | `ImcCalculatorServiceImpl.validarEdad`, `min="15"` en el formulario, `CHECK` en la base |
| 4 | **Estatura entre 1.00 m y 2.50 m.** Estaturas fuera del rango no son válidas. | `ImcCalculatorServiceImpl.validarEstatura`, `min`/`max` en el formulario, `CHECK` en la base |
| 5 | **Inicio de sesión obligatorio.** Sin sesión no se puede calcular el IMC ni ver el historial. | `AuthFilter` y comprobación en los servlets |
| 6 | **Solo masa corporal en el cálculo.** La estatura se toma del usuario en sesión. | `CalculadoraImcServlet` |
| 7 | **Masa corporal mayor a 0.** No se aceptan valores en 0 ni negativos. | `ImcCalculatorServiceImpl.validarMasaCorporal`, `CalculadoraImcServlet`, `CHECK` en la base |
| 8 | **Histórico por REST.** Los datos del historial se consumen de la base de datos mediante el servicio web. | `HistoricoRestService`, `historial.jsp` |

## Mensajes de error al usuario

| Situación | Mensaje |
|---|---|
| Campos vacíos en el registro | "Todos los campos del registro son obligatorios." |
| Edad o estatura no numéricas | "Edad o estatura con formato numérico inválido." |
| Edad menor a 15 | "No se permiten edades menores a 15 años." |
| Estatura fuera de rango | "La estatura debe estar en el rango de 1.0 m a 2.5 m." |
| Usuario repetido | "El nombre de usuario '...' ya está registrado. Elija otro." |
| Credenciales incorrectas | "Credenciales incorrectas. Verifique su usuario y contraseña." |
| Masa corporal vacía | "Debe ingresar el valor de su masa corporal." |
| Masa corporal con formato inválido | "La masa corporal ingresada tiene un formato no válido." |
| Masa corporal en 0 o negativa | "No se aceptan masas corporales en 0 o negativas." |
| Acceso sin sesión | Redirección a `login.jsp` |
