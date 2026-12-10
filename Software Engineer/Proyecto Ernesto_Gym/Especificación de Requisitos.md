## 1. Requisitos funcionales (RF)

### 1.1. Gestión y consulta de clientes

- **RF-01.** El sistema debe mostrar un listado de los clientes registrados en el gimnasio.
- **RF-02.** El sistema debe permitir filtrar los clientes según su estado: Activos, Inactivos o Todos.
- **RF-03.** El sistema debe permitir filtrar los clientes por sexo.
- **RF-04.** El sistema debe permitir ordenar los clientes por fecha de registro, mostrando primero los más recientes.
- **RF-05.** El sistema debe permitir ordenar los clientes alfabéticamente por nombre, en orden ascendente (A-Z) o descendente (Z-A).
- **RF-06.** El sistema debe permitir navegar por las diferentes páginas del listado de clientes mediante un mecanismo de paginación.
- **RF-07.** El sistema debe permitir registrar nuevos clientes.
- **RF-08.** El sistema debe almacenar el nombre y los apellidos del cliente.
- **RF-09.** El sistema debe almacenar el documento de identidad (CI) del cliente.
- **RF-10.** El sistema debe almacenar el sexo del cliente.
- **RF-11.** El sistema debe permitir asociar una fotografía de perfil a cada cliente.
- **RF-12.** El sistema debe almacenar el peso del cliente.
- **RF-13.** El sistema debe permitir asignar un entrenador a cada cliente, de acuerdo con las modalidades habilitadas por el gimnasio.
- **RF-14.** El sistema debe permitir modificar la información de los clientes registrados, abarcando todos sus atributos editables.
- **RF-15.** El sistema debe permitir consultar la información individual de cada cliente.

### 1.2. Gestión de pagos y cuotas

- **RF-16.** El sistema debe permitir registrar el primer pago de un cliente durante su creación.
- **RF-17.** El sistema debe permitir registrar pagos posteriores para cada cliente.
- **RF-18.** El sistema debe mantener un historial individual de los pagos realizados por cada cliente.
- **RF-19.** El sistema debe permitir registrar pagos que cubran varios meses de membresía por adelantado.
- **RF-20.** El sistema debe permitir seleccionar la moneda utilizada en cada pago entre las monedas habilitadas por el gimnasio.
- **RF-21.** El sistema debe permitir registrar el método utilizado para realizar cada pago.
- **RF-22.** El sistema debe permitir modificar la fecha de pago o vencimiento asociada a un cliente, independientemente de la fecha de su primer pago.
- **RF-23.** El sistema debe determinar el estado de pago de cada cliente según sus fechas y períodos de pago.
- **RF-24.** El sistema debe identificar a los clientes cuyos pagos se encuentren adelantados, cercanos al vencimiento o atrasados.
- **RF-25.** El sistema debe permitir consultar el estado de los pagos de cada cliente.

### 1.3. Gestión del estado de los clientes

- **RF-26.** El sistema debe clasificar a los clientes según su estado de membresía en Activos e Inactivos.
- **RF-27.** El sistema debe permitir configurar el período de tiempo transcurrido desde el vencimiento del pago necesario para que un cliente pase de Activo a Inactivo.
- **RF-28.** El sistema debe actualizar automáticamente el estado del cliente cuando se cumpla el período configurado para pasar a Inactivo.

### 1.4. Gestión de asistencia

- **RF-29.** El sistema debe proporcionar un calendario individual de asistencia para cada cliente.
- **RF-30.** El sistema debe permitir registrar la asistencia de los clientes en sus respectivos calendarios.
- **RF-31.** El sistema debe permitir consultar el historial de asistencia de cada cliente.

### 1.5. Gestión de entrenadores

- **RF-32.** El sistema debe permitir registrar entrenadores.
- **RF-33.** El sistema debe almacenar el nombre y los apellidos de cada entrenador.
- **RF-34.** El sistema debe almacenar el documento de identidad (CI) del entrenador.
- **RF-35.** El sistema debe permitir asociar una fotografía de perfil a cada entrenador.
- **RF-36.** El sistema debe almacenar el sexo del entrenador.
- **RF-37.** El sistema debe permitir establecer el horario de trabajo de cada entrenador.
- **RF-38.** El sistema debe permitir seleccionar entre los horarios Mañana, Tarde o Ambas sesiones.
- **RF-39.** El sistema debe mostrar los clientes asignados a cada entrenador.
- **RF-40.** El sistema debe diferenciar los clientes asignados a cada entrenador según su modalidad: Personalizado o Asistido.
- **RF-41.** El sistema debe permitir asignar un entrenador a un cliente según las modalidades disponibles.
- **RF-42.** El sistema debe permitir cambiar el entrenador asignado a un cliente en cualquier momento.
- **RF-43.** El sistema debe actualizar automáticamente la relación de clientes asignados cuando se produzca un cambio de entrenador.

### 1.6. Configuración de las modalidades de entrenamiento

- **RF-44.** El sistema debe permitir configurar las modalidades de asignación de entrenador disponibles para los clientes.
- **RF-45.** El sistema debe permitir habilitar o deshabilitar la modalidad Personalizado.
- **RF-46.** El sistema debe permitir habilitar o deshabilitar la modalidad Asistido.
- **RF-47.** El sistema debe permitir habilitar o deshabilitar la opción de que un cliente no tenga entrenador asignado.
- **RF-48.** El sistema debe impedir la selección de modalidades que hayan sido deshabilitadas en la configuración.

### 1.7. Gestión de pasadías

- **RF-49.** El sistema debe permitir registrar nuevos pasadías.
- **RF-50.** El sistema debe almacenar el nombre y los apellidos de cada persona registrada como pasadía.
- **RF-51.** El sistema debe almacenar el documento de identidad (CI) de cada pasadía.
- **RF-52.** El sistema debe permitir registrar el pago correspondiente a cada pasadía.
- **RF-53.** El sistema debe permitir consultar los pasadías registrados y sus respectivos pagos.

### 1.8. Gestión de usuarios y roles

- **RF-54.** El sistema debe permitir gestionar cuentas de usuario para acceder al programa.
- **RF-55.** El sistema debe permitir asignar a los usuarios los roles Master o Secretario.
- **RF-56.** El sistema debe controlar la visibilidad de las funcionalidades y la información según el rol del usuario.
- **RF-57.** El sistema debe restringir las operaciones administrativas de acuerdo con los privilegios asignados a cada rol.

### 1.9. Estadísticas generales de los clientes

- **RF-58.** El sistema debe proporcionar una vista general de estadísticas relacionadas con los clientes del gimnasio.
- **RF-59.** El sistema debe mostrar la cantidad total de clientes registrados.
- **RF-60.** El sistema debe mostrar la cantidad de clientes activos e inactivos.
- **RF-61.** El sistema debe mostrar la cantidad de clientes asociados a cada entrenador.
- **RF-62.** El sistema debe proporcionar gráficos sobre la asistencia acumulada de los clientes, utilizando la información de sus calendarios de asistencia.
- **RF-63.** El sistema debe permitir visualizar las estadísticas de asistencia por horas, días y semanas.
- **RF-64.** El sistema debe proporcionar gráficos estadísticos sobre la distribución de los clientes según su edad.
- **RF-65.** El sistema debe proporcionar gráficos estadísticos sobre la distribución de los clientes según su sexo.
- **RF-66.** El sistema debe proporcionar gráficos estadísticos sobre la distribución de los clientes según su peso.
- **RF-67.** El sistema debe mostrar la cantidad de pasadías registrados durante un mes.
- **RF-68.** El sistema debe mostrar la cantidad de pasadías registrados durante una semana.
- **RF-69.** El sistema debe mostrar la cantidad de pasadías registrados durante una quincena.

### 1.10. Estadísticas individuales de los entrenadores

- **RF-70.** El sistema debe proporcionar una vista estadística individual para cada entrenador.
- **RF-71.** El sistema debe mostrar la cantidad de clientes asignados en modalidad Personalizado.
- **RF-72.** El sistema debe mostrar la cantidad de clientes asignados en modalidad Asistido.
- **RF-73.** El sistema debe permitir filtrar los clientes de cada entrenador según su sexo.
- **RF-74.** El sistema debe permitir filtrar los clientes de cada entrenador según su edad.
- **RF-75.** El sistema debe permitir filtrar los clientes de cada entrenador según su período de pago.
- **RF-76.** El sistema debe mostrar la cantidad de días trabajados por cada entrenador.
- **RF-77.** El sistema debe mostrar la fecha del último salario recibido por cada entrenador.
- **RF-78.** El sistema debe mostrar el total acumulado de salario recibido por cada entrenador.
- **RF-79.** El sistema debe proporcionar un gráfico de los salarios recibidos por cada entrenador, agrupados por períodos mensuales, quincenales o semanales.

### 1.11. Configuración de monedas aceptadas

- **RF-80.** El sistema debe disponer de una sección de configuración para gestionar las monedas aceptadas por el gimnasio.
- **RF-81.** El sistema debe permitir seleccionar qué monedas estarán disponibles para registrar pagos.
- **RF-82.** El sistema debe actualizar las opciones de moneda disponibles en los formularios de pago según la configuración establecida.

---

## 2. Restricciones y reglas de negocio (CR)

- **CR-01.** El CI de un cliente debe estar compuesto exclusivamente por 11 dígitos numéricos.
- **CR-02.** La fecha del primer pago de un cliente debe coincidir inicialmente con su fecha de creación en el sistema.
- **CR-03.** Los clientes deben poder realizar pagos que cubran varios meses de membresía por adelantado.
- **CR-04.** Las monedas disponibles para registrar pagos estarán determinadas por la configuración del gimnasio.
- **CR-05.** El cambio de estado de Activo a Inactivo estará determinado por un período de tiempo configurable.
- **CR-06.** Las modalidades de asignación de entrenador disponibles para los clientes dependerán de las opciones habilitadas en la configuración.
- **CR-07.** Un cliente no podrá seleccionar una modalidad de entrenamiento que haya sido deshabilitada por el gimnasio.
- **CR-08.** Los horarios de trabajo de los entrenadores se limitarán a las opciones Mañana, Tarde o Ambas sesiones.
- **CR-09.** Los clientes y entrenadores no tendrán cuentas de usuario ni acceso directo al programa.
- **CR-10.** Los únicos roles de usuario contemplados inicialmente son Master y Secretario.
- **CR-11.** Los pasadías representan visitas individuales al gimnasio y no están sujetos al sistema de cuotas mensuales de los clientes con membresía.

---

## 3. Requisitos no funcionales (RNF)

No se han identificado requisitos no funcionales explícitos en la información proporcionada por el cliente hasta el momento.