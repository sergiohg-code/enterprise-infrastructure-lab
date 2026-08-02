# Decisiones de arquitectura

## Objetivo

Este documento recopila las principales decisiones arquitectónicas adoptadas durante el desarrollo del laboratorio **SHLabs**.

Su finalidad es mantener un registro claro y centralizado de las decisiones que afectan a la arquitectura del proyecto, evitando replantear aspectos que ya han sido analizados y aprobados.

Este documento no sustituye a los **Documentos de Diseño (DD)**.

Mientras que los DD desarrollan y justifican una decisión concreta, este documento actúa como un índice rápido que permite conocer el estado actual de la arquitectura del laboratorio.

Las decisiones registradas en este documento se consideran aprobadas y únicamente deberán revisarse cuando exista una necesidad técnica que lo justifique.

---

# Decisiones aprobadas

| ID | Área | Decisión | Justificación | Estado |
|----|------|----------|---------------|:------:|
| DA-001 | Plataforma | El laboratorio se ejecutará localmente sobre el PC principal. | Permite desarrollar el proyecto sin depender de servicios externos y reduce los costes de infraestructura. | ✅ |
| DA-002 | Virtualización | Se utilizará VMware Workstation Pro como hipervisor principal. | Es una plataforma conocida, estable y ampliamente utilizada durante la formación académica. Además ofrece un excelente soporte para Windows Server y Linux. | ✅ |
| DA-003 | Almacenamiento | Las máquinas virtuales se almacenarán en un SSD externo dedicado. | Se separa el laboratorio del sistema operativo principal, se facilita la portabilidad y se simplifican las copias de seguridad. | ✅ |
| DA-004 | Arquitectura | Cada máquina virtual tendrá una única responsabilidad. | Favorece la modularidad, facilita el mantenimiento y aproxima el laboratorio a una infraestructura profesional. | ✅ |
| DA-005 | Recursos | Las máquinas virtuales solo permanecerán encendidas cuando sean necesarias. | Permite trabajar con el hardware disponible (16 GB de RAM) sin modificar el diseño de la infraestructura. | ✅ |
| DA-006 | Implementación | La construcción de SHLabs comenzará por el diseño y configuración de la red base. | Una red estable y bien segmentada es un requisito previo para desplegar correctamente los servicios de identidad, servidores y plataformas posteriores. | ✅ |

---

# Metodología de trabajo

Las decisiones arquitectónicas seguirán siempre el mismo flujo de trabajo:


Analizar
    ↓
Comparar opciones
    ↓
Tomar una decisión
    ↓
Documentar
    ↓
Implementar
    ↓
Validar
    ↓
Commit

