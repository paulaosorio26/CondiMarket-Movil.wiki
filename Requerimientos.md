## Requerimientos funcionales

| **Código** | **Descripción** | **Rol** | **Usuario Funcional** |
|------------|---------------|---------|----------------------|
| RF-001 | El usuario debe registrarse en la aplicación proporcionando su nombre, correo electrónico, contraseña, número de teléfono y dirección de entrega para crear una cuenta. | Usuario | Cliente |
| RF-002 | El usuario debe iniciar sesión en la aplicación ingresando su correo electrónico y contraseña o utilizando autenticación externa mediante OAuth 2.0. | Usuario | Cliente |
| RF-003 | El usuario debe recuperar su contraseña solicitando un enlace de restablecimiento que se enviará a su correo electrónico registrado. | Usuario | Cliente |
| RF-004 | El usuario debe editar su perfil modificando su nombre, número de teléfono, dirección de entrega y métodos de pago según sea necesario. | Usuario | Cliente |
| RF-005 | El usuario debe explorar el catálogo de productos y visualizar una lista de condimentos con imágenes, descripciones y precios. | Usuario | Cliente |
| RF-006 | El usuario debe filtrar y buscar productos ingresando términos clave o aplicando filtros por nombre, categoría o precio. | Usuario | Cliente |
| RF-007 | El usuario debe agregar productos al carrito seleccionando la cantidad deseada y registrando el ID del producto y la cantidad elegida. | Usuario | Cliente |
| RF-008 | El usuario debe modificar o eliminar productos del carrito actualizando la cantidad seleccionada o eliminando un producto específico. | Usuario | Cliente |
| RF-009 | El usuario debe realizar un pedido confirmando la compra, seleccionando una dirección de entrega y un método de pago, registrando el ID del usuario, lista de productos, dirección y método de pago. | Usuario | Cliente |
| RF-010 | El usuario debe consultar su historial de pedidos accediendo a una lista de compras anteriores con su estado correspondiente. | Usuario | Cliente |
| RF-011 | El usuario debe verificar el estado de su pedido ingresando a su historial y consultando el ID del pedido. | Usuario | Cliente |
| RF-012 | El usuario debe realizar un pago ingresando los datos de su tarjeta o seleccionando un método de pago previamente registrado, asociándolo al ID del pedido. | Usuario | Cliente |
| RF-013 | El sistema debe confirmar el pago validando la transacción con la pasarela de pago y actualizando el estado del pedido en la base de datos. | Sistema | Cliente |
| RF-014 | El sistema debe enviar notificaciones promocionales a los usuarios registrados con mensajes sobre ofertas y descuentos. | Sistema | Cliente |
| RF-015 | El usuario debe seleccionar un método de envío antes de confirmar su compra, registrando la opción elegida junto con la dirección de entrega. | Usuario | Cliente |
| RF-016 | El usuario debe consultar el estado de envío de su pedido ingresando a la sección de seguimiento y verificando la actualización en tiempo real. | Usuario | Cliente |
| RF-017 | El usuario debe calificar un producto asignando una puntuación de 1 a 5 estrellas y, opcionalmente, escribiendo un comentario sobre su experiencia. | Usuario | Cliente |
| RF-018 | El administrador debe gestionar las opiniones de los usuarios respondiendo comentarios o reportando aquellos que sean inapropiados. | Administrador | Administrador de plataforma |

## Requerimientos no funcionales 

| **Código**  | **Descripción** | **Rol** | **Usuario Funcional** |
|------------|---------------|---------|----------------------|
| RNF-001 | La aplicación debe contar con una interfaz intuitiva y fácil de navegar para que los usuarios puedan realizar compras sin complicaciones. | Sistema | Cliente |
| RNF-002 | El sistema debe responder rápidamente a las acciones del usuario, asegurando que la carga de productos y el procesamiento de pedidos no superen los 3 segundos. | Sistema | Cliente |
| RNF-003 | El sistema debe cifrar la información personal y financiera de los usuarios utilizando protocolos de seguridad para proteger los datos sensibles. | Sistema | Cliente |
| RNF-004 | La arquitectura del sistema debe ser escalable para soportar el crecimiento de la base de usuarios y pedidos sin afectar el rendimiento. | Sistema | Administrador de plataforma |
| RNF-005 | El sistema debe estar disponible 24/7 con mecanismos de respaldo y recuperación ante fallos para garantizar su operatividad en todo momento. | Sistema | Administrador de plataforma |
| RNF-006 | La aplicación debe ser compatible con dispositivos Android e iOS, garantizando una experiencia uniforme en ambas plataformas. | Sistema | Cliente |
| RNF-007 | El código del sistema debe ser modular, documentado y mantenible para facilitar futuras actualizaciones y mejoras sin afectar su estabilidad. | Sistema | Desarrollador |

