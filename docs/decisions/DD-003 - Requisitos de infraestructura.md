# DD-003 - Requisitos de infraestructura

## 1. Objetivo

Definir los requisitos funcionales y no funcionales que deberá cumplir la infraestructura tecnológica de SHLabs.

Los requisitos incluidos en este documento proceden de las necesidades identificadas en `DD-002 - Necesidades de negocio`.

Este documento establece qué capacidades deberá proporcionar la infraestructura, pero todavía no selecciona las tecnologías concretas que se utilizarán para implementarlas.

---

## 2. Alcance

Los requisitos definidos se aplican a la infraestructura interna de SHLabs y a los servicios utilizados por la empresa para administrar sus propios sistemas y los sistemas de sus clientes.

El alcance incluye requisitos relacionados con:

- Gestión de identidades.
- Control de acceso.
- Almacenamiento y compartición de información.
- Comunicación corporativa.
- Gestión de incidencias.
- Acceso remoto.
- Disponibilidad de servicios.
- Copias de seguridad.
- Monitorización.
- Registro y auditoría.
- Separación de recursos.
- Automatización.
- Gestión del conocimiento.
- Entornos de pruebas.
- Seguridad.
- Escalabilidad.
- Mantenibilidad.
- Recuperación ante fallos.

---

## 3. Convención de requisitos

Cada requisito utiliza un identificador único con el siguiente formato:

`RI-XXX`

Donde:

- `RI` significa **Requisito de Infraestructura**.
- `XXX` representa el número correlativo del requisito.

Cada requisito contiene los siguientes campos:

- **Descripción:** capacidad que deberá proporcionar la infraestructura.
- **Necesidades relacionadas:** necesidades de negocio del `DD-002` que justifican el requisito.
- **Criterio de validación:** prueba que permitirá comprobar su cumplimiento.
- **Prioridad:** importancia inicial del requisito.

Las prioridades utilizadas son:

| Prioridad | Significado |
|---|---|
| Crítica | Su ausencia impediría trabajar correctamente o supondría un riesgo importante para SHLabs o sus clientes. |
| Alta | Es necesaria para prestar los servicios de forma segura y organizada. |
| Media | Mejora la eficiencia, la mantenibilidad o la capacidad de crecimiento. |

---

# 4. Requisitos funcionales

Los requisitos funcionales describen las capacidades que deberá proporcionar la infraestructura.

## RI-001 - Gestión centralizada de identidades

### Descripción

La infraestructura deberá proporcionar un sistema centralizado para gestionar las identidades de los empleados de SHLabs.

El sistema deberá permitir:

- Crear usuarios.
- Modificar los datos de los usuarios.
- Desactivar cuentas.
- Organizar usuarios por departamentos.
- Asignar permisos según sus responsabilidades.
- Retirar los accesos cuando un empleado abandone la empresa.
- Mantener un registro actualizado de las identidades existentes.

### Necesidades relacionadas

- NB-001 - Gestión centralizada de empleados.
- NB-002 - Control de acceso a la información.

### Criterio de validación

Deberá ser posible crear un usuario, asignarlo a un departamento, concederle acceso a los recursos correspondientes y desactivar posteriormente su cuenta.

### Prioridad

Crítica.

---

## RI-002 - Control de acceso basado en funciones

### Descripción

La infraestructura deberá permitir asignar permisos según el departamento, puesto o responsabilidad de cada empleado.

Los permisos deberán aplicarse principalmente mediante grupos o funciones, evitando las asignaciones individuales salvo cuando exista una necesidad justificada.

El sistema deberá permitir:

- Crear grupos de usuarios.
- Asociar usuarios a grupos.
- Asignar permisos a los grupos.
- Limitar el acceso a información confidencial.
- Modificar permisos cuando cambien las responsabilidades de un empleado.
- Aplicar el principio de mínimo privilegio.

### Necesidades relacionadas

- NB-002 - Control de acceso a la información.

### Criterio de validación

Dos usuarios pertenecientes a departamentos diferentes deberán disponer de permisos distintos sobre los mismos recursos.

Un usuario no autorizado deberá tener el acceso bloqueado.

### Prioridad

Crítica.

---

## RI-003 - Almacenamiento centralizado

### Descripción

La infraestructura deberá proporcionar un sistema centralizado para almacenar y compartir documentación.

El sistema deberá permitir:

- Crear espacios separados por departamentos.
- Crear espacios específicos para proyectos.
- Crear espacios específicos para clientes.
- Aplicar permisos de lectura y escritura.
- Proteger información confidencial.
- Organizar la documentación de forma comprensible.
- Recuperar archivos eliminados o modificados accidentalmente.

### Necesidades relacionadas

- NB-003 - Almacenamiento y compartición de documentación.
- NB-008 - Protección y recuperación de la información.

### Criterio de validación

Un usuario autorizado deberá poder acceder a la documentación de su departamento.

Un usuario perteneciente a otro departamento no deberá poder acceder a esa documentación sin autorización.

### Prioridad

Alta.

---

## RI-004 - Comunicación corporativa

### Descripción

La infraestructura deberá permitir la comunicación interna entre empleados y la comunicación externa con clientes, proveedores y colaboradores.

El sistema deberá facilitar:

- El intercambio de mensajes.
- La comunicación entre departamentos.
- La comunicación con clientes.
- La convocatoria de reuniones.
- La identificación corporativa de los empleados.
- La conservación de comunicaciones relevantes.
- La gestión controlada de altas y bajas de cuentas corporativas.

### Necesidades relacionadas

- NB-004 - Comunicación interna y externa.

### Criterio de validación

Los empleados deberán poder comunicarse interna y externamente utilizando una identidad corporativa gestionada por SHLabs.

### Prioridad

Alta.

---

## RI-005 - Gestión de incidencias y solicitudes

### Descripción

La infraestructura deberá proporcionar una plataforma para registrar y gestionar las incidencias y solicitudes comunicadas por los clientes.

La plataforma deberá permitir:

- Identificar al cliente.
- Registrar la incidencia.
- Añadir una descripción del problema.
- Establecer una prioridad.
- Asignar la incidencia a un técnico.
- Registrar las actuaciones realizadas.
- Añadir comentarios.
- Escalar la incidencia.
- Comunicar el estado de la solicitud.
- Consultar el historial.
- Registrar la solución aplicada.
- Cerrar la incidencia.

### Necesidades relacionadas

- NB-005 - Gestión de incidencias y solicitudes.
- NB-013 - Gestión del conocimiento.

### Criterio de validación

Deberá poder registrarse una incidencia completa desde su apertura hasta su cierre, conservando el historial de actuaciones y la solución aplicada.

### Prioridad

Crítica.

---

## RI-006 - Acceso remoto seguro

### Descripción

La infraestructura deberá permitir que los empleados autorizados accedan de forma remota a los recursos internos de SHLabs y a los sistemas de clientes cuando sea necesario.

El acceso remoto deberá:

- Requerir autenticación.
- Limitar los recursos disponibles.
- Proteger la información transmitida.
- Registrar las conexiones realizadas.
- Poder desactivarse cuando deje de ser necesario.
- Aplicar permisos diferentes según el usuario.
- Evitar el acceso directo e indiscriminado a toda la infraestructura.

### Necesidades relacionadas

- NB-006 - Trabajo remoto seguro.

### Criterio de validación

Un usuario autorizado deberá poder acceder remotamente a un recurso permitido.

Un usuario sin autorización deberá tener el acceso bloqueado.

La conexión deberá quedar registrada.

### Prioridad

Alta.

---

## RI-007 - Disponibilidad de servicios

### Descripción

Los servicios necesarios para el funcionamiento de SHLabs deberán mantenerse disponibles durante los periodos establecidos para su uso.

La infraestructura deberá:

- Detectar interrupciones.
- Reducir el impacto de los fallos.
- Permitir la recuperación de servicios.
- Evitar dependencias innecesarias de componentes únicos.
- Mantener documentados los procedimientos de recuperación.
- Priorizar los servicios más importantes para la actividad de la empresa.

### Necesidades relacionadas

- NB-007 - Disponibilidad de los servicios.

### Criterio de validación

Deberán realizarse pruebas controladas de interrupción y recuperación sobre los servicios considerados esenciales.

Tras la recuperación deberá comprobarse que el servicio vuelve a funcionar correctamente.

### Prioridad

Crítica.

---

## RI-008 - Copias de seguridad y restauración

### Descripción

La infraestructura deberá permitir realizar copias de seguridad periódicas de la información, configuraciones y sistemas considerados importantes.

Las copias de seguridad deberán:

- Ejecutarse de forma programada.
- Registrar el resultado de cada ejecución.
- Mantenerse separadas de los datos originales.
- Conservarse durante un periodo definido.
- Protegerse frente a accesos no autorizados.
- Permitir la recuperación de información.
- Disponer de procedimientos documentados de restauración.
- Ser verificadas periódicamente.

### Necesidades relacionadas

- NB-008 - Protección y recuperación de la información.

### Criterio de validación

Deberá realizarse una copia de seguridad de un archivo o configuración, eliminarse el elemento original y recuperarse correctamente mediante el procedimiento documentado.

### Prioridad

Crítica.

---

## RI-009 - Monitorización y alertas

### Descripción

La infraestructura deberá supervisar el estado de los sistemas y servicios internos de SHLabs y, cuando corresponda, los servicios administrados para sus clientes.

La monitorización deberá detectar:

- Servicios no disponibles.
- Equipos sin respuesta.
- Uso elevado de procesador.
- Uso elevado de memoria.
- Falta de espacio de almacenamiento.
- Problemas de rendimiento.
- Errores repetidos.
- Cambios relevantes de estado.

El sistema deberá generar alertas cuando se detecten problemas o se superen los límites establecidos.

### Necesidades relacionadas

- NB-009 - Supervisión de sistemas y servicios.

### Criterio de validación

Al detener un servicio supervisado o superar un límite definido deberá generarse una alerta visible para el equipo técnico.

### Prioridad

Alta.

---

## RI-010 - Registro y auditoría

### Descripción

La infraestructura deberá registrar las acciones relevantes realizadas por usuarios, técnicos y administradores.

Los registros deberán permitir conocer:

- Qué usuario realizó una acción.
- Cuándo se realizó.
- Sobre qué sistema se ejecutó.
- Qué operación se llevó a cabo.
- Cuál fue el resultado.
- Desde qué origen se realizó, cuando sea posible.
- Qué cambios administrativos fueron aplicados.

Los registros deberán mantenerse protegidos frente a modificaciones no autorizadas.

### Necesidades relacionadas

- NB-010 - Registro y trazabilidad.

### Criterio de validación

Deberá realizarse una acción administrativa y localizar posteriormente en los registros el usuario, la fecha, el sistema afectado y el resultado de la operación.

### Prioridad

Alta.

---

## RI-011 - Separación de recursos

### Descripción

La infraestructura deberá permitir separar los recursos según su función, departamento, cliente o entorno.

Deberán poder separarse:

- Los departamentos internos.
- Los diferentes clientes.
- Los entornos de pruebas.
- Los entornos de producción.
- Los servicios internos.
- Los servicios accesibles desde el exterior.
- Los recursos administrativos.
- Los recursos utilizados por usuarios normales.

La separación deberá reducir los accesos cruzados y limitar el impacto de posibles fallos o incidentes de seguridad.

### Necesidades relacionadas

- NB-011 - Separación entre entornos y clientes.

### Criterio de validación

Los recursos pertenecientes a un cliente, departamento o entorno no deberán ser accesibles desde otro sin una autorización explícita.

### Prioridad

Crítica.

---

## RI-012 - Automatización de tareas

### Descripción

La infraestructura deberá permitir automatizar tareas administrativas repetitivas.

Las automatizaciones deberán:

- Ser repetibles.
- Estar documentadas.
- Poder ejecutarse de forma controlada.
- Registrar su resultado.
- Reducir errores manuales.
- Permitir su modificación.
- Mantenerse almacenadas en el repositorio cuando sea posible.

Podrán automatizarse tareas como:

- Creación de usuarios.
- Comprobaciones periódicas.
- Generación de informes.
- Aplicación de configuraciones.
- Despliegue de servicios.
- Ejecución de copias de seguridad.
- Recopilación de información técnica.

### Necesidades relacionadas

- NB-012 - Automatización de tareas repetitivas.

### Criterio de validación

Deberá implementarse al menos una tarea administrativa automatizada y comprobarse que produce el resultado esperado en varias ejecuciones.

### Prioridad

Media.

---

## RI-013 - Gestión documental y del conocimiento

### Descripción

La infraestructura deberá proporcionar un espacio para mantener la documentación técnica, procedimientos internos y conocimiento generado durante la actividad de SHLabs.

La documentación deberá ser:

- Fácil de localizar.
- Accesible para los empleados autorizados.
- Actualizable.
- Organizada por servicios, proyectos o clientes.
- Protegida frente a modificaciones no autorizadas.
- Mantenida mediante un sistema de control de cambios cuando sea posible.

La documentación podrá incluir:

- Procedimientos.
- Configuraciones.
- Errores conocidos.
- Soluciones aplicadas.
- Decisiones técnicas.
- Información de clientes.
- Procedimientos de recuperación.
- Manuales de operación.

### Necesidades relacionadas

- NB-013 - Gestión del conocimiento.

### Criterio de validación

Un técnico deberá poder localizar y utilizar un procedimiento documentado para resolver una incidencia o ejecutar una tarea concreta.

### Prioridad

Alta.

---

## RI-014 - Entornos de pruebas

### Descripción

La infraestructura deberá proporcionar entornos separados donde puedan probarse configuraciones, actualizaciones y nuevos servicios antes de aplicarlos sobre sistemas importantes.

Los entornos de pruebas deberán:

- Estar separados del entorno principal.
- Permitir realizar cambios sin afectar a los usuarios.
- Poder reconstruirse cuando sea necesario.
- Facilitar la validación de configuraciones.
- Permitir documentar los resultados de las pruebas.
- Evitar el uso innecesario de datos reales de clientes.

### Necesidades relacionadas

- NB-011 - Separación entre entornos y clientes.
- Necesidades del departamento de Sistemas.
- Necesidades del departamento de Proyectos.

### Criterio de validación

Deberá poder desplegarse, modificarse y probarse un servicio sin afectar al entorno principal.

### Prioridad

Alta.

---

# 5. Requisitos no funcionales

Los requisitos no funcionales describen las características generales que deberá mantener la infraestructura.

## RI-015 - Escalabilidad

### Descripción

La infraestructura deberá poder crecer progresivamente sin necesidad de reconstruirse completamente.

Deberá admitir el aumento de:

- Usuarios.
- Equipos.
- Servicios.
- Clientes.
- Datos almacenados.
- Sistemas monitorizados.
- Aplicaciones desplegadas.
- Recursos de procesamiento.

El crecimiento deberá poder realizarse de forma controlada y documentada.

### Necesidades relacionadas

- NB-014 - Crecimiento progresivo.

### Criterio de validación

Deberá ser posible incorporar nuevos usuarios, equipos o servicios sin modificar completamente la arquitectura existente.

### Prioridad

Media.

---

## RI-016 - Seguridad

### Descripción

Todos los servicios y sistemas deberán configurarse siguiendo principios básicos de seguridad.

La infraestructura deberá aplicar:

- El principio de mínimo privilegio.
- La separación de responsabilidades.
- La protección de credenciales.
- La protección de comunicaciones.
- El control de accesos administrativos.
- La actualización periódica de los sistemas.
- La eliminación o desactivación de servicios innecesarios.
- El registro de acciones relevantes.
- La protección de la información sensible.
- La revisión periódica de permisos.

### Necesidades relacionadas

- NB-002 - Control de acceso a la información.
- NB-006 - Trabajo remoto seguro.
- NB-008 - Protección y recuperación de la información.
- NB-010 - Registro y trazabilidad.
- NB-011 - Separación entre entornos y clientes.

### Criterio de validación

Deberán revisarse los permisos, servicios activos, accesos administrativos y configuraciones de seguridad de los sistemas implementados.

Los usuarios no autorizados no deberán poder acceder a recursos protegidos.

### Prioridad

Crítica.

---

## RI-017 - Mantenibilidad

### Descripción

La infraestructura deberá diseñarse de forma que pueda administrarse, actualizarse y repararse sin depender exclusivamente del conocimiento de una única persona.

Para ello:

- Las configuraciones deberán estar documentadas.
- Los cambios deberán quedar registrados.
- Los procedimientos deberán ser comprensibles.
- Las tareas repetitivas deberán automatizarse cuando sea posible.
- Los archivos de configuración deberán almacenarse en el repositorio cuando proceda.
- Los nombres de equipos, servicios y recursos deberán seguir convenciones claras.
- Los procedimientos de instalación y recuperación deberán poder repetirse.

### Necesidades relacionadas

- NB-012 - Automatización de tareas repetitivas.
- NB-013 - Gestión del conocimiento.

### Criterio de validación

Una persona con acceso a la documentación deberá poder comprender la configuración de un servicio y ejecutar sus tareas básicas de mantenimiento.

### Prioridad

Alta.

---

## RI-018 - Recuperación ante fallos

### Descripción

Los servicios importantes deberán disponer de procedimientos documentados para su recuperación ante fallos.

Los procedimientos deberán indicar:

- Cómo detectar el fallo.
- Qué servicios están afectados.
- Cómo detener o aislar el componente defectuoso.
- Cómo recuperar la información.
- Cómo restaurar el servicio.
- Cómo comprobar su funcionamiento.
- Qué persona o departamento será responsable.
- Qué acciones deberán registrarse.
- Qué medidas deberán aplicarse para evitar que el fallo vuelva a producirse.

### Necesidades relacionadas

- NB-007 - Disponibilidad de los servicios.
- NB-008 - Protección y recuperación de la información.

### Criterio de validación

Deberá simularse un fallo controlado y recuperarse el servicio utilizando el procedimiento documentado.

Tras la recuperación deberá comprobarse el funcionamiento del servicio y la integridad de la información.

### Prioridad

Crítica.

---

# 6. Resumen de requisitos

| Identificador | Requisito | Tipo | Prioridad |
|---|---|---|---|
| RI-001 | Gestión centralizada de identidades | Funcional | Crítica |
| RI-002 | Control de acceso basado en funciones | Funcional | Crítica |
| RI-003 | Almacenamiento centralizado | Funcional | Alta |
| RI-004 | Comunicación corporativa | Funcional | Alta |
| RI-005 | Gestión de incidencias y solicitudes | Funcional | Crítica |
| RI-006 | Acceso remoto seguro | Funcional | Alta |
| RI-007 | Disponibilidad de servicios | Funcional | Crítica |
| RI-008 | Copias de seguridad y restauración | Funcional | Crítica |
| RI-009 | Monitorización y alertas | Funcional | Alta |
| RI-010 | Registro y auditoría | Funcional | Alta |
| RI-011 | Separación de recursos | Funcional | Crítica |
| RI-012 | Automatización de tareas | Funcional | Media |
| RI-013 | Gestión documental y del conocimiento | Funcional | Alta |
| RI-014 | Entornos de pruebas | Funcional | Alta |
| RI-015 | Escalabilidad | No funcional | Media |
| RI-016 | Seguridad | No funcional | Crítica |
| RI-017 | Mantenibilidad | No funcional | Alta |
| RI-018 | Recuperación ante fallos | No funcional | Crítica |

---

# 7. Matriz de trazabilidad

La matriz de trazabilidad relaciona las necesidades de negocio definidas en el `DD-002` con los requisitos de infraestructura que deberán cubrirlas.

| Necesidad de negocio | Requisitos relacionados |
|---|---|
| NB-001 - Gestión centralizada de empleados | RI-001 |
| NB-002 - Control de acceso a la información | RI-001, RI-002 y RI-016 |
| NB-003 - Almacenamiento y compartición de documentación | RI-003 |
| NB-004 - Comunicación interna y externa | RI-004 |
| NB-005 - Gestión de incidencias y solicitudes | RI-005 |
| NB-006 - Trabajo remoto seguro | RI-006 y RI-016 |
| NB-007 - Disponibilidad de los servicios | RI-007 y RI-018 |
| NB-008 - Protección y recuperación de la información | RI-003, RI-008, RI-016 y RI-018 |
| NB-009 - Supervisión de sistemas y servicios | RI-009 |
| NB-010 - Registro y trazabilidad | RI-010 y RI-016 |
| NB-011 - Separación entre entornos y clientes | RI-011, RI-014 y RI-016 |
| NB-012 - Automatización de tareas repetitivas | RI-012 y RI-017 |
| NB-013 - Gestión del conocimiento | RI-005, RI-013 y RI-017 |
| NB-014 - Crecimiento progresivo | RI-015 |

Esta matriz permite comprobar que todas las necesidades de negocio tienen al menos un requisito de infraestructura asociado.

---

# 8. Tecnologías todavía no seleccionadas

Este documento no determina qué productos o tecnologías se utilizarán para implementar los requisitos.

Las siguientes decisiones se realizarán en fases posteriores:

- Sistema de gestión de identidades.
- Plataforma de virtualización.
- Sistemas operativos.
- Solución de almacenamiento.
- Herramienta de copias de seguridad.
- Plataforma de monitorización.
- Sistema de gestión de incidencias.
- Solución de acceso remoto.
- Plataforma de contenedores.
- Herramientas de automatización.
- Servicios Cloud.
- Soluciones de seguridad.
- Herramientas de documentación.

Cada tecnología deberá seleccionarse en función de los requisitos definidos en este documento.

La elección de una tecnología deberá justificar:

- Qué requisitos cubre.
- Por qué se ha seleccionado.
- Qué alternativas se han considerado.
- Qué limitaciones presenta.
- Cómo se validará su funcionamiento.

---

# 9. Conclusión

Los requisitos definidos en este documento establecen las capacidades y características mínimas que deberá proporcionar la infraestructura de SHLabs.

Los requisitos funcionales determinan qué deberá ser capaz de hacer la infraestructura, mientras que los requisitos no funcionales establecen cómo deberá comportarse y qué características generales deberá mantener.

Estos requisitos servirán como base para:

- Diseñar la arquitectura general.
- Seleccionar las tecnologías.
- Planificar la implementación.
- Priorizar los servicios.
- Preparar pruebas de validación.
- Comprobar que la infraestructura responde a las necesidades de negocio.

La infraestructura no se considerará completa únicamente por tener los servicios instalados. Cada implementación deberá demostrar que cumple los requisitos correspondientes mediante criterios de validación documentados.