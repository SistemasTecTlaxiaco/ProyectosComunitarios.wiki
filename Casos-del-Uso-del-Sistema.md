

| **RF-01**                     | Registro de Proyecto                                                                                                             |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**        | OBJ–01 Gestionar la información de cada proyecto                                                                            |
| **Requisitos asociados**       | RI–01 Información del proyecto                                                                                               |
| **Descripción**               | El sistema deberá comportarse tal como se describe en el siguiente caso de uso cuando alguien solicite registrar un nuevo proyecto. |
| **Precondición**              | El usuario debe estar autenticado en el sistema y tener los permisos necesarios para crear un proyecto.                     |
| **Paso 1**                    | El usuario solicita al sistema comenzar el proceso de alta de un nuevo proyecto.                                            |
| **Paso 2**                    | El sistema solicita los siguientes datos del nuevo proyecto: nombre, descripción, objetivo, presupuesto, fecha de inicio y fecha de culminación. |
| **Paso 3**                    | El usuario proporciona los datos requeridos.                                                                                |
| **Paso 4**                    | El sistema verifica que la información es válida (ej. fechas, presupuesto).                                                 |
| **Paso 5**                    | Si los datos son válidos, el sistema almacena la información y genera un identificador para el nuevo proyecto.               |
| **Paso 6**                    | El sistema imprime un mensaje de éxito y proporciona el ID del proyecto creado.                                            |
| **Paso 7**                    | El usuario recibe una notificación de que el proyecto ha sido registrado exitosamente.                                      |
| **Postcondición**             | El nuevo proyecto queda registrado en el sistema y está disponible para su gestión.                                         |
| **Excepciones**               | Si la información es incorrecta (ej. presupuesto negativo), el sistema muestra un mensaje de error y permite al usuario corregir los datos. <br> Si el usuario decide cancelar la operación, el sistema cancela el registro y no realiza cambios. |
| **Paso rendimiento**          | 5 segundos (en promedio).                                                                                                    |
| **Frecuencia esperada**       | 5 veces por hora                                                                                                             |
| **Estabilidad**               | Alta                                                                                                                          |
| **Comentarios**               | La frecuencia de registros de nuevos proyectos puede aumentar al inicio de cada nuevo ciclo.                                 |

---

| **RF-02**                     | Modificación de Proyecto                                                                                                      |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**        | OBJ–01 Gestionar la información de cada proyecto                                                                            |
| **Requisitos asociados**       | RI–01 Información del proyecto                                                                                               |
| **Descripción**               | El sistema deberá comportarse tal como se describe en el siguiente caso de uso cuando un usuario desee modificar un proyecto existente. |
| **Precondición**              | El usuario debe estar autenticado y tener permisos para modificar proyectos.                                                |
| **Paso 1**                    | El usuario solicita al sistema comenzar el proceso de modificación de un proyecto.                                          |
| **Paso 2**                    | El sistema solicita el ID del proyecto a modificar.                                                                         |
| **Paso 3**                    | El usuario proporciona el ID del proyecto.                                                                                 |
| **Paso 4**                    | El sistema recupera los detalles del proyecto y los muestra al usuario.                                                    |
| **Paso 5**                    | El usuario modifica los campos deseados.                                                                                    |
| **Paso 6**                    | El sistema verifica que la información es válida.                                                                          |
| **Paso 7**                    | Si los datos son válidos, el sistema actualiza la información del proyecto.                                               |
| **Paso 8**                    | El sistema imprime un mensaje de éxito confirmando la modificación.                                                         |
| **Postcondición**             | El proyecto queda actualizado en el sistema.                                                                                |
| **Excepciones**               | Si los datos son incorrectos, el sistema muestra un mensaje de error y permite al usuario corregir la información. <br> Si el usuario decide cancelar la operación, el sistema cancela la modificación y no realiza cambios. |
| **Paso rendimiento**          | 4 segundos (en promedio).                                                                                                    |
| **Frecuencia esperada**       | 3 veces por hora                                                                                                             |
| **Estabilidad**               | Alta                                                                                                                          |
| **Comentarios**               | Ninguno.                                                                                                                     |

---

| **RF-03**                     | Registro de Transacciones y Gastos                                                                                           |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**        | OBJ–04 Generar el historial de transacciones                                                                                |
| **Requisitos asociados**       | RI–04 Transacciones                                                                                                          |
| **Descripción**               | El sistema deberá comportarse tal como se describe en el siguiente caso de uso cuando un usuario registre una transacción.   |
| **Precondición**              | El usuario debe estar autenticado en el sistema y tener permisos para realizar transacciones.                               |
| **Paso 1**                    | El usuario solicita al sistema comenzar el proceso de registro de una nueva transacción.                                      |
| **Paso 2**                    | El sistema solicita los siguientes datos de la transacción: tipo (ingreso/gasto), monto, fecha y descripción.              |
| **Paso 3**                    | El usuario proporciona los datos requeridos.                                                                                |
| **Paso 4**                    | El sistema verifica que la información es válida (ej. monto positivo, fecha válida).                                        |
| **Paso 5**                    | Si los datos son válidos, el sistema almacena la información y genera un identificador para la transacción.                 |
| **Paso 6**                    | El sistema imprime un mensaje de éxito y proporciona al usuario el ID de la transacción registrada.                          |
| **Paso 7**                    | El usuario recibe una notificación de que la transacción ha sido registrada exitosamente.                                    |
| **Postcondición**             | La transacción queda registrada en el sistema y está disponible en el historial del usuario.                                 |
| **Excepciones**               | Si el monto es negativo, el sistema muestra un mensaje de error y permite al usuario corregir los datos. <br> Si el usuario decide cancelar la operación, el sistema cancela el registro y no realiza cambios. |
| **Paso rendimiento**          | 5 segundos (en promedio).                                                                                                    |
| **Frecuencia esperada**       | 10 veces por mes                                                                                                             |
| **Estabilidad**               | Alta                                                                                                                          |
| **Comentarios**               | Ninguno.                                                                                                                     |

---

| **RF-04**                     | Eliminar Proyecto                                                                                                            |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**        | OBJ–01 Gestionar la información de cada proyecto                                                                            |
| **Requisitos asociados**       | RI–01 Información del proyecto                                                                                               |
| **Descripción**               | El sistema deberá comportarse tal como se describe en el siguiente caso de uso cuando un usuario desee eliminar un proyecto existente. |
| **Precondición**              | El usuario debe estar autenticado y tener permisos para eliminar proyectos.                                                |
| **Paso 1**                    | El usuario solicita al sistema comenzar el proceso de eliminación de un proyecto.                                            |
| **Paso 2**                    | El sistema solicita el ID del proyecto a eliminar.                                                                          |
| **Paso 3**                    | El usuario proporciona el ID del proyecto.                                                                                 |
| **Paso 4**                    | El sistema verifica que el proyecto existe.                                                                                 |
| **Paso 5**                    | Si el proyecto existe, el sistema solicita confirmación para proceder con la eliminación.                                   |
| **Paso 6**                    | El usuario confirma la eliminación.                                                                                         |
| **Paso 7**                    | El sistema elimina el proyecto del sistema y muestra un mensaje de éxito.                                                  |
| **Postcondición**             | El proyecto queda eliminado del sistema.                                                                                    |
| **Excepciones**               | Si el ID proporcionado no corresponde a ningún proyecto, el sistema muestra un mensaje de error. <br> Si el usuario decide cancelar la operación, el sistema cancela la eliminación y no realiza cambios. |
| **Paso rendimiento**          | 3 segundos (en promedio).                                                                                                    |
| **Frecuencia esperada**       | 2 veces por hora                                                                                                             |
| **Estabilidad**               | Alta                                                                                                                          |
| **Comentarios**               | Ninguno.                                                                                                                     |

---

| **Elemento**                  | **Descripción**                                                                                                                      |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| **RF-05**                     |  **Registro de Usuario**                                                                                                           |
| **Objetivos asociados**        | OBJ–02 Gestionar la Información del usuario                                                                                          |
| **Requisitos asociados**       | RI–02 Información del usuario                                                                                                        |
| **Descripción**               | El sistema deberá comportarse tal como se describe en el siguiente caso de uso cuando un usuario solicite registrarse en el sistema. |
| **Precondición**              | El solicitante no debe estar ya registrado en el sistema.                                                                           |
| **Paso 1**                    | El usuario solicita al sistema comenzar el proceso de registro.                                                                      |
| **Paso 2**                    | El sistema solicita los siguientes datos del nuevo usuario: nombre completo, dirección, correo electrónico, y número de teléfono.     |
| **Paso 3**                    | El usuario proporciona los datos requeridos.                                                                                        |
| **Paso 4**                    | El sistema verifica que la información es válida (ej. formato de correo electrónico).                                               |
| **Paso 5**                    | Si los datos son válidos, el sistema almacena la información y genera un identificador para el nuevo usuario.                      |
| **Paso 6**                    | El sistema imprime un mensaje de éxito y proporciona al usuario su ID y detalles de su cuenta.                                      |
| **Paso 7**                    | El usuario recibe una notificación de que su registro ha sido completado exitosamente.                                              |
| **Postcondición**             | El nuevo usuario queda registrado en el sistema y puede acceder a su cuenta.                                                        |
| **Excepción 1**               | Si la dirección de correo electrónico ya está en uso, el sistema muestra un mensaje de error y permite al usuario corregir los datos.|
| **Excepción 2**               | Si el usuario decide cancelar la operación, el sistema cancela el registro y no realiza cambios.                                     |
| **Paso rendimiento**          | 4 segundos (en promedio).                                                                                                          |
| **Frecuencia esperada**       | 10 veces por hora                                                                                                                  |
| **Estabilidad**               | Alta                                                                                                                                |
| **Comentarios**               | Ninguna.

---

| **RF-06**                     | Modificación de Datos del Usuario                                                                                               |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**        | OBJ–02 Gestionar la Información del Usuario                                                                                     |
| **Requisitos asociados**       | RI–02 Información del Usuario                                                                                                    |
| **Descripción**               | El sistema deberá comportarse tal como se describe en el siguiente caso de uso cuando un usuario desee modificar sus datos.   |
| **Precondición**              | El usuario debe estar autenticado en el sistema y tener permisos para modificar sus datos.                                      |
| **Paso 1**                    | El usuario solicita al sistema comenzar el proceso de modificación de sus datos.                                                |
| **Paso 2**                    | El sistema solicita los datos que desea modificar.                                                                              |
| **Paso 3**                    | El usuario proporciona los nuevos datos requeridos.                                                                            |
| **Paso 4**                    | El sistema verifica que la información es válida (ej. formato de correo electrónico).                                          |
| **Paso 5**                    | Si los datos son válidos, el sistema actualiza la información del usuario.                                                     |
| **Paso 6**                    | El sistema imprime un mensaje de éxito confirmando la modificación.                                                            |
| **Postcondición**             | Los datos del usuario quedan actualizados en el sistema.                                                                        |
| **Excepciones**               | Si los datos son incorrectos, el sistema muestra un mensaje de error y permite al usuario corregir la información.              |
|                               | Si el usuario decide cancelar la operación, el sistema cancela la modificación y no realiza cambios.                           |
| **Paso rendimiento**          | 4 segundos (en promedio).                                                                                                      |
| **Frecuencia esperada**       | 5 veces por hora                                                                                                               |
| **Estabilidad**               | Alta                                                                                                                            |
| **Comentarios**               | Ninguno.                                                                                                                       |

---

| **RF-07**                     | Eliminar Datos del Usuario                                                                                                     |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**        | OBJ–02 Gestionar la Información del Usuario                                                                                     |
| **Requisitos asociados**       | RI–02 Información del Usuario                                                                                                    |
| **Descripción**               | El sistema deberá comportarse tal como se describe en el siguiente caso de uso cuando un usuario desee eliminar su cuenta.    |
| **Precondición**              | El usuario debe estar autenticado en el sistema y tener permisos para eliminar su cuenta.                                      |
| **Paso 1**                    | El usuario solicita al sistema comenzar el proceso de eliminación de su cuenta.                                                |
| **Paso 2**                    | El sistema solicita confirmación para proceder con la eliminación.                                                             |
| **Paso 3**                    | El usuario confirma la eliminación de su cuenta.                                                                               |
| **Paso 4**                    | El sistema verifica que el usuario existe.                                                                                     |
| **Paso 5**                    | Si el usuario existe, el sistema elimina los datos y muestra un mensaje de éxito.                                             |
| **Postcondición**             | La cuenta del usuario queda eliminada del sistema.                                                                             |
| **Excepciones**               | Si el usuario no existe, el sistema muestra un mensaje de error.                                                               |
|                               | Si el usuario decide cancelar la operación, el sistema cancela la eliminación y no realiza cambios.                           |
| **Paso rendimiento**          | 3 segundos (en promedio).                                                                                                      |
| **Frecuencia esperada**       | 2 veces por hora                                                                                                               |
| **Estabilidad**               | Alta                                                                                                                            |
| **Comentarios**               | Ninguno.                                                                                                                       |

| **RF-08**                     | Registro de Colaboradores                                                                                                     |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**        | OBJ–03 Gestionar la información de los colaboradores                                                                           |
| **Requisitos asociados**       | RI–03 Información de colaboradores                                                                                             |
| **Descripción**               | El sistema deberá comportarse tal como se describe en el siguiente caso de uso cuando un usuario desee registrar un colaborador. |
| **Precondición**              | El usuario debe estar autenticado en el sistema y tener permisos para registrar colaboradores.                                  |
| **Paso 1**                    | El usuario solicita al sistema comenzar el proceso de registro de un nuevo colaborador.                                        |
| **Paso 2**                    | El sistema solicita los siguientes datos del colaborador: nombre, rol, fecha de inicio y contacto.                             |
| **Paso 3**                    | El usuario proporciona los datos requeridos.                                                                                  |
| **Paso 4**                    | El sistema verifica que la información es válida.                                                                             |
| **Paso 5**                    | Si los datos son válidos, el sistema almacena la información y genera un identificador para el nuevo colaborador.              |
| **Paso 6**                    | El sistema imprime un mensaje de éxito y proporciona al usuario el ID del colaborador registrado.                               |
| **Postcondición**             | El nuevo colaborador queda registrado en el sistema y está disponible para su gestión.                                          |
| **Excepciones**               | Si la información es incorrecta, el sistema muestra un mensaje de error y permite al usuario corregir los datos.               |
|                               | Si el usuario decide cancelar la operación, el sistema cancela el registro y no realiza cambios.                                |
| **Paso rendimiento**          | 4 segundos (en promedio).                                                                                                      |
| **Frecuencia esperada**       | 3 veces por hora                                                                                                               |
| **Estabilidad**               | Alta                                                                                                                            |
| **Comentarios**               | Ninguno.                                                                                                                       |

---

| **RF-09**                     | Visualización de Historial de Aportes                                                                                          |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**        | OBJ–04 Generar el historial de aportes                                                                                         |
| **Requisitos asociados**       | RI–04 Información sobre aportes                                                                                                 |
| **Descripción**               | El sistema deberá comportarse tal como se describe en el siguiente caso de uso cuando un usuario desee visualizar su historial de aportes. |
| **Precondición**              | El usuario debe estar autenticado en el sistema y tener permisos para visualizar su historial de aportes.                     |
| **Paso 1**                    | El usuario solicita al sistema comenzar el proceso de visualización de su historial de aportes.                                 |
| **Paso 2**                    | El sistema recupera el historial de aportes del usuario y lo muestra en pantalla.                                              |
| **Paso 3**                    | El usuario revisa su historial de aportes.                                                                                      |
| **Postcondición**             | El usuario visualiza correctamente su historial de aportes.                                                                     |
| **Excepciones**               | Si no hay aportes registrados, el sistema muestra un mensaje informando que no hay datos disponibles.                          |
|                               | Si el usuario decide cancelar la operación, el sistema regresa a la pantalla anterior sin realizar cambios.                     |
| **Paso rendimiento**          | 3 segundos (en promedio).                                                                                                      |
| **Frecuencia esperada**       | 5 veces por hora                                                                                                               |
| **Estabilidad**               | Alta                                                                                                                            |
| **Comentarios**               | Ninguno.                                                                                                                       |

| **RF-10**                     | Registro de Transacciones                                                                                                       |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**        | OBJ–04 Generar el historial de transacciones                                                                                   |
| **Requisitos asociados**       | RI–04 Información sobre transacciones                                                                                          |
| **Descripción**               | El sistema deberá comportarse tal como se describe en el siguiente caso de uso cuando un usuario desee registrar una transacción. |
| **Precondición**              | El usuario debe estar autenticado en el sistema y tener permisos para realizar transacciones.                                   |
| **Paso 1**                    | El usuario solicita al sistema comenzar el proceso de registro de una nueva transacción.                                        |
| **Paso 2**                    | El sistema solicita los siguientes datos de la transacción: tipo (ingreso/gasto), monto, fecha y descripción.                   |
| **Paso 3**                    | El usuario proporciona los datos requeridos.                                                                                    |
| **Paso 4**                    | El sistema verifica que la información es válida (ej. monto positivo, fecha válida).                                           |
| **Paso 5**                    | Si los datos son válidos, el sistema almacena la información y genera un identificador para la transacción.                    |
| **Paso 6**                    | El sistema imprime un mensaje de éxito y proporciona al usuario el ID de la transacción registrada.                             |
| **Paso 7**                    | El usuario recibe una notificación de que la transacción ha sido registrada exitosamente.                                        |
| **Postcondición**             | La transacción queda registrada en el sistema y está disponible en el historial del usuario.                                    |
| **Excepciones**               | Si el monto es negativo, el sistema muestra un mensaje de error y permite al usuario corregir los datos.                        |
|                               | Si el usuario decide cancelar la operación, el sistema cancela el registro y no realiza cambios.                                |
| **Paso rendimiento**          | 5 segundos (en promedio).                                                                                                      |
| **Frecuencia esperada**       | 10 veces por mes                                                                                                              |
| **Estabilidad**               | Alta                                                                                                                            |
| **Comentarios**               | Ninguno.                                                                                                                       |

---

| **RF-11**                     | Visualización de Historial de Transacciones                                                                                     |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**        | OBJ–04 Generar el historial de transacciones                                                                                   |
| **Requisitos asociados**       | RI–04 Información sobre transacciones                                                                                          |
| **Descripción**               | El sistema deberá comportarse tal como se describe en el siguiente caso de uso cuando un usuario desee visualizar su historial de transacciones. |
| **Precondición**              | El usuario debe estar autenticado en el sistema y tener permisos para visualizar su historial de transacciones.                 |
| **Paso 1**                    | El usuario solicita al sistema comenzar el proceso de visualización de su historial de transacciones.                           |
| **Paso 2**                    | El sistema recupera el historial de transacciones del usuario y lo muestra en pantalla.                                         |
| **Paso 3**                    | El usuario revisa su historial de transacciones.                                                                                |
| **Postcondición**             | El usuario visualiza correctamente su historial de transacciones.                                                               |
| **Excepciones**               | Si no hay transacciones registradas, el sistema muestra un mensaje informando que no hay datos disponibles.                      |
|                               | Si el usuario decide cancelar la operación, el sistema regresa a la pantalla anterior sin realizar cambios.                      |
| **Paso rendimiento**          | 3 segundos (en promedio).                                                                                                      |
| **Frecuencia esperada**       | 5 veces por hora                                                                                                               |
| **Estabilidad**               | Alta                                                                                                                            |
| **Comentarios**               | Ninguno.                                                                                                                       |


