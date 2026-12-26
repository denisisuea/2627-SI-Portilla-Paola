# 2627-SI-Portilla-Paola

Repositorio del proyecto correspondiente a la **Guía de Prácticas #01** del Componente Práctico - Experimental de la asignatura **Seguridad Informática** (`UEA-L-UFPTI-015`) de la Universidad Estatal Amazónica (UEA).

---

## Estado actual del proyecto

- **Estado general:** En planificación / Análisis inicial de la guía.
- **Organización de trabajo:** **Pendiente por definir.** Aún no se ha seleccionado ni definido la empresa u organización (real o ficticia) con la que se desarrollarán todas las actividades de la práctica.
- **Actividades ejecutadas:** Ninguna (fase previa al desarrollo; únicamente se ha preparado la estructura inicial, las carpetas de entregas y la hoja de ruta).
- **Carpeta de guía:** [`guia/`](guia/) creada para almacenar el PDF oficial de la Guía de Prácticas #01.
- **Estructura de entregas:** [`entregas/`](entregas/) organizada en **4 entregas parciales e incrementales**.

---

## Estructura de entregas incrementales

Cada entrega dentro de [`entregas/`](entregas/) contiene las subcarpetas `documento/`, `presentacion/`, `guion-video/` y `evidencias/`:

| Entrega | Bloque | Secciones de la guía | Estado | Carpeta |
| :--- | :--- | :--- | :--- | :--- |
| **Entrega 1** | Fundamentos y riesgos | Secciones **1, 2 y 3** | Pendiente | [`entrega-01-fundamentos-y-riesgos/`](entregas/entrega-01-fundamentos-y-riesgos/) |
| **Entrega 2** | Seguridad web | Sección **4** | Pendiente | [`entrega-02-seguridad-web/`](entregas/entrega-02-seguridad-web/) |
| **Entrega 3** | Seguridad en bases de datos | Sección **5** | Pendiente | [`entrega-03-seguridad-bases-de-datos/`](entregas/entrega-03-seguridad-bases-de-datos/) |
| **Entrega 4** | Redes LAN/Wi-Fi + propuesta final | Secciones **6, 7, 8 y 9** | Pendiente | [`entrega-04-redes-y-propuesta-final/`](entregas/entrega-04-redes-y-propuesta-final/) |

---

## Resumen ejecutivo de la Guía de Prácticas #01

| Campo | Detalle |
| :--- | :--- |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Unidad declarada en ficha** | Unidad N° 4.- Seguridad en Redes LAN e Inalámbricas *(integra contenidos de todas las unidades)* |
| **Tipo de práctica** | Prácticas experimentales de escritorio |
| **Duración estimada** | 32 horas |
| **Modalidad de trabajo** | Individual o grupal (máximo 3 personas) |
| **Cronograma** | Desarrollo progresivo de la **semana 1 a la semana 15** |
| **Entrega final** | Al finalizar la **semana 16** en el Aula Virtual (Moodle): Informe en formato UEA + Video/exposición virtual (10 a 15 minutos) |

### Objetivo
Desarrollar un esquema integral de seguridad informática aplicable a un entorno organizacional controlado, abarcando fundamentos y estándares, gestión de riesgos, seguridad en sistemas web, seguridad en bases de datos, seguridad en redes LAN e inalámbricas, análisis de tráfico y una propuesta integral documentada con evidencias técnicas.

### Lineamientos éticos y de formato
- **Ética y legalidad:** Todo análisis, simulación, captura o prueba debe realizarse estrictamente en entornos propios, académicos, simulados o autorizados. Está prohibido escanear, probar o intervenir sistemas reales sin autorización expresa.
- **Formato del informe (UEA):**
  - **Introducción:** Fundamentación teórica, antecedentes y justificación con citas de autores de **no más de 5 años de antigüedad**.
  - **Desarrollo:** Escenarios (escritorio, instalaciones, etc.), ubicación y procedimientos detallados de cada actividad.
  - **Resultados:** Hallazgos obtenidos en correspondencia con cada actividad de la guía.
  - **Conclusiones:** Hallazgos principales redactados de forma precisa, concisa y clara respecto al objetivo.
  - **Bibliografía:** **Norma APA 7ma. Edición** (fuentes con máximo 5 años de antigüedad, salvo excepciones justificadas).
  - **Anexos:** Diagramas, capturas de pantalla, matrices, tablas, evidencias de simuladores/herramientas y enlace al video con permisos habilitados.

---

## Herramientas contempladas en la guía

- **Diagramación:** Draw.io, Lucidchart, Visio, PowerPoint, Canva (o equivalentes).
- **Simulación de redes:** Cisco Packet Tracer, GNS3, EVE-NG (o equivalentes).
- **Seguridad web y laboratorios:** OWASP Juice Shop, DVWA, WebGoat, OWASP ZAP, Burp Suite Community, herramientas del navegador.
- **Bases de datos:** MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin (o equivalentes).
- **Análisis de tráfico y monitoreo:** Wireshark, Wazuh, Kali Linux, registros del sistema operativo, logs de servidor web y de base de datos.

---

## Análisis detallado y Hoja de Ruta

> **Prerrequisito inmediato:** Definir la organización (real o ficticia) antes de iniciar la **Fase 1**.

### Fase 0: Definición del escenario y preparación *(Pendiente)*
- [ ] Guardar el PDF oficial en la carpeta `guia/`.
- [ ] Definir si se trabajará con una organización **real** (autorizada) o **ficticia** (por ejemplo: institución educativa, empresa comercial, entidad pública, clínica, cooperativa, oficina administrativa, campus académico o pequeña empresa tecnológica).
- [ ] Seleccionar el conjunto de herramientas a utilizar según disponibilidad (diagramación, simulador de red, SGBD, laboratorio web, Wireshark).

---

### Fase 1: Caracterización del entorno organizacional y activos de información
- [ ] **1.1** Seleccionar el entorno organizacional ficticio o realista.
- [ ] **1.2** Describir el contexto general: nombre, actividad principal, número aproximado de usuarios, áreas/departamentos, servicios tecnológicos, sistemas de información principales, conectividad interna/externa y necesidades de protección.
- [ ] **1.3** Identificar los principales activos de información (equipos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN e inalámbricas, dispositivos móviles y nube si aplica).
- [ ] **1.4** Clasificar los activos según su importancia bajo criterios de **confidencialidad, integridad y disponibilidad**.
- [ ] **1.5** Elaborar el **diagrama general del entorno tecnológico** (usuarios, áreas, LAN, Wi-Fi, servidores, BD, aplicación web, conexión a internet y elementos de seguridad existentes o propuestos).

### Fase 2: Análisis de fundamentos, modelos y estándares de seguridad informática
- [ ] **2.1** Describir los conceptos básicos aplicados al escenario: confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios.
- [ ] **2.2** Relacionar el escenario con modelos o estándares: ISO/IEC 27001, ISO/IEC 27002, Marco de Ciberseguridad NIST, buenas prácticas de gestión de riesgos y políticas internas.
- [ ] **2.3** Identificar medidas de seguridad física y lógica aplicables (control de acceso físico, protección de equipos, copias de seguridad, antivirus/EDR, actualizaciones, contraseñas, políticas de usuarios, registro de eventos, segmentación de red y cifrado).
- [ ] **2.4** Elaborar la **tabla relacional**: *Activo – Amenaza – Vulnerabilidad – Impacto – Control de seguridad recomendado*.

### Fase 3: Gestión del riesgo, amenazas y vulnerabilidades
- [ ] **3.1** Identificar amenazas internas y externas (malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques web/BD, interceptación inalámbrica).
- [ ] **3.2** Caracterizar perfiles de posibles atacantes (interno negligente, interno malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal, actor oportunista).
- [ ] **3.3** Elaborar la **matriz básica de riesgos** (activo afectado, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo, medida de tratamiento recomendada).
- [ ] **3.4** Priorizar los riesgos identificados (atención inmediata vs. controles preventivos, correctivos o de monitoreo).

### Fase 4: Seguridad para sistemas web
- [ ] **4.1** Definir el escenario de aplicación web de la organización (portal, matrículas, tienda, citas, intranet, panel admin, API o consultas).
- [ ] **4.2** Describir la arquitectura web propuesta (cliente, servidor web, servidor de aplicaciones, BD, autenticación, sesiones, API, HTTPS y roles).
- [ ] **4.3** Identificar la superficie de ataque (login, registro, panel administrativo, parámetros URL, subida de archivos, API, cookies, sesiones, conexión con BD).
- [ ] **4.4** Analizar vulnerabilidades críticas con referencia a **OWASP** (inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, XSS, componentes vulnerables, fallas de registro y monitoreo).
- [ ] **4.5** Utilizar un entorno de práctica controlado (OWASP Juice Shop, DVWA, WebGoat u otro) si está disponible.
- [ ] **4.6** Realizar una revisión básica de seguridad (OWASP ZAP, Burp Suite Community, herramientas del navegador o listas manuales) con capturas y explicación general en entorno autorizado.
- [ ] **4.7** Proponer controles de desarrollo seguro (validación de entradas, consultas preparadas, autenticación, gestión de sesiones, roles/permisos, cookies, HTTPS, manejo de errores, logs y protección de API).

### Fase 5: Seguridad en bases de datos
- [ ] **5.1** Definir la base de datos del escenario organizacional.
- [ ] **5.2** Identificar activos, amenazas y riesgos asociados a la BD (información sensible, credenciales, datos personales, registros financieros/académicos, historiales, configuraciones críticas).
- [ ] **5.3** Diseñar esquema básico de control de acceso (administradores, operativos, consulta, roles/privilegios, principio de mínimo privilegio, restricción de permisos).
- [ ] **5.4** Implementar o describir controles básicos en SGBD (MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin): creación de usuarios, asignación/revocación de privilegios, contraseñas seguras, backups, restauración básica y registro de accesos/auditoría.
- [ ] **5.5** Analizar el riesgo de **inyección SQL** desde un enfoque preventivo (explicación conceptual y mitigaciones: validación, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios, monitoreo).
- [ ] **5.6** Proponer controles avanzados (cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor y separación de ambientes desarrollo/producción).

### Fase 6: Seguridad en redes LAN e inalámbricas
- [ ] **6.1** Diseñar o simular una red LAN básica en Cisco Packet Tracer, GNS3, EVE-NG, Draw.io o equivalente.
- [ ] **6.2** Incluir en la topología: router, switch, equipos finales, servidor, punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall/reglas de filtrado y conexión a internet simulada.
- [ ] **6.3** Identificar amenazas y problemáticas de seguridad en redes LAN.
- [ ] **6.4** Proponer o aplicar controles LAN (VLAN, ACLs, contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo de tráfico, registro de eventos y hardening).
- [ ] **6.5** Diseñar o analizar una red inalámbrica segura (SSID, autenticación, cifrado WPA2/WPA3, contraseña robusta, red de invitados, ubicación de AP, control de cobertura, firmware y desactivación de configuraciones inseguras).
- [ ] **6.6** Comparar configuraciones inalámbricas inseguras vs. seguras (redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado, falta de segmentación).

### Fase 7: Análisis de tráfico, monitoreo y evidencias técnicas
- [ ] **7.1** Utilizar Wireshark, herramientas del simulador o registros de sistema en entorno propio, simulado o autorizado.
- [ ] **7.2** Capturar o analizar tráfico básico: ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, autenticación (si aplica) y pruebas del simulador.
- [ ] **7.3** Interpretar resultados observados: IP origen, IP destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad.
- [ ] **7.4** Complementar con monitoreo o revisión de logs (Wazuh, SO, servidor web, BD) cuando sea posible.
- [ ] **7.5** Documentar capturas de pantalla claras y su explicación técnica.

### Fase 8: Propuesta integral de seguridad informática
- [ ] **8.1** Integrar los resultados de todas las fases en una propuesta integral para la organización.
- [ ] **8.2** Incluir todos los componentes requeridos: descripción del escenario, inventario de activos, matriz de riesgos, controles (físicos, lógicos, web, BD, LAN e inalámbricos), políticas básicas, monitoreo, respaldo/recuperación y plan básico de respuesta ante incidentes.
- [ ] **8.3** Elaborar el **diagrama final de la solución de seguridad** indicando los principales controles incorporados.
- [ ] **8.4** Justificar el aporte a la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de servicios.

### Fase 9: Presentación final del proyecto (Semana 16)
- [ ] **9.1** Redactar el informe final en el formato oficial de la UEA (con citas y bibliografía APA 7ma. Edición).
- [ ] **9.2** Grabar video o preparar exposición virtual de **10 a 15 minutos** cubriendo escenario, activos, matriz de riesgos, análisis web, análisis BD, diseño/simulación LAN y Wi-Fi, evidencias de herramientas, propuesta integral y conclusiones.
- [ ] **9.3** Compilar anexos completos (diagramas, capturas, matrices, tablas de controles, evidencias de simuladores/herramientas y enlace del video con permisos habilitados) y entregar en Moodle.
