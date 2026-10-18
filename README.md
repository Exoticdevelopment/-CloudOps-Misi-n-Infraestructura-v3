# ☁️ CloudOps: Misión Infraestructura v3

> **Juego educativo de ingeniería de software** — Toma decisiones reales de infraestructura cloud bajo presión, aprende conceptos DevOps y compite contra tus compañeros.

<p align="center">
  <a href="https://exoticdevelopment.github.io/cloudops-mision-infraestructura/"><img src="https://img.shields.io/badge/▶_JUGAR_AHORA-en_el_navegador-00e5ff?style=for-the-badge" alt="Jugar ahora"/></a>
</p>

![Incidente en curso: Terraform state bloqueado](docs/juego.png)

---

## 📖 Historia

Son las **2:47 AM** del viernes. **NovaCorp** maneja los servidores de salud, transacciones bancarias y logística de toda Latinoamérica. De repente, los sistemas comienzan a **fallar en cascada**. El equipo senior está dormido, el CTO está en un vuelo a Tokio. Eres el único ingeniero disponible.

**¿Puedes mantener la infraestructura viva?**

---

## 🎮 Descripción del Juego

**CloudOps: Misión Infraestructura** es un juego de quiz interactivo ambientado en un entorno de operaciones cloud real. El jugador actúa como ingeniero DevOps/SRE de guardia y debe diagnosticar y resolver incidentes de producción antes de que los sistemas colapsen.

El juego está diseñado para estudiantes de **Ingeniería de Software** como herramienta de aprendizaje lúdico, reforzando conceptos clave de infraestructura, DevOps y arquitectura de sistemas distribuidos.

---

## 👥 Modos de Juego

![Registro de jugadores](docs/lobby.png)

El juego soporta entre **1 y 6 jugadores** en modo multijugador por turnos:

- Cada jugador crea un nombre de usuario y alias.
- El juego alterna turnos entre los jugadores.
- Al inicio de cada turno se muestra el marcador con posiciones en tiempo real.
- Se otorga una insignia de alerta cuando un jugador está a punto de ser superado en el ranking.

---

## 🤖 Personaje: NEXO

**NEXO** es el asistente de inteligencia artificial del juego. Es una IA de operaciones cloud creada por el equipo de infraestructura de NovaCorp. Cumple las siguientes funciones:

- **Guía narrativa:** introduce el contexto de cada incidente.
- **Indicador de estado:** cambia su expresión y diálogo según la gravedad del sistema (`😊 estable`, `😟 advertencia`, `😰 crítico`).
- **Feedback educativo:** explica el concepto técnico detrás de cada decisión, correcta o incorrecta.

---

## ⚙️ Mecánicas de Juego

### Métricas del Sistema
El jugador monitorea tres métricas en tiempo real:

| Métrica | Umbral Advertencia | Umbral Crítico |
|---|---|---|
| **CPU Usage** | 70% | 90% |
| **RAM Usage** | 75% | 90% |
| **Latencia de Red** | — | — |

Si las métricas alcanzan niveles críticos, el sistema entra en estado de colapso inminente.

### Incidentes de Producción
Cada ronda presenta un **incidente real** con:
- Título y descripción del problema
- Pistas técnicas (logs, métricas, herramientas de diagnóstico)
- Un temporizador de cuenta regresiva
- Contenido educativo revelado tras la respuesta

### Acciones Disponibles

| Acción | Tecla | Descripción |
|---|---|---|
| 🔄 **Reiniciar Pod** | `1` | Kubernetes — Reinicia el contenedor/servicio caído |
| 📈 **Escalar Cluster** | `2` | HPA — Aumenta réplicas o recursos disponibles |
| ⏪ **Rollback Deploy** | `3` | CD — Revierte a la versión anterior estable |
| ⚖️ **Load Balancer** | `4` | LB — Redistribuye tráfico entre nodos/regiones |
| 🗄️ **Reiniciar DB** | `5` | RDS — Libera conexiones y reinicia la base de datos |
| 🔥 **Deploy Hotfix** | `6` | CI — Aplica un parche urgente en producción |

### Sistema de Puntuación
- Cada incidente tiene una puntuación base (130–180 puntos).
- **Racha correcta:** resolver 3 incidentes consecutivos activa un bonus de +50%.
- Responder incorrectamente descuenta puntos y consume una **vida** (máx. 3 vidas por jugador).
- El jugador puede quedarse sin vidas, terminando su turno.

### Progresión y Niveles
- El jugador acumula **XP** con cada incidente resuelto.
- Cada 500 XP se sube de nivel, aumentando la frecuencia y dificultad de los incidentes.
- Se pueden desbloquear **habilidades** a lo largo de la partida.

### Habilidades Desbloqueables

| Habilidad | Descripción |
|---|---|
| ☸️ Kubernetes Basics | Orquestación de contenedores |
| 🐳 Docker Containers | Gestión de imágenes y contenedores |
| ⚙️ CI/CD Pipelines | Integración y entrega continua |
| ⚖️ Load Balancing | Balanceo de carga y distribución de tráfico |
| 🗄️ Database Ops | Operaciones de base de datos en producción |
| 🔒 Cloud Security | Seguridad en entornos cloud |

---

## 🧠 Catálogo de Incidentes

El juego incluye **19 incidentes** basados en escenarios reales de producción:

| Incidente | Tecnología | Solución Correcta |
|---|---|---|
| Pod en CrashLoopBackOff | Kubernetes | Reiniciar Pod |
| Spike de tráfico 10x usuarios | Auto Scaling / HPA | Escalar Cluster |
| Deploy fallido v2.4.1 | CI/CD / GitOps | Rollback Deploy |
| Latencia alta entre regiones | GeoDNS / AWS | Load Balancer |
| Timeout en conexiones PostgreSQL | Connection Pool / RDS | Reiniciar DB |
| Memory leak en analytics-worker | Prometheus / Monitoreo | Deploy Hotfix |
| Container Docker OOMKilled | Resource Limits | Reiniciar Pod |
| Certificado SSL expirado | Let's Encrypt / TLS | Deploy Hotfix |
| Ataque DDoS detectado | WAF / AWS Shield | Load Balancer |
| Pipeline CI/CD bloqueado | GitHub Actions | Rollback Deploy |
| Elasticsearch cluster en estado RED | ELK Stack / Shards | Reiniciar Pod |
| Redis expulsando claves | Cache / Escalado | Escalar Cluster |
| Nginx 502 Bad Gateway masivo | Reverse Proxy | Reiniciar Pod |
| Kafka consumer lag 847k mensajes | Apache Kafka / Mensajería | Escalar Cluster |
| Terraform state bloqueado | IaC / State File | Rollback Deploy |
| DNS apuntando a servidor deprecado | Route53 / TTL | Deploy Hotfix |
| Circuit Breaker abierto | Microservicios / Resilience4j | Reiniciar Pod |
| Lambda function timeout en S3 | AWS Lambda / Serverless | Deploy Hotfix |
| Nodo Kubernetes en NotReady | Kubelet / Control Plane | Reiniciar Pod |

---

## 📚 Conceptos Educativos Cubiertos

El juego enseña y refuerza los siguientes conceptos de ingeniería de software:

- **Kubernetes:** Pods, CrashLoopBackOff, HPA, kubelet, nodos, circuit breaker
- **Docker:** Contenedores, OOMKilled, límites de recursos
- **CI/CD:** GitHub Actions, ArgoCD, rollback, pipelines, GitOps
- **Bases de Datos:** Connection pool, PostgreSQL, Redis, Elasticsearch
- **Cloud AWS:** Auto Scaling, Lambda, S3, Route53, CloudWatch, AWS Shield
- **Redes:** Load Balancer, GeoDNS, Nginx, DNS, TTL, latencia
- **Mensajería:** Apache Kafka, consumer lag, particiones
- **IaC:** Terraform, state file, drift de infraestructura
- **Seguridad:** SSL/TLS, DDoS, WAF, certificados
- **Observabilidad:** Prometheus, Datadog, logs, métricas

---

## 🕹️ Controles

| Tecla | Acción |
|---|---|
| `1` | Reiniciar Pod |
| `2` | Escalar Cluster |
| `3` | Rollback Deploy |
| `4` | Load Balancer |
| `5` | Reiniciar DB |
| `6` | Deploy Hotfix |
| `P` / `ESC` | Pausar / Reanudar |

---

## 🚀 Cómo Jugar

1. Juega en línea en **[exoticdevelopment.github.io/cloudops-mision-infraestructura](https://exoticdevelopment.github.io/cloudops-mision-infraestructura/)**, o descarga el repo y abre `index.html` en cualquier navegador moderno.
2. Selecciona el número de jugadores (1–6).
3. Ingresa el nombre y usuario de cada jugador.
4. Lee la introducción de NEXO y presiona **🚀 COMENZAR MISIÓN**.
5. Cuando aparezca un incidente, lee el contexto y las pistas, y selecciona la acción correcta antes de que se agote el tiempo.
6. Aprende del feedback educativo de NEXO tras cada decisión.
7. ¡El jugador con mayor puntaje al final gana!

> **No requiere instalación.** Es un solo archivo HTML autocontenido (sin internet solo se pierden las fuentes de Google).

---

## 👨‍💻 Equipo de Desarrollo

| Nombre | Rol |
|---|---|
| **Miguel Ángel González** | 🛠️ Desarrollador Principal — Arquitectura del juego, lógica de incidentes, sistema de puntuación y mecánicas de juego |
| **Sebastián Aponza** | 🎨 Diseñador UI/UX — Identidad visual, estética cyberpunk/sci-fi, paleta de colores y experiencia de usuario |
| **Daniel Celis** | 📚 Diseñador de Contenido Educativo — Definición de incidentes, textos educativos, pistas técnicas y validación de conceptos DevOps |

---

## 🏫 Contexto Académico

Proyecto desarrollado para la asignatura de **Ingeniería de Software** como herramienta interactiva de aprendizaje de conceptos DevOps, infraestructura cloud y operaciones de sistemas distribuidos.

---

## 🛠️ Tecnologías

- **HTML5 / CSS3 / JavaScript** (Vanilla — sin dependencias externas)
- Fuentes: [Orbitron](https://fonts.google.com/specimen/Orbitron), [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono), [Exo 2](https://fonts.google.com/specimen/Exo+2) (Google Fonts)
- Compatible con cualquier navegador moderno (Chrome, Firefox, Edge, Safari)
