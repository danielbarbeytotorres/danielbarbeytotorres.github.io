---
layout: post
title: "Análisis Estático y Dinámico a un Ransomware de Jigsaw"
date: 2026-7-29
---

## Introducción

En la asignatura Hacking Ético y Análisis de Malware del Máster en Ciberseguridad de la UNIR, esta actividad supuso un salto cualitativo respecto a los ejercicios anteriores: en lugar de analizar código de ejemplo o explotar una máquina deliberadamente vulnerable, el objetivo era diseccionar una **muestra de malware real** proporcionada bajo condiciones controladas por la propia universidad.

La muestra, distribuida bajo el nombre `BitcoinBlackmailer.exe`, resultó ser una variante de ransomware perteneciente a la conocida familia **Jigsaw**: un malware que cifra los archivos de la víctima y utiliza técnicas de extorsión psicológica —temporizadores visibles y amenazas de borrado progresivo de archivos— inspiradas explícitamente en la estética de la saga de películas *Saw*, para presionar el pago de un rescate en Bitcoin.

Trabajar con una muestra real exige, antes que nada, disciplina: cualquier error en el aislamiento del entorno podría comprometer sistemas reales. Este artículo documenta tanto la construcción de ese laboratorio seguro como el proceso completo de análisis, estático y dinámico, sobre la muestra.

## Preparación del laboratorio de análisis

Se desplegó una máquina virtual con Windows 10 Pro (x64), configurada deliberadamente de forma "genérica": sin vinculación a cuentas de Microsoft reales, con telemetría, identificadores de publicidad y servicios de ubicación desactivados, para evitar cualquier fuga de información personal hacia la muestra. Por la misma razón, se desactivó por completo la protección en tiempo real de Microsoft Defender, evitando que el sistema neutralizase la amenaza antes de poder observar su comportamiento.

El conjunto de herramientas desplegado incluyó **Sysinternals Suite** (Process Explorer y Process Monitor) para la monitorización de procesos, registro y sistema de archivos en tiempo real; **PEStudio** para la inspección estática del ejecutable sin llegar a ejecutarlo; **Regshot** para comparar el estado del registro de Windows antes y después de la infección; **Wireshark** para capturar el tráfico de red generado; y **Pafish**, una herramienta que verifica si el propio entorno de análisis presenta características detectables por técnicas anti-máquina virtual o anti-*sandbox*.

Antes de la detonación, se desconectó el adaptador de red a nivel de virtualizador —no basta con desactivarlo desde el propio sistema operativo— y se realizaron capturas de referencia con Regshot y una instantánea de la máquina virtual como punto de restauración.

## Análisis estático: primeras pistas antes de ejecutar

Sin ejecutar todavía la muestra, PEStudio reveló ya varias señales de alarma: una **entropía elevada**, indicativa de que el código se encuentra empaquetado u ofuscado; la **ausencia de una firma digital válida** que certificase un autor legítimo; y, entre las funciones importadas, dos bibliotecas especialmente reveladoras: `mscoree.dll`, el motor de ejecución de .NET Framework —lo que apunta a que el malware está desarrollado en C#—, y `crypt32.dll`, encargada de las operaciones criptográficas que más tarde se emplearían para cifrar los archivos de la víctima.

En este punto, un intento de leer las cadenas de texto del binario resultó infructuoso: al estar empaquetado, el propósito real del programa permanecía oculto. Esa opacidad tendría, como se vería después, una vida muy corta.

## Análisis dinámico: la ejecución revela su verdadera cara

Antes de detonar la muestra, se comprobó con Pafish que el entorno era, en efecto, detectable como una máquina virtual —se identificaron los propios controladores de VirtualBox—. El dato interesante no fue que el entorno fuese detectable, sino la reacción del malware ante ello: **se ejecutó de todos modos**, sin abortar ni alterar su comportamiento. Esto revela que, a diferencia de muestras más sofisticadas que sí comprueban activamente si están siendo analizadas, esta variante de Jigsaw carece de técnicas avanzadas de evasión de entornos de análisis.

Aproximadamente dos minutos después de la ejecución, el malware desplegó una interfaz gráfica con la imaginería característica de *Saw*: un temporizador visible y un mensaje amenazando con eliminar progresivamente los archivos de la víctima si no se abonaban 150 dólares en Bitcoin.

![JIGSAW](/img/JIGSAW_1.png)

*Figura 1. Extorsión psicológica del malware BitcoinBlackmailer.exe en ejecución. Elaboración propia.*

### Comportamiento sobre procesos

El análisis con Process Explorer mostró que el ejecutable original se copia y renombra a sí mismo como `drpbx.exe`, en un intento —bastante burdo, pero efectivo para un usuario desprevenido— de hacerse pasar por el cliente de Dropbox. La inspección de la memoria de este proceso confirmó lo que la entropía ya insinuaba: el binario se **desempaqueta en memoria RAM**, revelando cadenas de texto en claro que en disco resultaban ilegibles, entre ellas el propio mensaje de rescate («*Your computer files have been encrypted*») y la dirección de la cartera de Bitcoin del atacante. Entre los *handles* del proceso se identificó además un objeto **mutex** (`\Sessions\1\BaseNamedObjects\SM0:6696:304:WilStaging_02`), cuya función es puramente defensiva desde la perspectiva del atacante: garantizar que solo se ejecute una instancia del ransomware a la vez, evitando que dos procesos concurrentes corrompan el propio proceso de cifrado.

![STRINGS](/img/JIGSAW_2.png)

*Figura 2. Captura de los strings de la memoria.*

![HANDLES](/img/JIGSAW_3.png)

*Figura 3. Captura de los handles donde se puede ver el Mutant*

### Comportamiento sobre el registro

La comparativa de Regshot entre el estado previo y posterior a la infección reveló la creación de claves asociadas a servicios de acceso remoto —`HKLM\SOFTWARE\Microsoft\Tracing\drpbx_RASAPI32` y `...\drpbx_RASMANCS`—, además de múltiples consultas de tipo `RegQueryValue` registradas por Process Monitor contra las claves de criptografía del sistema (`HKLM\SOFTWARE\Microsoft\Cryptography`), un paso previo imprescindible antes de iniciar cualquier rutina de cifrado.

![REGSHOT](/img/JIGSAW_4.png)

*Figura 4. Captura del log de Regshot tras el "2º shot"

![PROCMON](/img/JIGSAW_5.png)

*Figura 5. Evidencia en la herramienta Process Monitor de las llamadas del tipo "RegQueryValue" realizadas por el proceso drpbx.exe.*

### Comportamiento sobre disco y red

A nivel de sistema de archivos, el malware se instala en `%AppData%\Local\Drpbx\` y recorre de forma activa los directorios de usuario en busca de documentos e imágenes, a los que aplica cifrado y una extensión modificada. En el plano de red, pese a que el laboratorio se mantuvo deliberadamente aislado de internet, Wireshark capturó un tráfico saliente nada trivial: consultas DNS y múltiples intentos de establecer sesiones TCP y TLS hacia direcciones IP externas, un comportamiento coherente con un intento de notificar la infección a un servidor de mando y control o de recuperar una clave pública de cifrado.

![WIRESHARK](/img/JIGSAW_6.png)

*Figura 6. Captura del tráfico detectado en Wireshark."

## Indicadores de compromiso (IOC)

Del conjunto del análisis se extrajeron varios indicadores de compromiso claros y directamente accionables por un equipo de defensa: la ruta de instalación (`%AppData%\Local\Drpbx\drpbx.exe`), el nombre del proceso suplantado (`drpbx.exe`), el mutex de instancia única (`WilStaging_02`), las claves de registro creadas y las direcciones IP externas contactadas durante la fase de red.

## Reflexión final

Más allá del caso concreto, este ejercicio ilustra bien una idea central del análisis de malware: la diferencia entre lo que un binario **dice ser** en disco —una entropía alta, cadenas ilegibles, ninguna pista clara— y lo que **realmente hace** en ejecución. La comparación entre el análisis estático y el dinámico no es una redundancia metodológica, es precisamente el mecanismo que permite atravesar el empaquetado y llegar hasta el comportamiento real: cifrado de archivos, extorsión, persistencia mínima y un intento —limitado, pero presente— de comunicación externa.

Identificar que el malware está construido sobre .NET a partir de una única DLL importada (`mscoree.dll`) también tiene una consecuencia práctica inmediata: orienta directamente la siguiente fase de la investigación, en caso de necesitar un análisis de código más profundo, hacia herramientas de descompilación específicas para este entorno, como ILSpy, capaces de reconstruir el código fuente en C# con una fidelidad muy superior a la de un desensamblador genérico. Saber qué herramienta usar después de un hallazgo es, en la práctica, tan importante como el propio hallazgo.

En el caso de a alguien le resulte de interés el análisis dinámico que he realizado a este ransomware y quiera echarle un vistazo más en profundidad, dejo el link de descarga **[aquí (PDF)](/archivos_posts/JIGSAW.pdf)**.