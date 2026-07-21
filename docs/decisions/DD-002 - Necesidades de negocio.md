# DD-002 - Necesidades de negocio

## Objetivo

Identificar las necesidades de negocio de SHLabs necesarias para que la empresa pueda desarrollar su actividad, organizar a sus empleados y prestar servicios a sus clientes.

Este documento toma como referencia la definición de la empresa realizada en `DD-001 - Empresa SHLabs` y servirá como base para definir posteriormente los requisitos de la infraestructura.

---

## Punto de partida

Para desarrollar esta actividad, SHLabs necesita disponer de una organización interna eficiente, proteger su información, facilitar el trabajo de sus empleados y mantener una comunicación constante con sus clientes.

Las necesidades descritas en este documento representan problemas o capacidades de negocio. Todavía no se seleccionan tecnologías concretas para resolverlas.

---

## Necesidades generales de la empresa

### NB-001 - Gestión centralizada de empleados

SHLabs necesita gestionar de forma centralizada la incorporación, modificación y baja de sus empleados.

Esta gestión debe permitir controlar:

- La identidad de cada empleado.
- El departamento al que pertenece.
- Los recursos a los que puede acceder.
- Los permisos asociados a su puesto.
- La retirada de accesos cuando abandona la empresa.

Esta necesidad es especialmente importante porque SHLabs maneja información interna y datos pertenecientes a sus clientes.

---

### NB-002 - Control de acceso a la información

Los empleados deben acceder únicamente a la información necesaria para realizar su trabajo.

Los permisos deberán establecerse en función de:

- El departamento.
- El puesto de trabajo.
- Las responsabilidades asignadas.
- Los proyectos en los que participa cada empleado.

La información de administración, recursos humanos, dirección y clientes deberá estar protegida frente a accesos no autorizados.

---

### NB-003 - Almacenamiento y compartición de documentación

SHLabs necesita almacenar y compartir documentación entre sus empleados.

Entre esta documentación se incluirá:

- Procedimientos internos.
- Documentación de clientes.
- Informes técnicos.
- Ofertas comerciales.
- Facturas y documentación administrativa.
- Manuales y bases de conocimiento.
- Documentación de proyectos.

La información deberá estar organizada, ser accesible para los usuarios autorizados y mantenerse protegida frente a pérdidas o modificaciones accidentales.

---

### NB-004 - Comunicación interna y externa

La empresa necesita mantener una comunicación efectiva entre sus departamentos y con sus clientes.

Esta comunicación deberá permitir:

- Intercambiar mensajes entre empleados.
- Contactar con clientes y proveedores.
- Compartir información relacionada con incidencias.
- Coordinar proyectos y tareas.
- Convocar reuniones.
- Registrar comunicaciones relevantes.

---

### NB-005 - Gestión de incidencias y solicitudes

SHLabs necesita registrar y controlar las incidencias y solicitudes comunicadas por sus clientes.

El proceso deberá permitir:

- Identificar al cliente.
- Registrar el problema.
- Asignar la incidencia a un técnico.
- Establecer una prioridad.
- Registrar las acciones realizadas.
- Escalar la incidencia cuando sea necesario.
- Comunicar el estado al cliente.
- Cerrar la solicitud cuando esté resuelta.

También será necesario conservar un historial que permita consultar problemas anteriores y reutilizar soluciones conocidas.

---

### NB-006 - Trabajo remoto seguro

Parte de los empleados de SHLabs podrá trabajar fuera de las instalaciones de la empresa o necesitar acceso remoto durante una intervención técnica.

La empresa deberá permitir que los empleados autorizados accedan de forma segura a:

- Documentación interna.
- Herramientas de soporte.
- Sistemas administrados por SHLabs.
- Plataformas utilizadas en proyectos.
- Recursos pertenecientes a clientes.

El acceso remoto deberá estar controlado y limitado a los recursos necesarios para cada usuario.

---

### NB-007 - Disponibilidad de los servicios

Los servicios internos necesarios para el funcionamiento de SHLabs deberán mantenerse disponibles durante la jornada laboral.

Los servicios relacionados con la atención a clientes, la monitorización o la gestión de incidencias podrán necesitar una disponibilidad superior.

La empresa deberá poder detectar interrupciones, reducir el tiempo de recuperación y evitar que un fallo aislado paralice toda la actividad.

---

### NB-008 - Protección y recuperación de la información

SHLabs necesita proteger su información y la documentación de sus clientes frente a:

- Eliminaciones accidentales.
- Fallos de almacenamiento.
- Errores humanos.
- Modificaciones no deseadas.
- Ataques informáticos.
- Averías de los sistemas.
- Pérdida o corrupción de datos.

La empresa deberá disponer de mecanismos que permitan recuperar la información dentro de unos tiempos razonables.

---

### NB-009 - Supervisión de sistemas y servicios

SHLabs necesita conocer el estado de sus propios sistemas y de los servicios gestionados para sus clientes.

La supervisión deberá permitir detectar:

- Servicios no disponibles.
- Problemas de rendimiento.
- Falta de espacio de almacenamiento.
- Consumo elevado de recursos.
- Errores repetidos.
- Equipos o sistemas que dejan de responder.

La detección temprana permitirá actuar antes de que el problema afecte gravemente a los usuarios o clientes.

---

### NB-010 - Registro y trazabilidad

Las acciones relevantes realizadas sobre los sistemas deberán quedar registradas.

SHLabs necesita poder conocer:

- Qué usuario realizó una acción.
- En qué sistema se realizó.
- Cuándo se produjo.
- Qué modificación se llevó a cabo.
- Qué técnico intervino en una incidencia.
- Qué cambios fueron aplicados durante un proyecto.

Esta trazabilidad será necesaria para investigar errores, revisar intervenciones y mejorar la seguridad.

---

### NB-011 - Separación entre entornos y clientes

SHLabs trabajará con información y sistemas pertenecientes a diferentes clientes.

Los recursos de cada cliente deberán mantenerse separados para evitar:

- Accesos cruzados.
- Confusión de documentación.
- Aplicación de cambios sobre el cliente equivocado.
- Exposición accidental de información.
- Interferencias entre servicios.

También será necesario separar los entornos internos, de pruebas y de producción.

---

### NB-012 - Automatización de tareas repetitivas

La empresa necesita reducir el tiempo dedicado a tareas manuales y repetitivas.

Podrán automatizarse procesos como:

- Creación de usuarios.
- Comprobaciones periódicas.
- Generación de informes.
- Despliegue de servicios.
- Aplicación de configuraciones.
- Ejecución de copias de seguridad.
- Recopilación de información técnica.

La automatización deberá reducir errores y permitir que los procedimientos sean repetibles.

---

### NB-013 - Gestión del conocimiento

SHLabs necesita conservar el conocimiento generado por sus empleados durante la resolución de incidencias y la ejecución de proyectos.

La empresa deberá documentar:

- Procedimientos.
- Configuraciones.
- Errores conocidos.
- Soluciones aplicadas.
- Decisiones técnicas.
- Información relevante de cada cliente.
- Pasos de recuperación ante fallos.

Esta documentación permitirá reducir la dependencia de personas concretas y facilitará la incorporación de nuevos empleados.

---

### NB-014 - Crecimiento progresivo

La infraestructura de SHLabs deberá poder crecer conforme aumenten:

- El número de empleados.
- Los clientes gestionados.
- Los servicios ofrecidos.
- La cantidad de información almacenada.
- Las aplicaciones utilizadas.
- Los sistemas monitorizados.

El crecimiento no deberá obligar a reconstruir completamente la infraestructura cada vez que aparezca una nueva necesidad.

---

## Necesidades por departamento

### Dirección

Dirección necesita:

- Consultar información general sobre la actividad de la empresa.
- Acceder a informes y documentación estratégica.
- Mantener protegida la información confidencial.
- Conocer el estado de los principales servicios.
- Comunicarse con responsables de departamentos y clientes.

---

### Administración

Administración necesita:

- Gestionar facturas, compras y proveedores.
- Almacenar documentación administrativa.
- Compartir información con Dirección.
- Mantener copias recuperables de los documentos.
- Limitar el acceso a la información económica.

---

### Recursos Humanos

Recursos Humanos necesita:

- Gestionar altas y bajas de empleados.
- Almacenar documentación laboral.
- Proteger los datos personales.
- Comunicar cambios de personal al área técnica.
- Mantener un registro actualizado de los empleados y departamentos.

---

### Comercial

El departamento Comercial necesita:

- Gestionar información de clientes potenciales y actuales.
- Preparar y almacenar ofertas.
- Compartir documentación con Dirección y Proyectos.
- Acceder a la información necesaria durante desplazamientos.
- Mantener un historial de comunicaciones con los clientes.

---

### Soporte

El departamento de Soporte necesita:

- Registrar incidencias y solicitudes.
- Consultar información técnica de los clientes.
- Acceder a procedimientos y soluciones conocidas.
- Comunicarse con los usuarios.
- Escalar problemas a Sistemas o Proyectos.
- Realizar intervenciones remotas autorizadas.
- Mantener un historial de las actuaciones realizadas.

---

### Sistemas

El departamento de Sistemas necesita:

- Administrar sistemas internos y de clientes.
- Controlar el acceso administrativo.
- Conocer el estado de servidores y servicios.
- Ejecutar tareas de mantenimiento.
- Gestionar copias de seguridad.
- Automatizar tareas repetitivas.
- Documentar configuraciones y cambios.
- Disponer de entornos donde probar modificaciones antes de aplicarlas.

---

### Proyectos

El departamento de Proyectos necesita:

- Planificar nuevas implantaciones.
- Diseñar soluciones para clientes.
- Crear entornos de pruebas.
- Compartir documentación técnica.
- Registrar decisiones y cambios.
- Coordinarse con Sistemas y Soporte.
- Reutilizar procedimientos y configuraciones.

---

## Necesidades relacionadas con los clientes

Además de las necesidades internas, SHLabs deberá cubrir las siguientes necesidades relacionadas con la prestación de servicios:

- Proteger la información de cada cliente.
- Mantener separados sus recursos.
- Conservar documentación actualizada.
- Registrar las intervenciones realizadas.
- Controlar los accesos de los técnicos.
- Detectar fallos en los servicios gestionados.
- Recuperar información cuando sea necesario.
- Comunicar incidencias y cambios.
- Adaptarse a clientes con infraestructuras diferentes.
- Mantener procedimientos repetibles.

---

## Priorización inicial

Las necesidades se clasifican inicialmente en tres niveles.

| Prioridad | Significado |
|---|---|
| Crítica | Su ausencia impediría trabajar o supondría un riesgo importante para la empresa o sus clientes. |
| Alta | Es necesaria para prestar los servicios de forma segura y organizada. |
| Media | Mejora la eficiencia y facilitará el crecimiento del proyecto. |

| Identificador | Necesidad | Prioridad |
|---|---|---|
| NB-001 | Gestión centralizada de empleados | Crítica |
| NB-002 | Control de acceso a la información | Crítica |
| NB-003 | Almacenamiento y compartición de documentación | Alta |
| NB-004 | Comunicación interna y externa | Alta |
| NB-005 | Gestión de incidencias y solicitudes | Crítica |
| NB-006 | Trabajo remoto seguro | Alta |
| NB-007 | Disponibilidad de los servicios | Crítica |
| NB-008 | Protección y recuperación de la información | Crítica |
| NB-009 | Supervisión de sistemas y servicios | Alta |
| NB-010 | Registro y trazabilidad | Alta |
| NB-011 | Separación entre entornos y clientes | Crítica |
| NB-012 | Automatización de tareas repetitivas | Media |
| NB-013 | Gestión del conocimiento | Alta |
| NB-014 | Crecimiento progresivo | Media |

Esta priorización podrá revisarse cuando se definan con mayor detalle los requisitos de la infraestructura.

---

## Relación con los siguientes documentos

Las necesidades identificadas en este documento no establecen todavía cómo se construirá la infraestructura.

El siguiente documento deberá convertir estas necesidades en requisitos técnicos y operativos.

Por ejemplo:

- La necesidad de gestionar empleados dará lugar a requisitos de identidad y control de acceso.
- La necesidad de compartir documentación dará lugar a requisitos de almacenamiento y permisos.
- La necesidad de recuperar información dará lugar a requisitos de copia y restauración.
- La necesidad de supervisar servicios dará lugar a requisitos de monitorización y alertas.

La selección de tecnologías concretas se realizará en documentos posteriores.

---

## Conclusión

SHLabs necesita una infraestructura que permita gestionar empleados, proteger información, atender incidencias, trabajar de forma remota, supervisar servicios y conservar el conocimiento generado por la empresa.

Estas necesidades servirán como base para definir los requisitos de la infraestructura, sin condicionar todavía las soluciones técnicas que se utilizarán para cubrirlas.