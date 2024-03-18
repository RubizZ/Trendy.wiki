# 1\. INTRODUCCIÓN

Este documento de Especificación de Requisitos del Software (SRS) sirve para definir de manera detallada los requisitos del sistema que se va a desarrollar. Contiene información sobre las funciones específicas que la aplicación debe realizar, los requisitos de rendimiento, restricciones, técnicas, seguridad y otros aspectos clave para guiar el diseño y la implementación de un sistema de Software.

## 1.1. PROPÓSITO

El documento de la SRS tiene como propósito principal definir y documentar de manera clara y detallada las necesidades y expectativas para el desarrollo de un proyecto.

Nuestra aplicación pretende ofrecer una gran variedad de productos, más exclusivos o menos, a cualquier cliente, de una manera eficiente.

Algunos de los propósitos clave serían: definición de funcionalidades, identificación de requisitos técnicos, descripción de la interfaz de usuario, requisitos de seguridad y privacidad, gestión de contenidos, criterios de aceptación, entre otros.

El documento va dirigido tanto al personal involucrado en el desarrollo del proyecto, como a los usuarios que vayan a disfrutar de los servicios que se ofrecen con la aplicación.

## 1.2. ALCANCE

El alcance de nuestra aplicación define los límites y las características que están incluidas en el desarrollo de la misma.

Trendy se define como una tienda online de ropa, en la que destacamos que vendemos productos de alta gama y calidad, que serán llamados productos exclusivos.

También añadimos a nuestra aplicación la función de poder reservar estos productos antes de que salgan a la venta oficialmente. Los demás productos se podrán añadir al carrito o a favoritos para tener un seguimiento de ellos más tarde o poder comprarlos directamente.

También nuestra tienda destaca por la posibilidad de buscar productos gracias a un buscador basado en filtros y categorías en los que reduciremos hasta el máximo para encontrar el producto idóneo para cada persona.

## 1.3. DEFINICIONES, ACRÓNIMOS Y ABREVIATURAS

Algunas palabras y abreviaturas que hemos empleado y emplearemos en este documento, y que hemos considerado necesarias definir son las siguientes:

· **SRS** - Especificación de Requisitos del Software (_Software Requirements Specification_).

· **IEEE** - _Institute of Electrical and Electronics Engineers_.

· **Log in** - Iniciar sesión.

· **Java** \- Es un lenguaje de programación ampliamente utilizado para codificar aplicaciones web.

· **SQL** - (Structured Query Language) Lenguaje de dominio usado para el diseño y gestión de sistemas de bases de datos.

## **1.4.** **REFERENCIAS**

Para la realización del documento, hemos tomado referencias de otras fuentes.

En primer lugar, hemos utilizado el modelo en formato IEEE STD. 830-1998, que es una herramienta importante en el desarrollo de software que ayuda a establecer expectativas claras, facilita la colaboración entre desarrolladores y clientes, y proporciona una base sólida para el desarrollo y la evaluación del software.

\- <https://www.fdi.ucm.es/profesor/gmendez/docs/is0809/ieee830.pdf>

## **1.5.** **VISIÓN GENERAL DEL DOCUMENTO**

El documento está dividido en tres apartados:

- El primer apartado se centra en la introducción, tanto del documento como del proyecto. Se presenta la finalidad de la SRS, y una visión general del proyecto. También se definen los tecnicismos que se emplean durante el desarrollo del documento, y las referencias que remiten a páginas u otros documentos.
- El segundo apartado se ocupa de la descripción general del sistema, así como del desarrollo de las funciones y restricciones del proyecto.
- El tercer apartado contiene los requisitos específicos, que describen comportamientos externos del sistema, perceptibles por parte de los usuarios, operadores y otros sistemas. Incluye interfaces externas, requisitos de rendimiento, restricciones de diseño y atributos de sistema.

# **2.** **DESCRIPCIÓN GENERAL**

A continuación, se introducen las ideas generales sobre la red social _Trendy._

## 2.1. PERSPECTIVA DEL PRODUCTO

El producto se describe como un software independiente, que solamente requiere de sus propios recursos y un sistema operativo sobre el que ser ejecutado. Dicho sistema operativo tendrá compatibilidad con el lenguaje de programación Java.

_Trendy_ busca expandir su base de datos de usuarios (implementada con el lenguaje SQL) incorporando nuevas funcionalidades y mejoras continuas en respuesta a los comentarios de sus participantes.

Este producto se desarrollará a través de una interfaz gráfica, con la que se podrá interactuar mediante dispositivos iOS, Android y Windows. Será necesario establecer una conexión red para hacer uso de la aplicación.

## 2.2. FUNCIONES DEL PRODUCTO

Algunas de las funciones específicas de la aplicación se podrían desglosar en las siguientes categorías:

- **Gestión de usuarios:** Registro y autenticación de clientes, además de visualización de perfil y modificación de datos de usuario.
- **Buscador:** Acceso a los artículos en venta/expuestos para reserva por medio de las categoría generales o de filtros específicos
- **Cesta de la compra:** Cesta virtual en la que almacenar artículos que el usuario va a comprar
- **Sistema de reservas:** Sistema por el cual un usuario con cierto nivel de suscripción puede reservar un artículo exclusivo para comprarlo antes del dia de salida
- **Sistema de suscripciones:** Sistema que permite dar privilegios a usuarios que tengan una membresía activa
- **Administrador de pedidos:** Acceso a pedidos para, rastrearlos, cancelarlos, reservarlos, o visualizarlos

## 2.3. CARACTERÍSTICAS DE LOS USUARIOS

Nuestro sistema cuenta con dos tipos de usuarios:

- Cliente “invitado”: este tipo de cliente se refiere a cualquier persona que quiere navegar a través de Trendy pero no desea registrarse. Tendrá acceso a las funcionalidades básicas de la aplicación: buscar productos y añadir a la cesta. Si desea realizar un pago se le solicitará registrarse.
- Cliente registrado: se refiere a cualquier persona que se ha registrado en Trendy. Este tipo de clientes se divide en dos categorías, los clientes estándar y los clientes premium.
  - Cliente estándar: es un cliente que únicamente se ha registrado en la aplicación. Este cliente tendrá las funcionalidades de un cliente “invitado”, pero además podrá completar el pago de pedidos.
  - Cliente premium: se llama así a un cliente registrado que además ha pagado una suscripción premium en Trendy. Esto le permitirá, en adición a las funcionalidades que ya tiene un cliente registrado estándar, realizar reservas sobre productos exclusivos antes de que estos salgan a la venta, teniendo así prioridad sobre el resto de clientes a la hora de comprar estos productos más limitados.
- Administradores: encargados de gestionar el stock de la tienda y las reservas realizadas para controlar el número de unidades que necesita Trendy para satisfacer a todos sus clientes premium. Para ello se requiere un alto conocimiento sobre implementación de algoritmos y lenguajes de programación, como Java.

## 2.4. RESTRICCIONES

Es importante considerar diversas restricciones que pueden afectar al desarrollo y el funcionamiento de la aplicación.

- **Lenguaje de programación:** nuestro proyecto utilizará Java para la creación de la aplicación, y SQL para el desarrollo de bases de datos.
- **Restricciones de Software**: especificaciones sobre los sistemas operativos y las versiones de Software compatibles con _Trendy._ En nuestro caso, se trataría de dispositivos iOS, Android y Windows. Además, será necesario establecer una conexión red para hacer uso de la aplicación.
- **Requisitos de habilidad**: los administradores y desarrolladores deberán tener un alto conocimiento de los lenguajes de programación empleados.
- **Seguridad y privacidad**: restricciones en la recopilación, almacenamiento y procesamiento de datos de usuario para garantizar la seguridad y la privacidad.
- **Políticas de la empresa:** reglas y principios que _Trendy_ establece para regular el uso de la aplicación y la conducta de los usuarios (condiciones de uso, normas sobre el contenido a compartir en la aplicación, reglas de interacción entre usuarios, sanciones y suspensiones de cuentas, etc)

## 2.5. SUPUESTOS Y DEPENDENCIAS

Los supuesto incluyen una conexión a internet continua y estable para no provocar pérdidas de datos. Es imprescindible que que Trendy tenga un software y hardware que permita la ejecución de la aplicación, así como dispositivos compatibles para ejecutar la aplicación de manera adecuada, aparte de bases de datos que guarden la información acerca del sistema, como medidas de seguridad de datos sólidas para proteger la información personal y financiera de los usuarios, como los datos de tarjetas de crédito o direcciones de envío.

En las dependencias del sistema de Trendy podemos encontrar dependencias con proveedores y distribuidores para obtener los productos que se muestran en la plataforma, además de la dependencia del servicio de envío para entregar los productos comprados por los usuarios. Aparte de esas dependencias, encontramos la dependencia de la tecnología de desarrollo, como lenguajes de programación, herramientas de desarrollo, así como actualizaciones y mantenimiento.

## 2.6. REQUISITOS FUTUROS

En un futuro, _Trendy_ podría pasar a ofrecer una mayor variedad de productos. No solo artículos de moda, sino un nuevo abanico de categorías como juguetes, decoración de hogar, tecnología, etc. La implementación necesaria de los subsistemas sería bastante similar, pero ampliada a las nuevas categorías. Además, Trendy podría ofrecer nuevas suscripciones de pago que ofrezcan nuevas funcionalidades útiles, de las cuales solo se podrá disfrutar pagando estas suscripciones.

# **3\. REQUISITOS ESPECÍFICOS**

En esta sección vamos a profundizar sobre nuestra aplicación, explicando los detalles de nuestra interfaz, funciones y sistema

## 3.1. INTERFACES EXTERNAS

Las interfaces externas incluyen la forma de interactuar del sistema con componentes externos. Es la parte visual de la tienda online que los usuarios utilizan para interactuar con esta. Debe ser clara y sencilla de usar para atraer a nuevos usuarios y facilitar su permanencia.

En todo momento en la parte inferior de la página se mostrarán los cuatro botones que permitirán navegar por la web al usuario (perfil, cesta, favoritos, categorías).

- **Interfaz sección perfil:** será la interfaz que se le muestre al usuario nada más abrir la aplicación. En caso de que el usuario no esté registrado, se mostrarán dos botones para iniciar sesión o para registrarse. En caso de que el usuario haya iniciado sesión, se mostrará su perfil incluyendo sus datos personales y también la opción de modificar los mismos. En la parte inferior se encuentran unos botones para enviar sugerencias, actualizar la suscripción y ver sus pedidos.
- **Interfaz inicio sesión:** se mostrarán los campos del correo electrónico, la contraseña y el botón de inicio de sesión. En caso de que los datos no coincidan se pondrá en rojo y se dará una nueva oportunidad.
- **Interfaz registro:** se mostrarán los campos de correo electrónico, contraseña, confirmar contraseña, nombre y apellidos, fecha de nacimiento, sexo, país, tipo de cuenta (estándar o premium) y en el caso de que la cuenta sea premium un espacio para poner los datos bancarios, y botón de registro.
- **Interfaz sugerencias:** se muestra un cuadro de texto con el asunto y otro en el que el usuario podrá exponer su sugerencia y en la parte inferior un botón de enviar.
- **Interfaz actualizar suscripción:** se mostrará el tipo de cuenta actual y la opción de cambio a la otra junto a una breve descripción de estas. En caso de que se elija suscripción premium el usuario tendrá que elegir entre las dos existentes y se abrirá un cuadro para introducir los datos bancarios.
- **Interfaz sección favoritos:** aparecerá la lista de productos que han sido añadidos a favoritos y a la derecha de estos un botón para eliminarlos de esta lista. Se podrá acceder al producto pinchando sobre este.
- **Interfaz ver mis pedidos:** se mostrarán los pedidos realizados por el usuario (en caso contrarió se mostrará “No se han realizado pedidos”). Después de que el usuario seleccione el pedido del que quiere hacer la devolución, se mostrará su estado de entrega (preparando, en curso, entregado) y el listado de productos junto con la opción de realizar una devolución y la posterior confirmación de esta acción.
- **Interfaz sección categorías:** se mostrarán las categorías generales (mujer, hombre, exclusivos y rebajas) a partir de los cuales se podrá acceder a subcategorías pinchando sobre estas y se mostrarán listas de los productos de cada categoría. En la parte superior derecha se encuentra un botón para filtrar las listas y así reducirlas aún más. Tras hacer click en él, se mostrarán varias opciones de filtro tales como talla, color, largo de la manga, estampado…
- **Interfaz sección producto:** tras hacer click sobre un producto de la lista de categorías, se mostrará una breve descripción de este y se dará la opción de escoger talla, número de unidades y añadir el producto a la cesta o añadirlo a favoritos (será necesario tener la sesión iniciada, en caso contrario se dará la opción de iniciar sesión o registrarse). En caso de que sea un producto exclusivo, también aparecerá la fecha de salida a la venta y la opción de reserva si aún no ha salido (opción únicamente válida si el usuario tiene cuenta premium y ha iniciado sesión, en caso contrario se ofrecerá la opción de actualizar el estado de la cuenta a premium)
- **Interfaz sección cesta:** puede incluir dos partes, apareciendo primero la lista de productos reservados (solo para usuarios premium) y debajo la lista de productos estándar que han sido añadidos a la cesta. A la derecha de cada producto hay una casilla para eliminar el producto de la cesta (aparecerá un mensaje de confirmación) y otro con el que se pueden marcar los productos que se van a comprar, en la parte superior de la interfaz una casilla de seleccionar todos. Una vez se ha seleccionado al menos un producto se podrá comenzar con el pago mediante el botón en la parte inferior derecha “comprar” (en caso de que no haya iniciado sesión se mostrará la interfaz de inicio de sesión o registro).
- **Interfaz pago:** se pedirán los datos del comprador tales como su dirección, nombre y apellidos y código postal. Después podrá introducir sus datos bancarios y finalmente pulsar el botón de la zona inferior derecha de “finalizar compra”.

## 3.2. FUNCIONES

**MÓDULO AUTENTICACIÓN:**

**CASO DE USO: REGISTRO DE NUEVO USUARIO**

**Objetivo en contexto:** un nuevo usuario se registra en la base de datos de _Trendy_.

**Precondición:** El correo electrónico del usuario no debe existir previamente en la base de datos de Trendy.

**Postcondición:** Se actualiza la base de datos con los datos del nuevo usuario.

**Actores:** usuario.

**Secuencia normal:**

1. El usuario introduce los datos necesarios para el registro.
2. Se comprueba que los datos introducidos cumplan los requisitos.
3. Se completa el registro del nuevo usuario en Trendy

![image](https://github.com/RubizZ/IS2-Trendy/assets/45830465/12304fc6-baaa-4ff1-8092-a8e8628c1259)

**CASO DE USO: BAJA DE UN USUARIO**

**Objetivo en contexto:** un usuario desea eliminar su cuenta registrada en la base de datos de _Trendy_.

**Precondición:** La cuenta que se desea dar de baja debe estar previamente registrada.

**Postcondición:** Se actualiza la base de datos eliminando la cuenta del usuario.

**Actores:** usuario.

**Secuencia normal:**

1. Se elimina la cuenta del usuario
2. Se le muestra al usuario _Trendy_ en modo invitado

**CASO DE USO: LOG IN**

**Objetivo en contexto:** un usuario inicia sesión en _Trendy_ para poder acceder a todos los servicios que ofrece la aplicación a usuarios registrados.

**Precondición:** El usuario debe tener ya una cuenta registrada en _Trendy_

**Postcondición:** El usuario puede realizar las funcionalidades de cliente registrado.

**Actores:** usuario.

**Secuencia normal:**

1. Se muestra la interfaz de inicio de sesión.
2. Se proporcionan los datos solicitados en la interfaz. Si se proporcionan datos incorrectos se deben volver a introducir hasta que sean correctos.
3. Se inicia la sesión del usuario

![diagrama_act_log_in](https://github.com/RubizZ/IS2-Trendy/assets/45830465/1385261e-2919-4dcc-aa65-71a4fde5e60f)

**CASO DE USO: CAMBIAR CONTRASEÑA**

**Objetivo en contexto:** permite a un usuario cambiar la contraseña de acceso a su cuenta

**Precondición:**

**Postcondición:**

**Actores:** usuario, sistema, base de datos.

**Secuencia normal:**

1. El usuario manda un email y una contraseña al sistema
2. El sistema actualiza la contraseña asociada al email dado por el usuario en la base de datos
3. Manda el mensaje devuelto por la base de datos en relación a la ejecución de la operación en la misma (exito/error)

**MÓDULO USUARIO:**

**CASO DE USO: MODIFICACIÓN DE DATOS**

**Objetivo en contexto:** un usuario desea modificar sus datos personales registrados en la base de datos de _Trendy_

**Precondición:** El usuario debe tener ya una cuenta registrada en _Trendy_

**Postcondición:** Los datos del usuario quedan actualizados en la base de datos de _Trendy_

**Actores:** usuario.

**Secuencia normal:**

1. El usuario se encuentra en la interfaz sección perfil para modificar sus datos
2. El usuario cambia los datos que desea actualizar
3. Se actualiza la base de datos con los nuevos datos
4. La interfaz sección perfil de ese usuario se muestra actualizada

**CASO DE USO: ADQUIRIR/ACTUALIZAR SUSCRIPCIÓN**

**Objetivo en contexto:** un usuario desea cambiar la membresía perteneciente a su cuenta

**Precondición:** El usuario debe tener ya una cuenta registrada en _Trendy_

**Postcondición:** Al usuario se le ha aplicado el cambio correspondiente en la base de datos

**Actores:** usuario, sistema, base de datos.

**Secuencia normal:**

1. El usuario manda al sistema la suscripción que quiere adquirir o a la que quiere cambiarse (en caso de tener ya una suscripción activa)
2. El sistema manda al usuario una confirmación del pago de la suscripción (si tiene una activa se le reembolsa la diferencia de precios)
3. El usuario paga la suscripción
4. Se actualiza la suscripción asociada al usuario dado en la base de datos

![image](https://github.com/RubizZ/IS2-Trendy/assets/45830465/50f223c1-b32e-41ed-9f35-03324392bde8)

**CASO DE USO: CANCELAR SUSCRIPCIÓN**

**Objetivo en contexto:** un usuario desea cancelar la membresía perteneciente a su cuenta

**Precondición:** El usuario debe tener ya una cuenta registrada en _Trendy y tener un estatus de usuario premium (tener una suscripción activa)_

**Postcondición:** Al usuario se le ha aplicado el cambio correspondiente en la base de datos

**Actores:** usuario, sistema, base de datos.

**Secuencia normal:**

1. Se cancela el pago recurrente sujeto a la suscripción activa que tiene el usuario
2. Se elimina la suscripción del usuario y se cambia el tipo de usuario de usuario premium a usuario estándar en la base de datos

**MÓDULO BÚSQUEDA:**

**CASO DE USO: CATEGORÍAS Y FILTRAR**

**Objetivo en contexto:** reduce la cantidad de productos que se muestran al usuario según el tipo de producto en el que está interesado.

**Precondición:** el usuario se encuentra en la interfaz de la sección categorías.

**Postcondición:** se mostrará una lista reducida de los productos seleccionados por el usuario mediante filtros o selección de categorías.

**Actores:** usuario

**Secuencia normal:**

1. El usuario se encuentra con una serie de categorías que puede seleccionar para ir ajustándose más a lo que desea buscar.
2. También puede aplicar filtros tales como talla, color, longitud de manga… con los cuales se reducirá aún más la lista de productos que se le mostrará.
3. Se muestra la lista de productos según lo que ha seleccionado
4. El usuario puede pinchar en el producto para verlo en más detalle.

**MÓDULO VENTAS:**

**CASO DE USO: GUARDAR ARTÍCULO EN FAVORITOS**

**Objetivo en Contexto:**

Guardar artículos específicos como favoritos para acceder fácilmente a ellos en el futuro.

**Precondición:**

El usuario ha iniciado sesión en la aplicación.

**Postcondición:**

El artículo seleccionado se guarda correctamente en la lista de favoritos del usuario.

**Actores:**

Usuario registrado.

**Secuencia Principal:**

1. El sistema verifica permisos y guarda el artículo.
2. Se confirma el guardado como favorito.
3. El usuario puede acceder a su lista de favoritos en cualquier momento.

**CASO DE USO: ELIMINAR ARTÍCULO DE FAVORITOS**

**Objetivo en Contexto:**

Eliminar artículos específicos, que previamente habían sido seleccionados como favoritos, de la lista de favoritos .

**Precondición:**

El usuario ha iniciado sesión en la aplicación y el artículo que desea eliminar está en la lista de favoritos.

**Postcondición:**

El artículo seleccionado se elimina correctamente de la lista de favoritos del usuario.

**Actores:**

Usuario registrado.

**Secuencia Principal:**

1. El sistema verifica permisos y elimina el artículo de la lista de favoritos.
2. Se confirma la eliminación como favorito.

**CASO DE USO: AÑADIR AL CARRITO/CESTA**

**Objetivo en contexto:**

añadir un producto específico al carrito/cesta de compra

**Precondición:**

La persona está en la página del producto que desea agregar al carrito.

**Postcondición:**

El producto seleccionado se ha añadido correctamente al carrito de compra del usuario.

**Actores:**

Usuario (no hace falta que esté registrado)

**Secuencia normal:**

1. El sistema agrega el producto seleccionado al carrito de compra del usuario.
2. El sistema muestra una confirmación al usuario de que el producto se ha agregado correctamente al carrito.
3. El usuario puede optar por continuar comprando o revisar el carrito para finalizar la compra.

**CASO DE USO: ELIMINAR ARTÍCULO DEL CARRITO/CESTA**

**Objetivo en contexto:**

Eliminar un producto específico del carrito/cesta de compra

**Precondición:**

El artículo que se desea eliminar debe haber sido añadido al carrito con anterioridad.

**Postcondición:**

El producto seleccionado se elimina correctamente del carrito de compra del usuario.

**Actores:**

Usuario (no hace falta que esté registrado)

**Secuencia normal:**

1. El sistema elimina el producto seleccionado del carrito de compra del usuario.
2. El sistema muestra una confirmación al usuario de que el producto se ha eliminado correctamente del carrito.

**CASO DE USO: CAMBIAR UNIDADES DE UN ARTÍCULO**

**Objetivo en contexto:** modificar la cantidad de unidades de un artículo añadidas a la cesta.

**Precondición**: es necesario que el usuario haya añadido al menos un artículo a la cesta (el que desea modificar).

**Postcondición**: se actualizarán el número de unidades de un artículo que el usuario ha añadido a la cesta.

**Actores**: usuario

**Secuencia normal:**

1. El usuario selecciona de la cesta el producto que desea modificar
2. Aumenta/disminuye la cantidad de unidades que el usuario tiene añadidas a la cesta de un producto

**CASO DE USO: COMPRAR**

**Objetivo en contexto:** realizar la compra de uno o varios artículos.

**Precondición:** Es necesario que el usuario haya añadido con anterioridad dichos artículos a la cesta.

**Postcondición:** Se actualiza la base de datos y se envía una confirmación de la compra.

**Actores:** usuario.

**Secuencia normal:**

1. Disminuye la cantidad indicada del stock de los artículos comprados.
2. En el apartado de mis pedidos, se añade el nuevo pedido como “pagado y en proceso”.
3. Se muestra un mensaje de confirmación al usuario.

**CASO DE USO: RESERVAR UN ARTÍCULO**

**Objetivo en contexto:** realizar la reserva de un artículo exclusivo.

**Precondición:** El usuario se ha registrado previamente en _Trendy_ y ha adquirido una suscripción premium que le permite reservar artículos

**Postcondición:** El cliente ha sido añadido a la lista de reservas del artículo deseado.

**Secuencia normal:**

1. El usuario solicitará la reserva de un artículo exclusivo antes de su fecha de lanzamiento.
2. Se añade al usuario a una lista de reservas del artículo, que será procesada una vez llegue la fecha de venta del artículo
3. Se informa al usuario de que la reserva se ha realizado correctamente.
4. Cuando llegue el día de salida del artículo se informará al cliente de si puede comprar el artículo o ha quedado en lista de espera.

**CASO DE USO: RESERVA EXPIRADA**

**Objetivo en contexto:** actualizar el sistema cuando una reserva llega a su tiempo limite

**Precondición:** Es necesario que el tiempo de la reserva del producto exclusivo haya expirado su tiempo límite.

**Postcondición:** Se actualiza la base de datos y la lista de reservas del producto, y se envía un mensaje de reserva expirada.

**Actores:** usuario.

**Secuencia normal:**

1. Se elimina la reserva de la base de datos.
2. Aumenta el stock del producto.
3. El primer usuario de la lista de reservas que no pudo realizar la reserva de este artículo por falta de stock será notificado y se le dará la posibilidad de realizar la reserva.
4. Se actualiza la lista de reservas.
5. Se muestra un mensaje de cancelación al usuario.

**CASO DE USO: DEVOLVER PEDIDO**

**Objetivo en contexto:** realizar la devolución de un pedido.

**Precondición:** es imprescindible que el usuario haya realizado el pedido a devolver

**Postcondición:** se actualiza la base de datos y se muestra un mensaje de confirmación de la devolución al usuario

**Actores:** usuario

**Secuencia normal:**

1. Se aumenta el stock de los artículos devueltos
2. Se actualiza la información de “mis pedidos” marcando el pedido como “devuelto”
3. Se muestra al usuario un mensaje de confirmación de la devolución de los artículos del pedido

![image](https://github.com/RubizZ/IS2-Trendy/assets/45830465/6e24e332-da73-4cfd-bf64-fd7903c5a0c6)

**CASO DE USO: CANCELAR RESERVA**

**Objetivo en contexto:** realizar la cancelación de una reserva

**Precondición:** el usuario premium ha tenido que realizar la reserva que quiere cancelar

**Postcondición:** se actualiza la base de datos y se muestra un mensaje de confirmación de la cancelación al usuario

**Actores:** usuario

**Secuencia normal:**

1. Se elimina la reserva de la base de datos
2. Se aumenta el stock del artículo reservado
3. El primer usuario de la lista de reservas que no pudo realizar la reserva de este artículo por falta de stock será notificado y se le dará la posibilidad de realizar la reserva.
4. La lista de reservas se actualiza.
5. Se muestra un mensaje de confirmación al usuario.

**MÓDULO SUGERENCIAS**

**CASO DE USO: SUGERENCIAS**

Precondición: el cliente ha debido de iniciar sesión y tener acceso a la función de realizar sugerencias dentro de la aplicación.

Postcondición: la sugerencia ha de quedar registrada en la base de datos.

Secuencia normal:

1. El usuario accede a la sección de “Sugerencias” dentro de la aplicación.
2. El sistema muestra un formulario donde el cliente puede ingresar su sugerencia, pudiendo incluso adjuntar fotos, o cualquier tipo de información que pueda ser relevante para la sugerencia.
3. El cliente envía la sugerencia, siendo almacenada en la base de datos.
4. El sistema manda un mensaje de confirmación acerca de que se ha realizado la sugerencia correctamente.

**CASO DE USO: AÑADIR VALORACIÓN**

Precondición: el usuario debe de tener cuenta y haber comprado el producto que va a valorar.

Postcondición: actualizar la base de datos y se muestra un mensaje de confirmación por añadir la valoración

Actores: usuario.

Secuencia normal:

1. El cliente accede a la sección “Mis pedidos” dentro de la aplicación.
2. El sistema muestra una opción para agregar una valoración sobre el producto seleccionado.
3. El cliente proporciona una valoración que consiste en una calificación numérica en forma de estrellas de 1 al 5.
4. El cliente confirma la valoración.
5. El sistema registra la valoración asociada al producto en la base de datos.
6. El sistema actualiza la visualización del producto para reflejar la nueva valoración.
7. El sistema muestra un mensaje de confirmación que ha sido agregada correctamente.

**CASO DE USO: ELIMINAR VALORACIÓN**

Precondición: el usuario ha de haber iniciado sesión, aparte de haber comprado el producto del cual queremos eliminar la valoración.  
Postcondición: esta valoración tiene que ser eliminada de la base de datos.

Actores: usuarios.

Secuencia normal:

1. El usuario accede al apartado de “Mis pedidos” seleccionando el cual se quiere eliminar la valoración.
2. El usuario elige la opción de eliminar la valoración.
3. El sistema elimina la valoración de la base de datos y confirma la eliminación de la valoración, mostrando un mensaje de confirmación indicando que la valoración ha sido eliminada exitosamente.

## 3.3. REQUISITOS DEL RENDIMIENTO

La tienda online necesita estar diseñada de tal forma que esté adaptada a un grandísimo número de usuarios que pueden estar en línea a la vez. Además, es necesario disponer de una gran base de datos que no se sature a causa del gran número posible de usuarios que opten por reservar uno de nuestros productos exclusivos. Es vital que funcione eficazmente y que no conciba tiempos de carga altos para el usuario.

## 3.4. REQUISITOS LÓGICOS DE LA BASE DE DATOS

Entidad usuario:

Nombre de usuario

Tipo de cuenta (estándar / premium)

Email

Contraseña

Género

País

Número de teléfono

Fecha de nacimiento

Nombre completo

Nombre

Apellidos

Favoritos

Cesta

Pedidos

Usuario estándar

Usuario premium

Tipo suscripción (premium / prime)

Fecha de suscripción

Artículos reservados

Entidad artículo

ID artículo

Tipo artículo (exclusivo / estándar)

Categoría

Color

Precio

Stock

Artículos exclusivos

Fecha lanzamiento

Entidad reserva

ID reserva

Usuario premium solicitante

Artículo/s reservado/s

Fecha de reserva

Fecha de expiración

Entidad pedido

ID Pedido

Usuario asociado

Artículo/s pedido/s

Estado

**Relaciones:**

|     | Usuario estándar | Usuario premium | Artículo estándar | Artículo exclusivo | Reserva | Pedido |
| --- | --- | --- | --- | --- | --- | --- |
| Usuario estándar |     |     | Puede verlos en sus categorías |     |     | Un usuario estándar puede realizar uno, varios, o ningún pedido |
| --- | --- |     | --- | --- | --- | --- | --- |
| Usuario premium | Puede verlos en sus categorías |     | Un usuario premium puede realizar una reserva, varias o ninguna | Un usuario premium puede realizar uno, varios, o ningún pedido |
| --- | --- |     | --- | --- | --- | --- | --- |
| Artículo estándar | Se muestra en sus categorías |     |     |     |     | Puede ser contenido en un pedido, varios o ninguno mientras haya stock. |
| --- | --- |     | --- |     | --- | --- | --- | --- |
| Artículo exclusivo |     | Se muestra en sus categorías | Los artículos exclusivos pueden ser reservados. El mismo artículo puede ser reservado en varias ocasiones mientras haya stock disponible. | Puede ser contenido en un pedido, varios o ninguno mientras haya stock. |
| --- | --- | --- | --- | --- | --- | --- |
| Reserva |     | Siempre es realizada por un usuario premium |     | Una reserva siempre contiene al menos un artículo exclusivo |     | Puede haber uno o varios artículos reservados en los pedidos siempre que ya hayan salido a la venta |
| --- | --- | --- | --- | --- | --- | --- |
| Pedido | Siempre realizado por un usuario |     | Siempre contiene uno o varios artículos |     | Puede contener uno, varios, o ningún artículo reservado siempre que hayan salido a la venta |     |
| --- | --- |     | --- |     | --- | --- | --- | --- |

## 3.5. RESTRICCIONES DE DISEÑO

- Restricción de seguridad y privacidad: sirve para garantizar la seguridad y privacidad de los datos personales de acuerdo con las regulaciones de privacidad como GDPR (Reglamento General de Protección de Datos) u otras leyes locales de protección de datos.
- Restricción de escalabilidad: se debe diseñar la aplicación para que sea escalable a medida que aumente el número de usuarios y artículos para que siempre se mantenga un rendimiento óptimo incluso con un crecimiento significativo de la base de datos.
- Restricción de interfaz de usuario responsiva: se debe asegurar que la interfaz de usuario sea intuitiva y sirva para diferentes dispositivos y tamaños de pantalla para que la experiencia sea constante y atractiva
- Restricción de búsqueda eficiente: es importante desarrollar un potente sistema de búsqueda que permita a los usuarios buscar de forma rápida y precisa productos y categorías en función de la relevancia de los resultados.

## 3.6. ATRIBUTOS DEL SISTEMA SOFTWARE

El software debe responder a las expectativas de los usuarios, y debe garantizar un funcionamiento eficiente para el desarrollo de la aplicación. Algunos atributos del sistema software deben ser:

- Eficiencia: capacidad del sistema para realizar operaciones de manera eficiente, utilizando recursos como la CPU, memoria y ancho de banda de manera óptima.
- Fiabilidad: el sistema debe ser capaz de realizar sus funciones sin fallos, y asegurar al usuario una experiencia fiable.
- Seguridad: medidas implementadas para garantizar la integridad de los datos, la privacidad del usuario y prevenir amenazas cibernéticas.
- Funcionalidad: los usuarios deben poder interactuar con la aplicación de manera sencilla, incluyendo la interfaz de usuario, navegación y experiencia general.
- Mantenimiento: el software debe mantenerse, actualizarse y mejorarse con facilidad, sin afectar negativamente a su funcionamiento.
- Escalabilidad: capacidad del sistema para adaptarse y poder manejar un aumento significativo en la carga de usuarios o datos, sin comprometer el rendimiento.