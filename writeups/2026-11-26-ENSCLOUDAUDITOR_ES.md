---
layout: post
title: "HERRAMIENTA PROPIA - ENS-Cloud-Auditor"
date: 2026-11-26
---

# ENS-Cloud-Auditor: cuando el cumplimiento normativo deja de ser un PDF y se convierte en código
 
Hay un momento en todo proyecto de ciberseguridad en la nube en el que te das cuenta de que el problema no es *técnico*, sino de **traducción**. Por un lado tienes un Real Decreto, el 311/2022, que exige "control de acceso", "protección de la información" o "trazabilidad". Por otro, tienes una cuenta de AWS con cientos de recursos, security groups, buckets y políticas IAM. Nadie, ni el auditor más experimentado, puede mirar un PDF de 40 páginas del Esquema Nacional de Seguridad (ENS) y saber, de un vistazo, si un bucket S3 concreto cumple o no.
 
**ENS-Cloud-Auditor** nace para cerrar esa brecha: es una plataforma de *Governance, Risk & Compliance* (GRC) que convierte el ENS y la ISO/IEC 27001:2022 en **controles ejecutables** sobre una cuenta real de AWS, y que entrega el resultado no como un informe estático, sino como un *pipeline* que se puede integrar en cualquier flujo de CI/CD.
 
![Dashboard Ejecutivo ENS](/img/dashboard_preview.png)
 
---
 
## El problema que resuelve
 
Cualquier organización que presta servicios a la Administración Pública española, o que simplemente quiere alinear su infraestructura cloud con un marco serio de seguridad, se enfrenta a tres frentes a la vez:
 
1. **Normativo**: saber qué exige exactamente el ENS (RD 311/2022) y cómo se traduce eso a controles técnicos concretos.
2. **Técnico**: verificar, sobre una cuenta de AWS real, si esos controles se cumplen de verdad —no en la teoría de una política escrita, sino en la configuración efectiva de S3, IAM, CloudTrail o los Security Groups.
3. **Documental**: sostener todo lo anterior con los artefactos de gobernanza que cualquier auditoría exige: una Política de Seguridad de la Información, una Declaración de Aplicabilidad (SoA) y un Análisis de Riesgos.
ENS-Cloud-Auditor ataca los tres frentes a la vez. No es "un script que mira cuatro cosas en S3": es un motor de auditoría con un catálogo de controles desacoplado del código, un escáner blindado de AWS, un generador de informes multiformato y una puerta de calidad en CI/CD que puede bloquear un despliegue si el cumplimiento cae por debajo de un umbral.
 
---
 
## Qué hace, en concreto
 
El sistema evalúa **8 controles técnicos automatizados** sobre **5 servicios de AWS** (S3, IAM, CloudTrail, VPC/EC2 y EBS), más 1 control físico heredado de la certificación ENS Alta de AWS que queda documentado en la Declaración de Aplicabilidad. Estos controles están ponderados por criticidad y organizados en 4 dominios del ENS:
 
| Dominio ENS | Peso | Controles |
| :--- | :---: | :--- |
| **Control de Acceso** (`op.acc`) | 35% | Bloqueo de acceso público en S3, prohibición de políticas IAM con `*:*`, MFA en Root/consola + política de contraseñas ≥ 14 caracteres |
| **Protección de la Información** (`mp.info`) | 35% | Prevención de exposición pública, cifrado con AWS KMS en S3 y cifrado por defecto en EBS |
| **Explotación** (`op.exp`) | 15% | CloudTrail activo y multirregión |
| **Comunicaciones** (`mp.com`) | 15% | Cierre de puertos SSH/RDP y tráfico `-1` expuestos a `0.0.0.0/0` o `::/0` |
 
Sobre ISO/IEC 27001:2022, el proyecto mapea directamente **9 de los 93 controles del Anexo A** (un 9,7% de cobertura global, y un 17,6% del bloque de Controles Tecnológicos), incluyendo `A.5.15`, `A.5.17`, `A.7.1`, `A.8.2`, `A.8.3`, `A.8.5`, `A.8.15`, `A.8.20` y `A.8.24`.
 
Cada control no es solo un "PASS/FAIL": lleva asociados su severidad, su peso, el código ENS exacto, el control ISO equivalente, una descripción en lenguaje humano y, lo más útil del proyecto en el día a día, **el comando de AWS CLI exacto para remediarlo**.
 
### Un caso de estudio real, no solo una demo
 
Lo que distingue a este proyecto de un ejercicio académico es que se validó contra una **cuenta real de AWS** en `eu-west-1`, usando un usuario auditor de mínimo privilegio (la política gestionada `SecurityAudit` de AWS). El resultado fue un antes y un después:
 
| Fase | Puntuación ENS | Resultado |
| :--- | :---: | :--- |
| **Estado inicial** | 70,0% ❌ | 5 PASS / 3 FAIL — política de contraseñas débil, cifrado EBS desactivado y sin CloudTrail multirregión |
| **Post-remediación** | 85,0% ✅ | 7 PASS / 1 FAIL — umbral del 80% superado, remediación a coste cero vía AWS CLI |
 
| Antes (70,0% — No Conforme) | Después (85,0% — Conforme) |
| :---: | :---: |
| ![Auditoría AWS Antes](/img/audit_before_real.png) | ![Auditoría AWS Después](/img/audit_after_real.png) |
 
Todo el proceso —detección inicial, remediación por CLI y segunda pasada de auditoría— queda grabado en un vídeo de demostración (`docs/demo.mp4`) que muestra la ejecución del auditor en modo `--mock`, la evaluación ponderada de los controles y la generación del dashboard ejecutivo.
 
---
 
## Cómo funciona por dentro
 
La arquitectura se apoya en una idea central: **separar el "qué se audita" del "cómo se audita"**. El catálogo normativo vive en un JSON independiente (`config/ens_controls.json`); el código de escaneo no sabe nada de pesos ni de severidades, solo sabe comprobar configuraciones de AWS. Esto permite ampliar o ajustar el marco normativo sin tocar una sola línea del motor de escaneo.
 
```text
ENS-Cloud-Auditor/
├── .github/workflows/   # Pipeline CI/CD (pytest, análisis IaC Checkov y umbral ENS)
├── config/              # Catálogo desacoplado de controles ENS (RD 311/2022) e ISO 27001
├── docs/                # Vídeo demo, evidencias reales AWS y documentación GRC
│   └── governance/      # Política de Seguridad (PSI), SoA y Matriz de Riesgos MAGERIT v3
├── infra/               # Código Terraform de demostración (IaC)
├── src/                 # Motor Python, escáneres boto3 blindados, CLI y generador de informes
├── templates/           # Plantilla Jinja2 con autoescape para el dashboard ejecutivo HTML
├── tests/               # Suite automatizada pytest (scoring, dominios, XSS, IAM)
└── requirements.txt     # Dependencias Python fijadas
```
 
### 1. El escáner (`src/scanners/aws_scanner.py`)
 
Es la capa que habla directamente con AWS a través de `boto3`. Cada control tiene su propia lógica de verificación, y todas comparten dos características de diseño que marcan la diferencia entre un script de prueba de concepto y una herramienta fiable:
 
- **Paginación completa**: ninguna comprobación se queda a medias en cuentas con muchos recursos. S3, IAM y EC2 recorren todas las páginas de resultados antes de emitir un veredicto.
- **Manejo explícito de errores**: si una llamada a la API falla (por permisos insuficientes o falta de credenciales), el control correspondiente se marca como `ERROR` en lugar de dar un falso `PASS` silencioso — un detalle nada trivial en una herramienta de seguridad, donde un falso positivo de cumplimiento es peor que no auditar nada.
Algunos ejemplos de lo que realmente comprueba:
 
- **S3**: recorre todos los buckets comprobando `get_public_access_block` (con sus 4 flags) y `get_bucket_encryption`, verificando específicamente que el cifrado por defecto use `aws:kms` o `aws:kms:dsse` (no vale cualquier cifrado, tiene que ser el gestionado por KMS).
- **IAM**: comprueba MFA en la cuenta Root vía `get_account_summary`, y además en cada usuario con acceso a consola individualmente. Revisa la política de contraseñas de la cuenta (longitud, símbolos, mayúsculas, minúsculas). Y quizá lo más interesante: inspecciona políticas `*:*` no solo en políticas gestionadas, sino también en políticas **inline** de usuarios, grupos y roles (excluyendo los roles de servicio gestionados por AWS), parseando el documento de política para detectar `Effect: Allow` combinado con `Action: *` y `Resource: *`.
- **CloudTrail**: no basta con que exista un Trail; tiene que ser multirregión y estar efectivamente registrando eventos (`IsLogging`), no solo configurado.
- **VPC / Security Groups**: detecta tanto el protocolo `-1` (todo el tráfico) como los puertos 22 (SSH) y 3389 (RDP) abiertos a `0.0.0.0/0` o a su equivalente IPv6 `::/0`.
- **EBS**: comprueba el flag de cifrado por defecto a nivel de región (`get_ebs_encryption_by_default`).
Además, incluye un **modo `--mock`** que simula una auditoría completa con hallazgos realistas, sin necesidad de credenciales de AWS — fundamental tanto para demostraciones como para que el pipeline de CI/CD pueda ejecutar una puerta de calidad sin exponer credenciales reales en cada *pull request*.
 
### 2. El motor de scoring (`src/engine.py`)
 
Carga el catálogo de controles, invoca al escáner (real o mock) y cruza ambos resultados. Por cada control calcula si ha pasado, acumula su peso dentro del dominio ENS al que pertenece y, al final, calcula una **puntuación de cumplimiento ponderada**:
 
```
compliance_score = (peso_obtenido / peso_total) × 100
```
 
Esto es importante: no es un simple "7 de 8 controles pasados = 87,5%". Un control de severidad ALTA (peso 20, como el MFA) pesa muchísimo más que uno de severidad BAJA (peso 5, como el cifrado EBS). El resultado se desglosa también por dominio ENS, de forma que el dashboard puede mostrar, por ejemplo, que "Control de Acceso" está al 100% mientras que "Explotación" está al 0%.
 
Todo el resultado se vuelca a `output/audit_results.json`, pensado para integrarse con un SIEM/SOAR o cualquier sistema externo.
 
### 3. El generador de informes (`src/reporter.py`)
 
A partir del mismo objeto de informe, genera simultáneamente:
 
- **Un dashboard HTML ejecutivo**, con plantilla Jinja2 y **autoescape activado** (protección explícita frente a XSS en los nombres de recursos afectados, que al fin y al cabo provienen de una cuenta de AWS y no son de total confianza), con gráficas de Chart.js por dominio.
- **Un CSV** delimitado por `;` (pensado para abrir directamente en Excel en entornos de habla hispana) con codificación `utf-8-sig`, listo para alimentar una herramienta de GRC.
- El **JSON** ya mencionado para integraciones programáticas.
### 4. La CLI (`src/main.py`)
 
Es la puerta de entrada. Con `colorama` pinta en terminal un resumen en verde/rojo/amarillo de cada control, y al final compara la puntuación obtenida contra un `--threshold` configurable (80% por defecto). Si el cumplimiento no llega al umbral, el proceso termina con código de salida distinto de cero — el detalle que permite que esto deje de ser un informe bonito y se convierta en una **puerta de calidad real** dentro de un pipeline.
 
```bash
# Modo simulación, sin credenciales
python -m src.main --mock
 
# Contra una cuenta real, con un umbral del 80%
python -m src.main --region eu-west-1 --threshold 80
```
 
### 5. DevSecOps: la puerta de calidad en CI/CD
 
El repositorio incluye un workflow de GitHub Actions con dos trabajos independientes:
 
- **Escaneo de IaC con Checkov** sobre el código Terraform de `infra/`, detectando configuraciones inseguras *antes* de que lleguen a desplegarse.
- **Auditoría ENS en modo mock** con un umbral base del 60%, que ejecuta además la batería de tests con `pytest` y sube los tres informes (HTML, CSV, JSON) como artefactos descargables de cada ejecución.
De hecho, el propio repositorio incluye en `infra/main.tf` un ejemplo deliberadamente inseguro —un bucket S3 sin *Block Public Access* y un Security Group con el puerto 22 abierto a cualquier IP— que sirve como caso de prueba para demostrar que tanto Checkov como el propio auditor detectan el incumplimiento.
 
### 6. La capa de gobernanza
 
Aquí es donde el proyecto se despega de ser "una herramienta técnica" y se convierte en un caso de uso GRC completo. En `docs/governance/` hay tres documentos trabajados sobre una organización ficticia de referencia (Atlántico Cloud Solutions S.L.):
 
- **Política de Seguridad de la Información (PSI)**, alineada con los principios básicos del Artículo 5 del RD 311/2022 (seguridad integral, gestión basada en riesgos, prevención-detección-respuesta).
- **Declaración de Aplicabilidad (SoA)**, que recorre cada control del catálogo y documenta si aplica, su justificación técnica y su estado en las tres fases del caso de estudio (mock, AWS Live inicial, AWS Live post-remediación).
- **Análisis de Riesgos con metodología MAGERIT v3**, con una matriz de probabilidad × impacto que recorre los activos (datos en S3, cuentas IAM, instancias EC2, logs de auditoría), sus amenazas, el riesgo intrínseco, la salvaguarda aplicada y el riesgo residual tras la mitigación.
---
 
## Stack técnico
 
- **Lenguaje**: Python 3.11+ (verificado en Python 3.14.7)
- **AWS SDK**: `boto3 >= 1.34`, usando el perfil `SecurityAudit` de mínimo privilegio
- **Plantillas y reporting**: `Jinja2 >= 3.1` (con autoescape), Chart.js para las gráficas
- **CLI**: `argparse`, `colorama` para la salida en color
- **Testing**: `pytest`, con cobertura sobre el cálculo de scoring, el desglose por dominio, la generación de HTML/CSV y la detección de políticas `*:*`
- **IaC y DevSecOps**: Terraform + Checkov, orquestados vía GitHub Actions
---
 
## Qué demuestra este proyecto
 
Más allá del código, ENS-Cloud-Auditor es un ejercicio de **Compliance-as-Code** completo: parte de un marco normativo real y exigente (el ENS, obligatorio para cualquier organización que preste servicios a la Administración Pública española), lo traduce en controles técnicos verificables sobre infraestructura real de AWS, sostiene esa verificación con la documentación de gobernanza que cualquier auditor pediría, y cierra el círculo integrándolo como una puerta de calidad automática dentro de un pipeline de CI/CD.
 
El código fuente completo, junto con el resto de herramientas y *writeups* de ciberseguridad, está disponible en [github.com/danielbarbeytotorres](https://github.com/danielbarbeytotorres).