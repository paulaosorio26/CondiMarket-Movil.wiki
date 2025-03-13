# Identificación

| Campo            | Información                                         |
|------------------|-----------------------------------------------------|
| Autor            | @Giselle - 12/03/2025                                 |
| Nombre           | Registrar usuario                                  |
| Descripción      | El usuario puede registrarse en la aplicación proporcionando su nombre, correo, contraseña, teléfono y dirección. Al registrarse, recibirá un correo de confirmación. |
| Datos entrada    | Nombre, Correo, Contraseña, Teléfono, Dirección    |
| Datos salida     | Confirmación de registro, correo de confirmación   |
| Actor            | Usuario                                            |
| Requerimiento base | RF-001                                           |
| Precondiciones   | N/A                                                 |
| Postcondiciones  | Usuario registrado correctamente, correo de confirmación enviado |
| Mockup           | N/A                                                 |

# Flujo

| Actor  | Sistema |
|--------|---------|
| 1. El usuario accede a la pantalla de registro | |
| 2. El usuario ingresa su nombre, correo, contraseña, teléfono y dirección | |
| 3. El sistema valida los datos ingresados: nombre, correo, contraseña, teléfono y dirección | |
| 4. Si los datos son válidos, el sistema registra al usuario en la base de datos y genera un correo de confirmación | |
| 5. El sistema muestra un mensaje de éxito al usuario indicando que su cuenta ha sido registrada correctamente | |
| 6. El sistema envía un correo de confirmación al usuario | |

# Excepciones

| Paso | Solución |
|------|----------|
| 3. El correo ingresado no es válido o ya está registrado | El sistema muestra un mensaje de error indicando que el correo debe ser válido y único. |
| 3. La contraseña no cumple con los requisitos de seguridad | El sistema muestra un mensaje de error indicando que la contraseña debe cumplir con los requisitos mínimos de seguridad. |
| 3. El teléfono ingresado tiene un formato incorrecto | El sistema muestra un mensaje de error indicando que el teléfono debe tener el formato adecuado. |
| 3. El nombre o dirección están vacíos | El sistema muestra un mensaje de error indicando que el nombre o la dirección no deben estar vacíos. |
| 4. Error en el proceso de registro en la base de datos | El sistema muestra un mensaje de error indicando que ocurrió un error durante el registro. |
| 6. El correo de confirmación no puede enviarse | El sistema muestra un mensaje de error indicando que no se pudo enviar el correo de confirmación. |
