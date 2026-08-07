---
layout: post
title: "Seguridad desde el Diseño: Threat Modeling, Casos de Abuso y Análisis de Riesgos con STRIDE, DREAD y CAPEC"
date: 2026-6-5
---

## Introducción

En el marco de la asignatura Desarrollo Seguro de Software y Auditoría del Máster en Ciberseguridad de la UNIR, realicé una actividad centrada en una de las fases más determinantes —y con frecuencia más desatendidas— del ciclo de vida de desarrollo seguro de software (S-SDLC): la incorporación de la seguridad desde las etapas de **requisitos y diseño**, con carácter previo a la escritura de una sola línea de código.

Mientras que un análisis de código (SAST) o una auditoría dinámica (DAST) evalúan una aplicación ya construida, el enfoque de esta actividad parte de la premisa contraria: anticipar las amenazas antes de que el sistema exista, mediante técnicas de **modelado de amenazas** (*threat modeling*), especificación de **requisitos de seguridad** y desarrollo de **casos de abuso**. Esta disciplina, conocida en la industria como *Secure by Design* o *Shift-Left Security*, resulta sustancialmente más eficiente en términos de coste y riesgo que corregir vulnerabilidades una vez el software se encuentra en producción.

## Contexto de la actividad

El escenario propuesto planteaba a la empresa de desarrollo de software **SWseguro S.A.**, encargada de construir una aplicación de venta de libros en línea para la compañía ficticia **Librería On-Line S.A.** La arquitectura definida constaba de tres capas: un cliente (navegador), un servidor web con la lógica de negocio y un servidor de base de datos que almacenaría información de clientes, pedidos y, de forma especialmente sensible, **datos de tarjetas de crédito** sujetos a los requisitos de la norma **PCI DSS**.

A partir de esta arquitectura y de un diagrama de casos de uso y abuso proporcionado como punto de partida, se debían desarrollar los siguientes entregables: una matriz de control de acceso, un caso de abuso, un caso de uso de seguridad, la especificación de requisitos de seguridad, un modelo de amenazas mediante herramienta especializada y una valoración cuantitativa del riesgo asociado a cada amenaza identificada.

## Matriz de control de acceso a los datos

El primer paso consistió en definir, para cada rol del sistema (Administrador, Cliente y Agente de Ventas), los privilegios de acceso —Crear, Leer, Actualizar y Eliminar (**CRUD**)— sobre cada categoría de datos gestionada por la aplicación.

| Rol \\ Dato | Datos de cliente | Datos de productos | Datos de pedidos | Datos de tarjeta de crédito |
|---|---|---|---|---|
| **Administrador** | CRUD | CRUD | CRUD | D |
| **Cliente** | CRU | R | CR | CRUD |
| **Agente de ventas** | RU | CRU | R | — |

*Tabla 1. Matriz de control de acceso.*

Cabe destacar una decisión de diseño deliberada: el rol de Administrador únicamente dispone de permiso de eliminación (**D**) sobre los datos de tarjeta de crédito, careciendo de capacidad para crearlos, leerlos o modificarlos. Esta restricción responde directamente a los principios de **mínimo privilegio** y **necesidad de conocer** exigidos por PCI DSS, evitando que personal interno con acceso administrativo pueda exponer o manipular datos financieros sensibles de los clientes.

## Caso de abuso: "Inundar el sistema"

Los casos de abuso constituyen la contrapartida de los casos de uso: en lugar de describir cómo un usuario legítimo interactúa con el sistema, documentan cómo un actor malicioso podría explotarlo. Se especificó el caso de abuso «Inundar el sistema», correspondiente a la categoría **D (Denial of Service)** del modelo **STRIDE**.

| Campo | Descripción |
|---|---|
| **Descripción** | El atacante envía peticiones falsas de forma masiva al servidor web para agotar sus recursos, dejándolo inaccesible. |
| **Objetivo del atacante** | Interrumpir la disponibilidad del servicio de Librería On-Line S.A. |
| **Categoría STRIDE** | D – Denial of Service |
| **Actor** | Cibercriminal |
| **Precondición** | Acceso a la red y conocimiento de la URL o IP pública del servidor web. |
| **Secuencia normal** | 1. El atacante despliega una red de bots (*botnet*). 2. Se lanzan peticiones masivas al puerto 443 del servidor. 3. El servidor satura su cola de espera. 4. El servicio deja de responder a los clientes legítimos. |
| **Alcance** | Pérdida de ventas, daño reputacional e interrupción total o parcial de la infraestructura lógica. |
| **Mitigación propuesta** | Firewall de aplicaciones web (WAF), balanceadores de carga y sistemas de detección/prevención de intrusiones (IDS/IPS). |
| **Patrón CAPEC** | CAPEC-125: Flooding |

*Tabla 2. Caso de abuso «Inundar el sistema».*

## Caso de uso de seguridad: "Autenticación"

De forma complementaria, se especificó un caso de uso de seguridad para el proceso de autenticación, orientado a garantizar que únicamente los usuarios legítimos accedan a las funciones y datos correspondientes a su rol.

| Campo | Descripción |
|---|---|
| **Identificador** | CUS-01 |
| **Objetivo** | Verificación segura y robusta del usuario antes de conceder acceso a funciones y datos. |
| **Actores** | Cliente, Administrador, Agente de Ventas |
| **Precondición** | Usuario previamente registrado; comunicación establecida sobre el puerto 443. |
| **Secuencia normal** | 1. El usuario accede al formulario de acceso. 2. Introduce sus credenciales. 3. El sistema cifra el mensaje para evitar su interceptación y lo envía al servidor. 4. El servidor valida las credenciales contra la base de datos; si son correctas, concede el acceso y registra el evento. |
| **Postcondición** | El usuario legítimo accede a su sesión privada; a un atacante se le deniega el acceso y el intento fallido queda registrado. |
| **Prioridad** | Alta / Crítica |
| **Amenazas mitigadas** | Obtención de contraseña, interceptación de comunicaciones, robo de información de tarjeta. |

*Tabla 3. Caso de uso de seguridad «Autenticación».*

## Especificación de requisitos de seguridad

A partir del análisis anterior, se derivaron requisitos de seguridad concretos, distinguiendo entre requisitos **funcionales** (positivos, describen qué debe hacer el sistema) y **no funcionales** (negativos, describen restricciones sobre cómo debe comportarse):

**Requisitos funcionales:**

- **RF1 — Bloqueo por intentos fallidos:** el sistema debe bloquear temporalmente la cuenta tras un número configurable de intentos de autenticación fallidos consecutivos.
- **RF2 — Política de contraseñas robustas:** el sistema debe exigir, en el registro y en el cambio de contraseña, una longitud mínima y la inclusión de determinados tipos de caracteres.
- **RF3 — Cierre de sesión por inactividad:** el sistema debe finalizar automáticamente la sesión tras un periodo configurable de inactividad, exigiendo una nueva autenticación.

**Requisitos no funcionales:**

- **RNF1 — Criptografía de credenciales:** las credenciales no deben almacenarse en texto claro en ningún caso, debiendo emplearse algoritmos de *hashing* seguros.
- **RNF2 — Gestión opaca de errores:** los mensajes de error de autenticación deben ser genéricos, evitando la enumeración de nombres de usuario válidos.

## Modelado de amenazas con TAMT

La parte central de la actividad consistió en la elaboración de un **modelo de amenazas** utilizando la herramienta **Threat Analysis and Modeling Tool (TAMT)** de Microsoft, a partir de un diagrama de flujo de datos (DFD) que representa los componentes del sistema, los flujos de información entre ellos y los límites de confianza.

![DFD](/img/SD_2.png)

*Figura 1. Diagrama realizado con la herramienta TAMT. Elaboración propia.*

Del análisis automático generado por la herramienta se seleccionaron cinco amenazas representativas, documentando para cada una su técnica de ataque, el patrón de ataque **CAPEC** (*Common Attack Pattern Enumeration and Classification*) correspondiente, la vulnerabilidad **CWE** subyacente y su medida de mitigación:

| # | Amenaza | Patrón CAPEC | CWE asociada | Mitigación |
|---|---|---|---|---|
| 1 | Posible inyección SQL sobre la base de datos de credenciales y productos | CAPEC-66: SQL Injection | CWE-89: Improper Neutralization of Special Elements used in an SQL Command | Uso de consultas parametrizadas |
| 2 | Interrupción o caída del servidor web | CAPEC-125: Flooding | CWE-400: Uncontrolled Resource Consumption | WAF, balanceo de carga, IDS/IPS |
| 3 | Control de acceso débil sobre un recurso (fuga de información técnica) | CAPEC-118: Gathering Information | CWE-200: Exposure of Sensitive Information to an Unauthorized Actor | Mensajes de error genéricos y ocultación de cabeceras de versión |
| 4 | Cross-Site Scripting (XSS) | CAPEC-63: Cross-Site Scripting | CWE-79: Improper Neutralization of Input During Web Page Generation | Validación estricta de entradas de usuario |
| 5 | Suplantación del almacén de datos (base de datos) | CAPEC-141: Accessing Functionality Not Properly Constrained by ACLs | CWE-287: Improper Authentication | Autenticación robusta entre servicios y rotación de claves |

*Tabla 4. Amenazas identificadas mediante TAMT.*

## Valoración del riesgo mediante el modelo DREAD

Identificar una amenaza no es suficiente: es necesario priorizarla. Para ello se aplicó el modelo cuantitativo **DREAD**, que evalúa cada amenaza según cinco criterios —*Damage* (daño), *Reproducibility* (reproducibilidad), *Exploitability* (facilidad de explotación), *Affected users* (usuarios afectados) y *Discoverability* (facilidad de descubrimiento)—, puntuados de 1 a 3. El riesgo se obtiene como el producto de la probabilidad de ocurrencia (R + E + DI) por el impacto potencial (D + A):

> **Riesgo** = **Probabilidad** × **Impacto** = (R + E + DI) × (D + A)

| # | Amenaza | R | E | DI | D | A | P (R+E+DI) | I (D+A) | Riesgo (P×I) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | SQL Injection | 3 | 2 | 2 | 3 | 3 | 7 | 6 | **42** |
| 2 | Caída del servidor web | 3 | 3 | 3 | 2 | 3 | 9 | 5 | **45** |
| 3 | Control de acceso débil | 3 | 3 | 3 | 2 | 1 | 9 | 3 | **27** |
| 4 | Cross-Site Scripting | 3 | 3 | 2 | 2 | 2 | 8 | 4 | **32** |
| 5 | Suplantación de la base de datos | 2 | 2 | 2 | 3 | 3 | 6 | 6 | **36** |

*Tabla 5. Valoración del riesgo mediante el modelo DREAD.*

Esta cuantificación permite establecer un orden de prioridad objetivo para la remediación: en este caso, la denegación de servicio (45) y la inyección SQL (42) requerirían atención inmediata, seguidas de la suplantación de la base de datos (36), el Cross-Site Scripting (32) y, en último lugar, el control de acceso débil (27).

## Conclusión

Esta actividad puso de manifiesto que la seguridad del software no debería concebirse como una capa añadida al final del desarrollo, sino como un requisito que debe especificarse, diseñarse y validarse desde las fases más tempranas del ciclo de vida. El uso combinado de matrices de control de acceso, casos de abuso, especificación formal de requisitos y modelado de amenazas mediante metodologías reconocidas —STRIDE para la categorización, CAPEC y CWE para la trazabilidad frente a taxonomías estándar de la industria, y DREAD para la cuantificación del riesgo— constituye una metodología replicable y aplicable a cualquier proyecto de software, independientemente de su tamaño o sector.

En definitiva, anticipar las amenazas durante el diseño no solo reduce significativamente el coste de remediación respecto a corregir vulnerabilidades en producción, sino que permite tomar decisiones arquitectónicas informadas —como las salvaguardas de PCI DSS reflejadas en la matriz de control de acceso— antes de que dichas decisiones resulten costosas o inviables de revertir.
