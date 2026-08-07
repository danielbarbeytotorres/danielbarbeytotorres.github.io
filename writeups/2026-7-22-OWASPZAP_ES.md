---
layout: post
title: "Metodología DAST con OWASP ZAP"
date: 2026-7-22
---

## Introducción

Como continuación al trabajo de modelado de amenazas realizado en la fase de diseño, la asignatura Desarrollo Seguro de Software y Auditoría del Máster en Ciberseguridad de la UNIR planteó una tercera actividad centrada en la fase opuesta del ciclo de vida del software: la validación de la seguridad de una aplicación **ya desplegada**, mediante una auditoría técnica de tipo **DAST** (*Dynamic Application Security Testing*).

Si el modelado de amenazas responde a la pregunta «¿qué podría salir mal?» antes de construir el sistema, la auditoría dinámica responde a «¿qué ha salido mal?» sobre un sistema real y en ejecución, analizando su comportamiento frente a peticiones maliciosas sin necesidad de acceso al código fuente. Esta actividad, de carácter individual, exigía elaborar un **informe de auditoría técnica de seguridad** completo, con la estructura y el rigor que emplearía una consultora de ciberseguridad real.

## Contexto y antecedentes

El escenario planteado retomaba a la empresa ficticia **Librería On-Line S.A.**, que en este caso había sufrido un incidente real: un acceso no autorizado a su plataforma web había comprometido las credenciales de sus clientes, y la filtración había trascendido a los medios de comunicación, provocando una crisis de confianza y una pérdida sensible de cuota de mercado frente a la competencia.

Ante esta situación, la dirección de la compañía contrató a la consultora especializada **SWseguro S.A.** para realizar una auditoría técnica de seguridad de la aplicación web, identificar los vectores de ataque explotados o explotables —con especial atención al mecanismo de autenticación— y proponer un plan de remediación viable tanto técnica como económicamente.

## Objetivos de la auditoría

Se establecieron cuatro objetivos específicos, alineados con el objetivo principal de evaluar en profundidad la seguridad de la infraestructura web:

- **Objetivo n.º 1:** enumeración y análisis de las vulnerabilidades existentes, con especial detalle en el mecanismo de autenticación de la interfaz web.
- **Objetivo n.º 2:** establecimiento de un nivel de riesgo objetivo mediante el estándar **CVSS** (*Common Vulnerability Scoring System*) para cada vulnerabilidad detectada.
- **Objetivo n.º 3:** diseño de un catálogo de controles y salvaguardas que reduzcan el riesgo por debajo de niveles asumibles, teniendo en cuenta las limitaciones económicas y de contexto de la empresa.
- **Objetivo n.º 4:** diseño de un soporte de continuidad de negocio que permita recuperar la confianza de los clientes y la posición competitiva perdida.

## Alcance y limitaciones

### Componentes técnicos

El alcance se centró en los mecanismos de autenticación y control de acceso mediante los cuales los clientes inician sesión, así como en las interfaces de servicios web que comunican el *frontend* con los sistemas internos de la organización.

### Entorno

Para no comprometer la continuidad de negocio ni la disponibilidad real del servicio durante la ejecución de las pruebas, la auditoría se realizó sobre una instancia equivalente que replica la infraestructura y funcionalidades de la aplicación original. En este caso, dicha instancia se desplegó utilizando **Google Gruyere**, una aplicación web deliberadamente vulnerable desarrollada por Google con fines formativos, que resulta idónea para practicar sin poner en riesgo sistemas de producción.

### Limitaciones y exclusiones

Quedaron explícitamente fuera del perímetro de esta auditoría:

- Las auditorías de código fuente (SAST), cubiertas en actividades previas.
- Las pruebas de denegación de servicio (DoS/DDoS) sobre la disponibilidad de la red.
- Las pruebas de ingeniería social o intrusión física dirigidas al personal de la organización.

## Metodología aplicada

El análisis se estructuró en cuatro fases secuenciales, empleando **OWASP ZAP** (*Zed Attack Proxy*) como herramienta principal de auditoría.

### Fase 1: Crawling

Se utilizó la funcionalidad *Spider* de OWASP ZAP para rastrear de forma automatizada la URL objetivo, generando un mapa completo del sitio —enlaces, formularios y parámetros— necesario como base para los análisis dinámicos posteriores.

### Fase 2: Escaneo pasivo

A continuación, se examinó el tráfico HTTP/HTTPS entrante y saliente de forma pasiva, es decir, sin introducir alteraciones sobre el servidor. El objetivo fue identificar vulnerabilidades derivadas de configuraciones deficientes, como la ausencia de cabeceras de seguridad o una gestión inadecuada de sesiones. Para ello se navegó manualmente por la aplicación utilizando el navegador integrado en el HUD de ZAP, simulando acciones habituales: creación de cuentas, inicio y cierre de sesión, publicación de comentarios y carga de imágenes.

### Fase 3: Escaneo activo

Una vez generada la topología completa de la aplicación, se procedió a interactuar con ella de forma activa y controlada, alterando parámetros e inyectando distintos *payloads* para descubrir vulnerabilidades de mayor severidad. Este análisis se ejecutó bajo la política de escaneo por defecto de OWASP ZAP, habilitando las reglas de exploración para los vectores de mayor impacto.

### Fase 4: Auditoría del informe

Por último, se realizó una revisión manual de la totalidad de las alertas generadas por el escáner automático. Este paso es imprescindible: ninguna herramienta de escaneo automatizado está exenta de generar falsos positivos, por lo que cada hallazgo se contrastó individualmente antes de incluirlo en el informe final, garantizando que este únicamente reflejase riesgos reales y confirmados.

## Recursos y organización

La auditoría fue ejecutada siguiendo la estructura de un equipo de consultoría especializado, utilizando como recursos técnicos un laboratorio virtualizado aislado con la instancia objeto de análisis, OWASP ZAP como herramienta de intercepción y escaneo, y un navegador integrado con HUD para el análisis del tráfico en tiempo real.

## Resumen ejecutivo

El análisis reveló un conjunto de vulnerabilidades entre las que destacan la ausencia de protección frente a **CSRF**, una vulnerabilidad de **Cross-Site Scripting (XSS)** y la falta de configuración de la cabecera **Content-Security-Policy**. La combinación de estas tres debilidades resulta especialmente preocupante, ya que permite a un atacante encadenar técnicas para robar y suplantar sesiones de usuarios legítimos: el XSS proporciona el vector de inyección, y la ausencia de CSP y de tokens anti-CSRF elimina las dos barreras que normalmente contendrían su impacto.

## Hallazgos técnicos

A continuación se detallan las tres vulnerabilidades confirmadas, documentadas conforme al formato exigido en cualquier informe de auditoría técnica profesional: descripción, evidencia, severidad cuantificada mediante CVSS y remediación recomendada.

### VULN-001: Ausencia de tokens anti-CSRF

| Campo | Detalle |
|---|---|
| **Comentario del auditor** | La aplicación no implementa medidas de protección frente a ataques CSRF (*Cross-Site Request Forgery*): el servidor confía ciegamente en la sesión del usuario sin verificar que la acción haya sido solicitada de forma intencionada. |
| **Evidencia técnica** | Se identificaron formularios críticos —como `/cart/review.php` y `/guestbook.php`— cuyas peticiones POST se procesan sin ningún identificador único de validación ni parámetros ocultos de seguridad. |
| **Gravedad** | **MEDIA (5.4)** — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L/A:N` |
| **Remediación** | Adoptar una biblioteca de protección anti-CSRF contrastada, como CSRFGuard de OWASP, y garantizar previamente que la aplicación esté libre de XSS, dado que la mayoría de defensas anti-CSRF pueden eludirse mediante código controlado por el atacante. |

### VULN-002: Cabecera Content-Security-Policy no configurada

| Campo | Detalle |
|---|---|
| **Comentario del auditor** | La aplicación no incorpora controles en las respuestas HTTP que permitan al navegador determinar qué fuentes de contenido son confiables, debilitando la defensa frente a ataques de inyección y XSS. |
| **Evidencia técnica** | La inspección de las cabeceras de respuesta emitidas por el servidor confirmó la ausencia del campo `Content-Security-Policy`. |
| **Gravedad** | **BAJA (3.1)** — `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:N/I:L/A:N` |
| **Remediación** | Configurar el servidor web, servidor de aplicaciones o balanceador de carga para establecer una cabecera Content-Security-Policy adecuada al contexto de la aplicación. |

### VULN-003: Cross-Site Scripting (XSS)

| Campo | Detalle |
|---|---|
| **Comentario del auditor** | La vulnerabilidad se origina en la ausencia de validación, filtrado o codificación de los datos introducidos por el usuario antes de reflejarlos en la respuesta HTTP, permitiendo la ejecución de código arbitrario en el navegador de la víctima. Su explotación podría derivar en robo de cookies de sesión, secuestro de sesiones activas o redirección a sitios maliciosos, con un impacto especialmente severo si la víctima mantiene una sesión autenticada. |
| **Evidencia técnica** | Se confirmó la vulnerabilidad en `/guestbook.php`, introduciendo una cadena de prueba a través del parámetro `comment` en una petición POST. |
| **Gravedad** | **ALTA (8.2)** — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N` |
| **Remediación** | Implantar un modelo consistente de validación de entrada y codificación de salida en función del contexto (HTML, JavaScript, URL), tratando todo dato de usuario como no confiable. Se recomienda el uso de librerías consolidadas como OWASP ESAPI, reforzado con una cabecera Content-Security-Policy correctamente configurada. |

## Plan de acción

La remediación propuesta se estructuró en tres fases sucesivas, priorizadas según la criticidad de cada hallazgo:

**Fase 1 — Remediación inmediata:** Neutralización de las vulnerabilidades de riesgo alto y medio, implementando un mecanismo centralizado de filtrado de entradas en los formularios interactivos (XSS) y desplegando tokens anti-CSRF en las operaciones sensibles.

**Fase 2 — Consolidación perimetral y de sesión:** Una vez mitigados los riesgos altos y medios, se recomienda reforzar la defensa en profundidad mediante una configuración robusta de la cabecera Content-Security-Policy y de los atributos de cookie `HttpOnly`, `Secure` y `SameSite`, reduciendo el impacto de futuras vulnerabilidades similares.

**Fase 3 — Mejora continua y prevención:** Para evitar la recurrencia del incidente, la seguridad debe integrarse de forma permanente en el ciclo de vida del desarrollo, mediante auditorías periódicas que combinen análisis dinámicos automatizados con pruebas de penetración manuales.

## Conclusiones

El análisis técnico permitió determinar que el incidente de seguridad original de Librería On-Line S.A. tuvo su origen en una falta de validación de datos y en una confianza excesiva en las peticiones procedentes del cliente, agravada por la ausencia de medidas de protección básicas y ampliamente estandarizadas en la industria, como la cabecera Content-Security-Policy.

Más allá de las vulnerabilidades concretas identificadas, esta actividad reforzó una idea central en la auditoría técnica de seguridad: el valor de un informe no reside únicamente en encontrar fallos, sino en comunicarlos con la estructura, la trazabilidad (CVSS) y el pragmatismo económico necesarios para que una organización real pueda actuar sobre ellos. Un hallazgo sin una remediación viable y priorizada tiene un valor práctico muy limitado.