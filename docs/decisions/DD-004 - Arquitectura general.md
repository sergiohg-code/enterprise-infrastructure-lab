# DD-004 - Arquitectura general

## 1. Objetivo

Definir la organización general de la infraestructura de SHLabs, identificando los principales bloques funcionales que la compondrán y la relación existente entre ellos.

No se seleccionan tecnologías concretas ni se describen configuraciones específicas. Estas decisiones se documentarán en futuros Documentos de Diseño (DD).

---

## 2. Alcance

La arquitectura descrita en este documento representa la organización lógica de toda la infraestructura de SHLabs.

Incluye:

- Los empleados y sus dispositivos.
- Los servicios internos de la empresa.
- Los sistemas utilizados para administrar clientes.
- La plataforma donde se ejecutarán los servicios.
- Los componentes encargados de la seguridad, supervisión y mantenimiento.

Quedan fuera del alcance de este documento:

- Direccionamiento IP.
- Diseño de red.
- Sistemas operativos.
- Plataformas de virtualización.
- Plataformas de contenedores.
- Herramientas de monitorización.
- Soluciones Cloud.
- Cualquier decisión tecnológica concreta.

---

# 3. Principios de diseño

Toda la infraestructura de SHLabs se desarrollará siguiendo una serie de principios que servirán como guía durante todo el proyecto.

## Modularidad

Cada servicio deberá cumplir una función concreta y mantenerse independiente del resto siempre que sea posible.

Esta organización facilitará el mantenimiento y permitirá modificar un servicio sin afectar innecesariamente al resto de la infraestructura.

---

## Escalabilidad

La infraestructura deberá poder crecer progresivamente conforme aumente el número de empleados, clientes y servicios.

Las futuras ampliaciones deberán realizarse sin necesidad de rediseñar completamente la arquitectura.

---

## Separación de responsabilidades

Cada bloque de la infraestructura tendrá una responsabilidad claramente definida.

Esta separación facilitará la administración, reducirá errores y permitirá localizar con mayor rapidez el origen de los problemas.

---

## Seguridad

La protección de la información y el control de acceso estarán presentes desde el diseño inicial de la infraestructura.

Todos los servicios deberán minimizar la exposición innecesaria y aplicar el principio de mínimo privilegio.

---

## Mantenibilidad

La infraestructura deberá ser sencilla de administrar, documentar y ampliar.

Las configuraciones deberán seguir una estructura organizada y mantenerse correctamente documentadas.

---

## Automatización

Siempre que una tarea sea repetitiva y pueda automatizarse de forma segura, se priorizará su automatización.

Esto permitirá reducir errores manuales y aumentar la eficiencia de la administración.

---

## Documentación continua

Toda decisión importante deberá quedar documentada antes o durante su implementación.

La documentación formará parte del propio proyecto y evolucionará junto con la infraestructura.

---

## Entornos de prueba

Las nuevas configuraciones deberán probarse previamente en un entorno controlado antes de formar parte de la infraestructura principal.

---

# 4. Bloques de la arquitectura

La infraestructura de SHLabs se organiza en los siguientes bloques funcionales.

Cada bloque representa un conjunto de responsabilidades dentro del sistema.

## 4.1 Usuarios y dispositivos

Representa a todos los empleados y los equipos desde los que accederán a los servicios de SHLabs.

Este bloque constituye el punto de entrada a la infraestructura.

---

## 4.2 Identidad y control de acceso

Será el encargado de autenticar a los usuarios, controlar los permisos y determinar a qué recursos puede acceder cada empleado.

Todos los accesos a la infraestructura dependerán de este bloque.

---

## 4.3 Servicios corporativos

Agrupa los servicios utilizados diariamente por los distintos departamentos de SHLabs para desarrollar su actividad.

Estos servicios proporcionarán las herramientas necesarias para el funcionamiento interno de la empresa.

---

## 4.4 Administración de sistemas

Incluye las herramientas utilizadas por el departamento de Sistemas para administrar la infraestructura, realizar tareas de mantenimiento y gestionar los servicios ofrecidos a los clientes.

---

## 4.5 Plataforma de infraestructura

Representa la base sobre la que funcionarán los diferentes servicios del laboratorio.

Este bloque proporcionará los recursos necesarios para ejecutar servidores, aplicaciones y futuras plataformas tecnológicas.

---

## 4.6 Plataforma de aplicaciones

Este bloque alojará las aplicaciones y servicios desplegados durante el proyecto.

Permitirá ejecutar soluciones destinadas tanto al funcionamiento interno de SHLabs como a los distintos escenarios desarrollados para los clientes.

---

## 4.7 Almacenamiento y protección de datos

Agrupa todos los recursos destinados al almacenamiento de información y a su protección frente a pérdidas o modificaciones no deseadas.

---

## 4.8 Monitorización y registro

Será el responsable de supervisar el estado de toda la infraestructura y registrar los eventos relevantes generados por los distintos sistemas.

Permitirá detectar incidencias y facilitará las tareas de administración.

---

## 4.9 Automatización y documentación

Incluye todos los procedimientos automatizados y la documentación técnica necesaria para mantener la infraestructura organizada y fácilmente administrable.

---

## 4.10 Entornos de clientes

Representa los distintos escenarios utilizados para simular infraestructuras pertenecientes a clientes de SHLabs.

Estos entornos estarán separados de la infraestructura interna y permitirán desarrollar diferentes casos prácticos.

---

# 5. Relación entre los bloques

Los bloques descritos anteriormente no funcionan de forma aislada.

La arquitectura establece una relación lógica entre ellos.

Los usuarios accederán a la infraestructura mediante el sistema de identidad.

Una vez autenticados, podrán utilizar los servicios corporativos o las herramientas de administración correspondientes a su función.

Los distintos servicios se ejecutarán sobre la plataforma de infraestructura.

Todos los datos generados serán almacenados y protegidos por el bloque de almacenamiento.

De forma transversal, el sistema de monitorización supervisará el estado de todos los servicios mientras que el bloque de automatización facilitará las tareas administrativas repetitivas.

Los entornos de clientes permanecerán aislados de la infraestructura interna, permitiendo trabajar con diferentes escenarios sin comprometer el funcionamiento de SHLabs.

---

# 6. Diagrama general

La arquitectura general de SHLabs se organiza mediante los siguientes bloques funcionales:

```text
                         SHLabs
                            │
              ┌─────────────┴─────────────┐
              │                           │
     Usuarios y dispositivos      Acceso de administradores
              │                           │
              └─────────────┬─────────────┘
                            │
                 Identidad y acceso
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
 Servicios corporativos  Laboratorio    Entornos de clientes
          │                 │                 │
          └─────────────────┼─────────────────┘
                            │
             Virtualización, red y almacenamiento
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
   Monitorización        Copias          Automatización
   y registros         de seguridad     y documentación


---

# 7. Conclusión

La arquitectura general de SHLabs establece una organización basada en bloques funcionales claramente diferenciados.

Este diseño permite mantener una infraestructura modular, escalable y fácilmente mantenible, sirviendo como punto de partida para las siguientes fases del proyecto.