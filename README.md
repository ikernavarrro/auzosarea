# AuzoSarea — Red de Ayuda Mutua Comunitaria

> 🚧 **Proyecto en desarrollo activo (WIP)**  
> Actualmente nos encontramos en la fase inicial de análisis, diseño de arquitectura y configuración del entorno base. La documentación y las instrucciones de despliegue se irán actualizando a medida que avancemos en las iteraciones.

Plataforma web basada en **Angular** y **Spring Boot** para conectar necesidades puntuales de apoyo en el barrio con personas dispuestas a compartir su tiempo, conocimientos o habilidades de forma organizada, accesible, segura e inclusiva (**Reto 04** — 2º DAW, Zabalburu Ikastetxea).

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-yellow?style=flat-square)
![Version](https://img.shields.io/badge/version-0.0.1--SNAPSHOT-blue?style=flat-square)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-API%20REST-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-Frontend-DD0031?style=flat-square&logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

[Objetivos](#-objetivos-del-proyecto) · [Stack previsto](#-stack-tecnológico-previsto) · [Hoja de ruta](#-hoja-de-ruta) · [Estructura](#-estructura-del-repositorio) · [Equipo](#-equipo-de-desarrollo)

---

## 🎯 Objetivos del proyecto

**AuzoSarea** nace para dar respuesta a la dispersión de las redes de apoyo vecinal, ofreciendo una herramienta digital accesible que facilite la solidaridad y la interdependencia en el barrio:

- **Conexión organizada:** Gestión de solicitudes de ayuda (trámites, gestiones digitales, idiomas, acompañamiento, refuerzo escolar, dudas tecnológicas) y ofrecimientos de disponibilidad o habilidades.
- **Perfiles y permisos (RBAC):** Diferentes roles dentro de la comunidad (solicitantes, voluntarios/as, coordinación y acompañamiento digital, administración).
- **Accesibilidad e inclusión:** Interfaz clara, sencilla e inclusiva para personas con distintos niveles de competencia digital.
- **Arquitectura evolutiva:** Desarrollo incremental desde una primera API REST funcional hacia una solución modular basada en servicios independientes, punto de entrada común, seguridad, configuración externa y contenedores.

---

## 🛠️ Stack tecnológico previsto

| Capa              | Tecnología                               | Estado              |
|:----------------- |:---------------------------------------- |:-------------------:|
| **Frontend**      | Angular (SPA desacoplada)                | 🔜 En planificación |
| **Backend**       | Java 21 + Spring Boot (API REST)         | 🔜 En planificación |
| **Seguridad**     | Spring Security + RBAC                   | 🔜 En planificación |
| **Base de datos** | H2 (`dev`) / MySQL o PostgreSQL (`prod`) | 🔜 En planificación |
| **Contenedores**  | Docker & Docker Compose                  | 🔜 En planificación |
| **CI/CD**         | GitHub Actions                           | 🔜 En planificación |

---

## 🗺️ Hoja de ruta

- [x] Creación y estructura inicial del repositorio...
- [x] Definición de flujo de trabajo...
- [ ] Análisis de requisitos, perfiles y permisos...
- [ ] Diseño de arquitectura, modelo de datos...
- [ ] Configuración del backend...
- [ ] Configuración del frontend...
- [ ] Evolución modular, API Gateway y dockerización completa...
- [ ] Pipeline de integración continua...
- [ ] Fase de testeo colaborativo con **ASIR**, corrección de incidencias y documentación final...

---

## 📁 Estructura del repositorio

```text
auzosarea/
├── .github/        # Workflows de CI y plantillas de Issues/PRs
├── docker/         # Dockerfiles y docker-compose.yml (en progreso)
├── docs/           # Análisis, arquitectura y maquetas de referencia
├── backend/        # API REST en Spring Boot (Java 21 + Maven)
├── frontend/       # Aplicación web en Angular
├── CONTRIBUTING.md # Estrategia de ramas, commits y flujo de PRs
├── LICENSE.md      # Licencia MIT
└── README.md
```

---

## 🚀 Puesta en marcha

> ℹ️ *Las instrucciones detalladas de instalación, variables de entorno y ejecución (en local y con Docker Compose) se añadirán en esta sección en cuanto estén listas las configuraciones iniciales de `backend/`, `frontend/` y `docker/`.*

---

## 🤝 Contribución y Flujo de trabajo

Para colaborar en el repositorio, consulta nuestra [Guía de Contribución (CONTRIBUTING.md)](CONTRIBUTING.md), donde se detallan la estrategia de ramas (`main` / `develop` / `feat/*`), la convención de commits (*Conventional Commits*) y el flujo de Pull Requests.

---

## 👥 Equipo de Desarrollo

**Reto 04 — 2º DAW (Zabalburu Ikastetxea)**

- Asier
- Aitor
- Aaron
- Iker

*(Con la colaboración prevista del alumnado de **ASIR** en la fase de testeo y validación).*

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Consulta el archivo [LICENSE.md](LICENSE.md) para más información.

![Version](https://img.shields.io/badge/version-0.0.1--SNAPSHOT-blue?style=flat-square)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x%20%2F%204.x-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-18+-DD0031?style=flat-square&logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

<!-- TODO: Añadir badge de estado de Build/CI cuando se configure .github/workflows/ci.yml -->

[Inicio rápido](#-inicio-rápido) · [Configuración](#-configuración-y-variables-de-entorno) · [Uso y API](#-uso-y-ejemplos) · [Despliegue](#-despliegue-y-producción)

---

## Descripción general y Arquitectura

**AuzoSarea** conecta a personas del barrio con necesidades puntuales (gestiones digitales, trámites, idiomas, acompañamiento, refuerzo escolar, dudas tecnológicas) con personas dispuestas a compartir su tiempo, conocimientos o habilidades de forma organizada, accesible, segura e inclusiva.

Capacidades principales del sistema:

- **Control de acceso por perfiles (RBAC):** Diferentes roles comunitarios (persona solicitante, persona voluntaria/oferente, perfil de coordinación/acompañamiento digital y administración).
- **Gestión integral de ayuda mutua:** Solicitudes de ayuda, ofrecimientos de capacidades, participación, seguimiento de acciones e iniciativas comunitarias.
- **Accesibilidad e inclusión:** Interfaz clara pensada para personas con distintos niveles de autonomía digital.
- **Evolución modular:** Preparado para pasar de una primera API REST funcional a una arquitectura basada en servicios independientes con punto de entrada común (API Gateway), configuración externa y despliegue en contenedores.

### Diagrama de arquitectura

```mermaid

```
