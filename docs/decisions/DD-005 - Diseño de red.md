# DD-005 — Diseño de red
## Objetivo

El objetivo de este documento es definir la arquitectura de red inicial de SHLabs.

El diseño debe permitir:

- Separar los diferentes tipos de sistemas.
- Controlar la comunicación entre redes.
- Proporcionar acceso a Internet a las máquinas virtuales.
- Facilitar la administración y resolución de incidencias.
- Permitir que la infraestructura evolucione sin tener que rediseñar toda la red.
- Simular una infraestructura empresarial dentro de VMware Workstation.

Este documento define la estructura de la red, pero no describe todavía el procedimiento detallado de instalación y configuración de pfSense.

---

## Alcance

Este documento incluye:

- El modelo general de segmentación.
- El número de redes iniciales.
- La función de cada red.
- El direccionamiento IP.
- La solución de enrutamiento y firewall.
- La implementación de las redes virtuales en VMware Workstation.
- La salida a Internet.
- El acceso administrativo desde el equipo anfitrión.
- La convención de nombres.
- Los criterios básicos de validación.

Quedan fuera del alcance de este documento:

- La instalación detallada de pfSense.
- Las reglas específicas de firewall.
- La configuración de DHCP.
- La configuración de DNS.
- Las políticas avanzadas de filtrado.
- Las VPN.
- La monitorización de red.
- Las redes adicionales que todavía no sean necesarias.

Estas configuraciones se documentarán durante las fases de implementación correspondientes.

---

# 1. Principios generales del diseño

La red de SHLabs se basa en los siguientes principios:

1. Separar los sistemas según su función.
2. Utilizar pfSense como punto central de comunicación.
3. Evitar que las máquinas virtuales internas accedan directamente a Internet.
4. Permitir que toda comunicación entre redes pueda ser controlada.
5. Mantener una arquitectura sencilla durante la primera versión.
6. Añadir nuevas redes únicamente cuando exista una necesidad real.
7. Facilitar la administración del laboratorio desde el equipo anfitrión.

---

# 2. Topología general

La infraestructura utilizará cinco redes virtuales de VMware.

Una red se utilizará como conexión WAN y las otras cuatro representarán las redes internas de SHLabs.

```text
Internet
   │
Router doméstico
   │
Windows 11
   │
VMware Workstation
   │
VMnet8 — NAT
   │
WAN de pfSense
   │
shlabs-router
   ├── VMnet10 — USUARIOS
   ├── VMnet20 — SERVIDORES
   ├── VMnet30 — LABORATORIO
   └── VMnet40 — CLIENTES