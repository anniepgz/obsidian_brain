# SRS — Sistema de gestión de clientes de gimnasio

**Versión:** 1.1  
**Estado:** Borrador en desarrollo  
**Tipo de documento:** Especificación de requisitos de software (SRS)  
**Sistema:** Gestión administrativa de gimnasio

---

# 1. Introducción

## 1.1 Propósito

Este documento especifica los requisitos funcionales, las reglas de negocio, las restricciones y los requisitos no funcionales pendientes de definición para el sistema de gestión de clientes de un gimnasio.

El objetivo del sistema es centralizar la administración de clientes, membresías, pagos, asistencias, entrenadores, pasadías y remuneraciones, proporcionando información estadística que facilite la gestión administrativa del gimnasio.

## 1.2 Alcance

El sistema permitirá:

- Registrar, consultar, modificar y administrar clientes.
- Gestionar membresías, cuotas y pagos.
- Controlar los estados de pago y de membresía.
- Registrar y consultar asistencias.
- Administrar entrenadores, sus clientes asignados y sus horarios de trabajo.
- Registrar pasadías y sus pagos.
- Gestionar usuarios y roles administrativos.
- Configurar las modalidades de entrenamiento, cuotas, monedas y parámetros generales.
- Calcular y registrar remuneraciones de entrenadores.
- Generar estadísticas generales e individuales.

## 1.3 Actores del sistema

| Actor         | Descripción                                                                                                                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Master        | Usuario administrativo del sistema. Sus privilegios específicos están pendientes de definición.                                                                                                                           |
| Secretario    | Usuario administrativo del sistema. Sus privilegios específicos están pendientes de definición.                                                                                                                           |
| Cliente       | Persona que recibe los servicios del gimnasio. No tiene acceso directo al programa.                                                                                                                                       |
| Entrenador    | Persona responsable de entrenar clientes y cuya actividad y remuneración son gestionadas mediante el sistema. No tiene acceso directo al programa.                                                                        |

## 1.4 Definiciones

| Término              | Definición                                                                                         |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| Membresía            | Período de servicio cubierto mediante el pago de una cuota.                                        |
| Cuota                | Importe correspondiente a una membresía de 30 días, determinado por la modalidad de entrenamiento. |
| Personalizado        | Modalidad en la que el cliente tiene un entrenador asignado individualmente.                       |
| Asistido             | Modalidad en la que el cliente recibe asistencia de los entrenadores disponibles.                  |
| Sin entrenador       | Modalidad en la que el cliente no tiene un entrenador asignado.                                    |
| Pasadía              | Persona que paga por una visita individual al gimnasio y no mantiene una membresía mensual.        |
| Pago adelantado      | Pago que cubre uno o varios períodos futuros de membresía.                                         |
| Fecha de vencimiento | Fecha en la que finaliza el período de membresía cubierto y corresponde realizar un nuevo pago.    |
| Atrasado             | Intervalo utilizado para calcular y liquidar la remuneración de los entrenadores.                  |

---

# 2. Requisitos funcionales

## 2.1 Gestión y consulta de clientes

**RF-001.** El sistema deberá proporcionar una vista general de los clientes registrados.

**RF-002.** El sistema deberá permitir filtrar los clientes según su estado: Activos, Inactivos y Todos.

**RF-003.** El sistema deberá permitir filtrar los clientes según su sexo.

**RF-004.** El sistema deberá permitir ordenar los clientes mediante los siguientes criterios:

- Más recientes.
- Menos recientes.
- Nombre de A-Z.
- Nombre de Z-A.

**RF-005.** La vista de clientes deberá incorporar paginación.

**RF-006.** El sistema deberá permitir registrar nuevos clientes.

**RF-007.** El registro de un cliente deberá contemplar los siguientes datos:

- Nombre y apellidos.
- Carné de identidad (CI).
- Sexo.
- Edad
- Fotografía de perfil.
- Entrenador asignado, cuando corresponda.
- Modalidad de entrenamiento.
- Peso.
- Información del primer pago.

**RF-008.** El sistema deberá validar que el CI introducido tenga exactamente 11 dígitos.

**RF-009.** El sistema deberá obtener automáticamente la fecha de nacimiento a partir del CI.

**RF-010.** El sistema deberá permitir asociar una fotografía de perfil a cada cliente.

**RF-011.** El sistema deberá permitir establecer la modalidad de entrenamiento y el entrenador asignado al cliente, según las modalidades habilitadas por el gimnasio.

**RF-012.** El sistema deberá registrar el peso inicial del cliente.

**RF-013.** El sistema deberá permitir modificar posteriormente todos los atributos del cliente.

## 2.2 Gestión de pagos y membresías

**RF-014.** El sistema deberá exigir el registro del primer pago para completar la creación de un cliente.

**RF-015.** La fecha del primer pago deberá coincidir con la fecha de creación del cliente.

**RF-016.** El sistema deberá registrar individualmente cada pago realizado por un cliente.

**RF-017.** El sistema deberá conservar un historial de los pagos de cada cliente.

**RF-018.** Cada pago deberá cubrir un período de membresía de 30 días por mes abonado.

**RF-019.** El sistema deberá permitir pagar varios meses de membresía por adelantado.

**RF-020.** El sistema no deberá establecer un límite máximo de meses que puedan pagarse por adelantado.

**RF-021.** El sistema deberá calcular automáticamente el importe total que corresponde pagar cuando se abonen varios meses.

**RF-022.** El sistema no deberá aplicar descuentos por realizar pagos anticipados.

**RF-023.** El sistema deberá permitir seleccionar la moneda o modalidad de pago entre las opciones habilitadas: USD, CUP y Transferencia.

**RF-024.** El sistema deberá permitir modificar la fecha de pago mensual de un cliente.

**RF-025.** Cuando se modifique la fecha de pago, el sistema deberá actualizar los vencimientos futuros conforme a la nueva fecha.

**RF-026.** El sistema deberá conservar sin modificaciones los períodos anteriores y las membresías ya transcurridas cuando se cambie la fecha de pago.

## 2.3 Gestión del estado de pagos y membresías

**RF-027.** El sistema deberá determinar automáticamente el estado de pago de cada cliente.

**RF-028.** El sistema deberá identificar como Atrasado al cliente cuyo pago no cubra los períodos de membresía correspondientes.

**RF-029.** El sistema deberá identificar como Cercano al vencimiento al cliente que se encuentre dentro del período de anticipación configurado antes de su próximo vencimiento.

**RF-030.** El sistema deberá identificar como Adelantado al cliente que no esté atrasado ni dentro del período de anticipación del vencimiento y que tenga su membresía cubierta.

**RF-031.** El sistema deberá permitir configurar el período de anticipación del vencimiento, cuyo valor predeterminado será de 5 días.

**RF-032.** El sistema deberá gestionar el estado de membresía de los clientes mediante las categorías Activo e Inactivo.

**RF-033.** El sistema deberá permitir configurar el período de tolerancia durante el cual un cliente puede permanecer sin pagar antes de que su membresía pase a Inactivo. El valor predeterminado será de 6 meses.

**RF-034.** El sistema deberá permitir modificar manualmente el estado de membresía de un cliente.

## 2.4 Gestión de asistencia

**RF-035.** El sistema deberá proporcionar un calendario individual de asistencia para cada cliente.

**RF-036.** El sistema deberá permitir registrar la asistencia de un cliente indicando la fecha y la sesión correspondiente.

**RF-037.** El sistema deberá contemplar las siguientes sesiones:

- Mañana.
- Tarde.
- Ambas sesiones.

**RF-038.** Cuando un cliente registre más de una asistencia en una misma fecha, el sistema deberá modificar el registro de asistencia correspondiente en lugar de crear registros independientes para ese mismo día.

**RF-039.** Al modificar una asistencia existente, el sistema deberá permitir seleccionar la opción Ambas sesiones para indicar que el cliente asistió durante las dos sesiones del día.

**RF-040.** El sistema deberá obtener por defecto la hora de asistencia a partir de la hora del equipo donde se ejecuta el programa.

**RF-041.** El sistema deberá permitir introducir y modificar manualmente la hora de asistencia.

**RF-042.** El sistema deberá permitir configurar la duración media de los entrenamientos. El valor predeterminado será de 1 hora y 30 minutos.

**RF-043.** El sistema deberá utilizar el calendario de asistencia y la duración media configurada para calcular las estadísticas de horas acumuladas por los clientes.

**RF-044.** La duración media configurada deberá aplicarse uniformemente a todas las asistencias de los clientes.

**RF-045.** La duración media de los entrenamientos no deberá intervenir en las estadísticas ni en los cálculos relacionados con los entrenadores.

## 2.5 Gestión de entrenadores

**RF-046.** El sistema deberá permitir registrar entrenadores con los siguientes atributos:

- Nombre y apellidos.
- Fotografía de perfil.
- CI.
- Sexo.
- Horario de trabajo.
- Clientes asignados.

**RF-047.** El sistema deberá permitir consultar los clientes asignados a cada entrenador, diferenciándolos entre Personalizados y Asistidos.

**RF-048.** El sistema deberá permitir registrar los días específicos en los que trabaja cada entrenador.

**RF-049.** El sistema deberá permitir configurar el horario de trabajo de cada entrenador mediante las opciones Mañana, Tarde y Ambas sesiones.

**RF-050.** El sistema deberá proporcionar un calendario individual para cada entrenador, donde se reflejen los días que ha trabajado.

**RF-051.** El sistema deberá permitir cambiar el entrenador asignado a un cliente en cualquier momento.

**RF-052.** Cuando un cliente cambie de entrenador, el sistema deberá actualizar automáticamente las relaciones de asignación correspondientes.

**RF-053.** Cuando un cliente cambie de entrenador, sus pagos deberán quedar asignados al nuevo entrenador conforme a la nueva relación de asignación.

## 2.6 Gestión de modalidades de entrenamiento

**RF-054.** El sistema deberá contemplar las modalidades Personalizado, Asistido y Sin entrenador.

**RF-055.** El sistema deberá permitir que cada cliente tenga una modalidad Personalizado, Asistido o ninguna modalidad de entrenador asignado.

**RF-056.** El sistema deberá permitir habilitar o deshabilitar las modalidades de entrenamiento disponibles según las necesidades del gimnasio.

## 2.7 Gestión de pasadías

**RF-057.** El sistema deberá permitir registrar pasadías con los siguientes atributos:

- Nombre y apellidos.
- CI.
- Información del pago.

**RF-058.** El sistema deberá registrar el pago correspondiente a cada pasadía.

**RF-059.** El sistema deberá generar estadísticas de cantidad de pasadías por mes, semana y quincena.

## 2.8 Gestión de usuarios y roles

**RF-060.** El sistema deberá permitir gestionar los usuarios que tienen acceso al programa.

**RF-061.** El sistema deberá contemplar los roles Master y Secretario.

**RF-062.** El sistema deberá permitir establecer privilegios de visibilidad y administración según el rol asignado. La distribución concreta de privilegios queda pendiente de definición.

## 2.9 Estadísticas generales

**RF-063.** El sistema deberá generar gráficos de acumulación de horas, días y semanas de permanencia de los clientes en el gimnasio, utilizando los registros del calendario de asistencia.

**RF-064.** El sistema deberá mostrar la cantidad total de clientes registrados.

**RF-065.** El sistema deberá mostrar la cantidad de clientes Activos e Inactivos.

**RF-066.** El sistema deberá mostrar la cantidad de clientes asignados a cada entrenador.

**RF-067.** El sistema deberá generar estadísticas de clientes distribuidas por edad.

**RF-068.** El sistema deberá generar estadísticas de clientes distribuidas por sexo.

**RF-069.** El sistema deberá generar estadísticas de clientes distribuidas por peso.

**RF-070.** El sistema deberá mostrar estadísticas de cantidad de pasadías por mes, semana y quincena.

## 2.10 Estadísticas individuales de entrenadores

**RF-071.** El sistema deberá mostrar la cantidad de clientes Personalizados asignados a cada entrenador.

**RF-072.** El sistema deberá mostrar la cantidad de clientes Asistidos asociados a cada entrenador.

**RF-073.** El sistema deberá permitir filtrar los clientes de un entrenador según sexo, edad y período de pago.

**RF-074.** El sistema deberá mostrar la cantidad de días trabajados por cada entrenador.

**RF-075.** El sistema deberá mostrar la fecha del último pago salarial realizado a cada entrenador.

**RF-076.** El sistema deberá mostrar el total de salario recibido por cada entrenador.

**RF-077.** El sistema deberá generar gráficos de remuneración de los entrenadores con agrupaciones mensuales, quincenales y semanales.

## 2.11 Configuración de cuotas y monedas

**RF-078.** El sistema deberá permitir configurar el importe de la cuota correspondiente a una membresía de 30 días.

**RF-079.** El sistema deberá permitir configurar independientemente las cuotas de las siguientes modalidades:

- Personalizado.
- Asistido.
- Sin entrenador.

**RF-080.** El sistema deberá determinar la cuota aplicable según la modalidad de entrenamiento del cliente, sin establecer cuotas individuales para cada cliente.

**RF-081.** El sistema deberá permitir configurar las monedas y modalidades de pago disponibles.

**RF-082.** El sistema deberá permitir habilitar o deshabilitar las monedas y modalidades de pago utilizadas por el gimnasio.

**RF-083.** El sistema deberá utilizar las monedas o modalidades de pago habilitadas al registrar los pagos de los clientes.

## 2.12 Configuración y cálculo de remuneraciones

**RF-084.** El sistema deberá permitir configurar la modalidad de remuneración de los entrenadores Personalizados.

**RF-085.** Para los entrenadores Personalizados, el sistema deberá permitir establecer una remuneración mediante un porcentaje del pago de cada cliente.

**RF-086.** Para los entrenadores Personalizados, el sistema deberá permitir establecer un importe fijo por cada cliente Personalizado asignado.

**RF-087.** Para los entrenadores Personalizados, el sistema deberá permitir establecer un salario básico general.

**RF-088.** El sistema deberá permitir configurar la modalidad de remuneración de los entrenadores Asistidos.

**RF-089.** Para los entrenadores Asistidos, el sistema deberá permitir establecer una remuneración mediante un porcentaje del pago de cada cliente.

**RF-090.** Para los entrenadores Asistidos, el sistema deberá permitir establecer un importe fijo por cada cliente Asistido asignado.

**RF-091.** Para los entrenadores Asistidos, el sistema deberá permitir establecer un salario básico general.

**RF-092.** El sistema deberá permitir configurar que los entrenadores Asistidos no reciban remuneración por los clientes de esa modalidad.

**RF-093.** El sistema deberá permitir configurar independientemente los porcentajes e importes correspondientes a las modalidades Personalizado y Asistido.

**RF-094.** El sistema deberá permitir establecer porcentajes e importes inferiores para la modalidad Asistido respecto a la modalidad Personalizado.

**RF-095.** El sistema deberá permitir configurar los períodos de liquidación salarial de los entrenadores mediante las opciones semanal, quincenal y mensual.

**RF-096.** El sistema deberá permitir configurar la moneda de remuneración de los entrenadores mediante las siguientes modalidades:

- Utilizar la moneda o modalidad de pago de cada cliente.
- Utilizar una moneda fija.
- Utilizar varias monedas fijas.

**RF-097.** Cuando se utilicen varias monedas fijas para remunerar a un entrenador, el sistema deberá permitir asignar un porcentaje del salario total a cada moneda.

**RF-098.** El sistema deberá permitir configurar descuentos salariales por inasistencia mediante las siguientes opciones:

- Aplicar un porcentaje del salario por cada día no trabajado.
- Aplicar un importe fijo por cada día no trabajado.
- No aplicar descuentos por inasistencia.

**RF-099.** El sistema deberá permitir registrar los pagos salariales realizados a los entrenadores.

**RF-100.** El registro de pagos salariales deberá ser realizado por un usuario administrativo autorizado.

**RF-101.** El sistema deberá utilizar el importe bruto pagado por los clientes como base para calcular las remuneraciones porcentuales de los entrenadores.

**RF-102.** Cuando la remuneración de un entrenador se distribuya entre varias monedas, el sistema deberá utilizar los porcentajes configurados para cada moneda a fin de determinar la proporción del salario correspondiente a cada una.

**RF-103.** El sistema deberá permitir establecer manualmente el importe del salario básico general, sin calcularlo automáticamente.

## 2.13 Configuración de parámetros de asistencia

**RF-104.** El sistema deberá permitir modificar la duración media de los entrenamientos desde la configuración general.

**RF-105.** El sistema deberá aplicar el valor de duración media configurado uniformemente a las asistencias registradas de los clientes.

**RF-106.** El sistema deberá mantener separado el cálculo estadístico de duración de los entrenamientos de los datos de horarios y días trabajados de los entrenadores.

---

# 3. Restricciones y reglas de negocio

## 3.1 Reglas de identificación y registro de clientes

**CR-01.** El CI de cada cliente deberá estar compuesto por exactamente 11 dígitos.

**CR-02.** La fecha de nacimiento del cliente se obtendrá automáticamente a partir de su CI.

**CR-03.** No podrá completarse la creación de un cliente sin realizar su primer pago.

**CR-04.** La fecha de creación del cliente deberá coincidir con la fecha de su primer pago.

**CR-05.** El peso se registrará inicialmente y podrá modificarse posteriormente cuando el cliente lo indique.

## 3.2 Reglas de pagos y membresías

**CR-06.** Cada mes de membresía corresponderá a un período de 30 días.

**CR-07.** No existirá un límite máximo de meses que puedan pagarse por adelantado.

**CR-08.** El importe de los pagos anticipados se calculará multiplicando la cuota correspondiente por la cantidad de meses abonados, sin aplicar descuentos por anticipación.

**CR-09.** Las cuotas dependerán exclusivamente de la modalidad de entrenamiento y no podrán configurarse individualmente para cada cliente.

**CR-10.** Las cuotas de Personalizado, Asistido y Sin entrenador deberán configurarse de manera independiente.

**CR-11.** Los cambios realizados en las cuotas configuradas no modificarán las membresías que ya hayan sido pagadas. Las nuevas cuotas se aplicarán a los pagos correspondientes a nuevas membresías. La nueva tarifa se aplica únicamente a los pagos correspondientes a nuevas membresías.

**CR-12.** La modificación de la fecha de pago de un cliente afectará exclusivamente a los vencimientos futuros.

**CR-13.** Los períodos de membresía anteriores y los períodos ya pagados no deberán modificarse como consecuencia de un cambio en la fecha de pago automáticamente, pero si manualmente si así lo quiere el usuario autorizado.

**CR-14.** El estado Atrasado se determinará cuando los pagos registrados no cubran los períodos de membresía correspondientes.

**CR-15.** El estado Cercano al vencimiento dependerá del período de anticipación configurado, cuyo valor predeterminado será de 5 días.

**CR-16.** El período de tolerancia para pasar a Inactivo será configurable y tendrá un valor predeterminado de 3 meses.

**CR-17.** El estado de membresía Activo/Inactivo podrá modificarse manualmente.

## 3.3 Reglas de asistencia

**CR-18.** La hora de asistencia se obtendrá por defecto de la hora del equipo, pero podrá introducirse o modificarse manualmente.

**CR-19.** Cada cliente tendrá un registro de asistencia por fecha. Si se registra otra asistencia en la misma fecha, se modificará el registro existente.

**CR-20.** El registro diario permitirá indicar que el cliente asistió en la sesión de Mañana, de Tarde o en Ambas sesiones.

**CR-21.** La duración media de los entrenamientos se aplicará uniformemente a las asistencias de los clientes.

**CR-22.** La duración media de los entrenamientos no se aplicará a los entrenadores ni intervendrá en sus estadísticas.

## 3.4 Reglas de entrenadores y modalidades

**CR-23.** Los horarios de trabajo de los entrenadores podrán corresponder a Mañana, Tarde o Ambas sesiones.

**CR-24.** Los días específicos de trabajo de cada entrenador deberán poder registrarse individualmente.

**CR-25.** Un cliente podrá tener un entrenador Personalizado, estar asociado a la modalidad Asistido o no tener entrenador asignado.

**CR-26.** Las modalidades disponibles dependerán de la configuración del gimnasio, que podrá habilitarlas o deshabilitarlas.

**CR-27.** Cuando un cliente cambie de entrenador, sus pagos deberán quedar asignados al nuevo entrenador conforme a la nueva asignación.

## 3.5 Reglas de remuneración

**CR-28.** El salario básico general deberá establecerse manualmente mediante la configuración del sistema; no será calculado automáticamente.

**CR-29.** Las remuneraciones porcentuales se calcularán sobre el importe bruto pagado por el cliente.

**CR-30.** La remuneración porcentual de las modalidades Personalizado y Asistido podrá configurarse de manera independiente.

**CR-31.** La remuneración correspondiente a los clientes Asistidos podrá configurarse en cero.

**CR-32.** Cuando el salario del entrenador se distribuya entre varias monedas, se utilizará el porcentaje configurado para cada moneda para determinar la proporción correspondiente.

**CR-33.** Los pagos salariales serán registrados por un usuario administrativo autorizado. La autorización concreta dependerá de los privilegios que se definan para los roles del sistema.

**CR-34.** Cuando un cliente cambia de entrenador, sus pagos futuros pasan a atribuirse al nuevo entrenador.

## 3.6 Reglas de acceso

**CR-35.** Los clientes y entrenadores no tendrán acceso directo al programa.

**CR-36.** Únicamente los usuarios administrativos autorizados podrán acceder al sistema.

**CR-37.** Los roles contemplados inicialmente para los usuarios del programa serán Master y Secretario.

---

# 4. Requisitos no funcionales pendientes de definición

Los siguientes identificadores se mantienen reservados para los requisitos no funcionales. Todavía no se han establecido criterios verificables ni valores concretos para ellos, por lo que no deben considerarse requisitos aprobados.

| Identificador | Aspecto pendiente                                          |
| ------------- | ---------------------------------------------------------- |
| RNF-P01       | Seguridad general del sistema.                             |
| RNF-P02       | Autenticación de usuarios.                                 |
| RNF-P03       | Política de contraseñas y gestión de credenciales.         |
| RNF-P04       | Autorización y control de privilegios.                     |
| RNF-P05       | Protección de los datos almacenados.                       |
| RNF-P06       | Integridad y consistencia de la información.               |
| RNF-P07       | Rendimiento de las operaciones.                            |
| RNF-P08       | Tiempo de respuesta de las consultas.                      |
| RNF-P09       | Capacidad de almacenamiento.                               |
| RNF-P10       | Número máximo de usuarios simultáneos.                     |
| RNF-P11       | Disponibilidad del sistema.                                |
| RNF-P12       | Fiabilidad y recuperación ante errores.                    |
| RNF-P13       | Copias de seguridad.                                       |
| RNF-P14       | Recuperación de datos ante fallos.                         |
| RNF-P15       | Usabilidad e interfaz de usuario.                          |
| RNF-P16       | Accesibilidad.                                             |
| RNF-P17       | Compatibilidad con sistemas operativos.                    |
| RNF-P18       | Compatibilidad con dispositivos y resoluciones.            |
| RNF-P19       | Requisitos de instalación y despliegue.                    |
| RNF-P20       | Dependencia de conexión a Internet o red local.            |
| RNF-P21       | Mantenibilidad del software.                               |
| RNF-P22       | Modularidad y extensibilidad.                              |
| RNF-P23       | Registro de operaciones y eventos del sistema.             |
| RNF-P24       | Auditoría de modificaciones y operaciones administrativas. |
| RNF-P25       | Privacidad y tratamiento de datos personales.              |
| RNF-P26       | Retención y eliminación de información.                    |
| RNF-P27       | Portabilidad y migración de datos.                         |
| RNF-P28       | Actualización y evolución del sistema.                     |

---

# 5. Pendientes de aclaración

Los siguientes aspectos requieren decisiones adicionales antes de considerar completa la especificación.

## 5.1 Gestión de clientes y pagos

- Determinar si, al cambiar de entrenador, también deben reasignarse al nuevo entrenador los pagos realizados antes del cambio o solamente los pagos posteriores.
    
- Definir cómo se gestionará un cambio de modalidad de entrenamiento cuando el cliente ya tenga períodos de membresía pagados.
    
- Precisar si un cambio de fecha de pago debe modificar también la planificación de los períodos futuros que ya fueron abonados por adelantado.
    

## 5.2 Asistencia y estadísticas

- Determinar cómo se contabilizará la duración de un entrenamiento cuando el cliente tenga marcada la opción Ambas sesiones.
    
- Confirmar si ambas sesiones representan dos unidades de duración media o si el registro diario debe contabilizarse de otra manera.
    

## 5.3 Remuneración de entrenadores

- Definir el período al que corresponde el salario básico general configurado manualmente.
    
- Definir si los porcentajes de distribución entre monedas deben sumar obligatoriamente el 100 %.
    
- Precisar la fórmula de cálculo de los descuentos salariales porcentuales por inasistencia.
    
- Definir cómo se calculará el salario acumulado de cada entrenador.
    
- Determinar qué información deberá conservarse en el historial de pagos salariales.
    
- Precisar cómo se liquidará el salario cuando los pagos de los clientes estén registrados en monedas diferentes y se utilicen porcentajes de remuneración.
    
- Definir si el cálculo de los porcentajes salariales se realiza individualmente por cada pago o mediante una acumulación por período de liquidación.
    

## 5.4 Usuarios y roles

- Definir los privilegios específicos del rol Master.
    
- Definir los privilegios específicos del rol Secretario.
    
- Determinar qué operaciones administrativas estarán restringidas a cada rol.
    
- Precisar si el concepto de Administrador corresponde a un rol independiente o a una denominación funcional del usuario Master.
    

## 5.5 Requisitos no funcionales

- Definir los requisitos de seguridad, rendimiento, disponibilidad, compatibilidad y mantenimiento.
    
- Establecer criterios medibles que permitan verificar cada requisito no funcional antes de la aceptación del sistema.
    

---

# 6. Control de cambios de la especificación

Las modificaciones posteriores de esta especificación deberán conservar la trazabilidad de los requisitos.

Cada cambio deberá identificar:

- Descripción de la modificación.
    
- Requisito o regla de negocio afectada.
    
- Motivo del cambio.
    
- Impacto sobre otros requisitos.
    
- Estado de la decisión: pendiente, aceptada o rechazada.
    

Los identificadores RF, CR y RNF-P deberán ser únicos dentro de sus respectivas categorías. Cuando un requisito existente cambie sustancialmente de significado, deberá evaluarse la necesidad de asignarle un identificador nuevo.

**Fin de la especificación actual.**