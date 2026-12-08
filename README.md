# Evaluación de Riesgos en Metasploitable 2

## Descripción

Este proyecto documenta el proceso de descubrimiento de activos, enumeración de servicios y evaluación de riesgos realizado sobre una máquina Metasploitable 2 utilizando Nmap.

El objetivo fue identificar los servicios expuestos, analizar los riesgos asociados y proponer recomendaciones de seguridad desde una perspectiva Blue Team.

---

## Entorno de Laboratorio

### Infraestructura

- Kali Linux
- Metasploitable 2
- VirtualBox
- Red Host-Only

### Equipo Objetivo

```text
192.168.56.102
```

### Equipo Analista

```text
192.168.56.103
```

---

## Herramientas Utilizadas

- Nmap
- Kali Linux
- VirtualBox

---

# Fase 1 - Descubrimiento de Hosts

Se realizó un escaneo de red para identificar equipos activos dentro del entorno de laboratorio.

### Comando utilizado

```bash
nmap -sn 192.168.56.0/24
```

### Evidencia

![Descubrimiento de Hosts](Analisis-red.png)

### Resultados

Hosts identificados:

```text
192.168.56.1
192.168.56.100
192.168.56.102
192.168.56.103
```

Tras el descubrimiento de activos, se seleccionó el host `192.168.56.102` para continuar con el análisis.

---

# Fase 2 - Enumeración de Servicios

Se realizó un escaneo de versiones para identificar los servicios expuestos y las tecnologías instaladas en el sistema objetivo.

### Comando utilizado

```bash
nmap -sV 192.168.56.102
```

### Evidencia

![Enumeración de Servicios](Enumeracion-servicios.png)

---

## Servicios Detectados

| Puerto | Servicio | Versión |
|----------|-----------|----------|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache 2.2.8 |
| 139 | NetBIOS | Samba |
| 445 | SMB | Samba |
| 3306 | MySQL | MySQL 5.0.51a |
| 5432 | PostgreSQL | PostgreSQL 8.3 |
| 5900 | VNC | VNC 3.3 |

---

# Evaluación de Riesgos

## Servicios de Riesgo Alto

### Telnet (Puerto 23)

Telnet transmite credenciales en texto plano y actualmente se considera un protocolo obsoleto. Su exposición representa un riesgo significativo para la confidencialidad de las credenciales.

### FTP (Puerto 21)

El servicio FTP utiliza la versión `vsftpd 2.3.4`, una versión antigua con historial de vulnerabilidades conocidas y ampliamente documentadas.

### Samba (Puertos 139 y 445)

Los servicios SMB y Samba suelen ser objetivos frecuentes de atacantes debido a su relación con el movimiento lateral y el acceso a recursos compartidos dentro de redes corporativas.

### MySQL (Puerto 3306)

La exposición de una base de datos puede comprometer información sensible de usuarios, credenciales y datos de negocio.

---

# Análisis del Analista

Durante la evaluación, el servicio que generó mayor preocupación fue **MySQL**, debido al potencial impacto que tendría una exposición de datos sensibles sobre una organización.

Asimismo, se identificaron otros factores de riesgo importantes:

- Uso de servicios obsoletos.
- Presencia de versiones antiguas.
- Exposición de múltiples servicios simultáneamente.
- Superficie de ataque considerablemente amplia.

---

# Recomendaciones

## Acciones Inmediatas

- Deshabilitar Telnet y utilizar SSH como método de administración remota.
- Restringir el acceso a bases de datos.
- Revisar la configuración de Samba.
- Deshabilitar servicios innecesarios.

## Acciones a Largo Plazo

- Actualizar las versiones vulnerables.
- Aplicar políticas de gestión de parches.
- Implementar segmentación de red.
- Realizar evaluaciones periódicas de vulnerabilidades.

---

# Conceptos Practicados

- Descubrimiento de activos
- Enumeración de servicios
- Identificación de tecnologías
- Evaluación de riesgos
- Análisis Blue Team
- Priorización de vulnerabilidades
- Recomendaciones de mitigación

---

# Lecciones Aprendidas

- No todos los puertos abiertos representan el mismo nivel de riesgo.
- El contexto del servicio es tan importante como la vulnerabilidad asociada.
- Los servicios antiguos aumentan significativamente la superficie de ataque.
- La priorización de riesgos es fundamental para una gestión eficiente de la seguridad.

---

# Autor

**Jonathan Forgiarini**

Estudiante de Ciberseguridad orientado a Blue Team / SOC Analyst.
