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
| 111 | RPCBind | RPC 2 |
| 139 | NetBIOS | Samba |
| 445 | SMB | Samba |
| 512 | rexec | netkit-rsh rexecd |
| 513 | rlogin | login |
| 514 | shell | Netkit rshd |
| 1099 | Java RMI | GNU Classpath grmiregistry |
| 1524 | Bind Shell | Metasploitable Root Shell |
| 2049 | NFS | NFS v2-v4 |
| 2121 | FTP | ProFTPD 1.3.1 |
| 3306 | MySQL | MySQL 5.0.51a |
| 5432 | PostgreSQL | PostgreSQL 8.3 |
| 5900 | VNC | VNC 3.3 |
| 6667 | IRC | UnrealIRCd |

---

# Hallazgo Crítico

Durante la enumeración se identificó el siguiente servicio:

```text
1524/tcp open bindshell
Metasploitable root shell
```

Este servicio representa el riesgo más elevado detectado durante la evaluación, ya que proporciona acceso remoto al sistema operativo con privilegios elevados.

### Impacto Potencial

- Ejecución remota de comandos.
- Compromiso total del sistema.
- Escalada de privilegios.
- Persistencia del atacante.
- Movimiento lateral dentro de la red.

### Nivel de Riesgo

🔴 CRÍTICO

---

# Evaluación de Riesgos

## Riesgo Alto - Telnet

El servicio Telnet transmite credenciales en texto plano y actualmente se considera obsoleto. Su exposición representa un riesgo significativo para la confidencialidad de las credenciales.

## Riesgo Alto - FTP

El servicio FTP utiliza versiones antiguas con historial de vulnerabilidades conocidas y ampliamente documentadasen ser objetivos frecuentes de atacantes debido a su relación con el movimiento lateral y el acceso a recursos compartidos dentro de redes corporativas.

## Riesgo Alto - MySQL

La exposición de una base de datos puede comprometer información sensible de usuarios, credenciales y datos de negocio.

## Riesgo Alto - Servicios Heredados

La presencia simultánea de rlogin, rexec, rsh, VNC y otros servicios antiguos amplía considerablemente la superficie de ataque.

---

# Análisis del Analista

Durante la evaluación se identificó una superficie de ataque amplia compuesta por múltiples servicios heredados y versiones antiguas.

El hallazgo más preocupante fue la presencia de una Bind Shell ejecutándose con privilegios elevados en el puerto 1524, ya que proporciona acceso directo al sistema operativo.

Además, la exposición de servicios como MySQL, Samba, FTP y Telnet incrementa significativamente el riesgo operativo de la infraestructura.

---

# Recomendaciones

## Acciones Inmediatas

- Deshabilitar la Bind Shell del puerto 1524.
- Deshabilitar Telnet y utilizar SSH.
- Restringir el acceso a bases de datos.
- Revisar la configuración de Samba.
- Deshabilitar servicios innecesarios.

## Acciones a Largo Plazo

- Actualizar versiones vulnerables.
- Aplicar gestión de parches.
- Implementar segmentación de red.
- Realizar evaluaciones periódicas de vulnerabilidades.
- Minimizar servicios expuestos.

---

# Conceptos Practicados

- Descubrimiento de activos
- Enumeración de servicios
- Análisis de versiones
- Evaluación de riesgos
- Priorización de hallazgos
- Superficie de ataque
- Análisis Blue Team
- Recomendaciones de mitigación

---

# Lecciones Aprendidas

- No todos los puertos abiertos representan el mismo nivel de riesgo.
- La exposición de servicios heredados aumenta considerablemente la superficie de ataque.
- El contexto de un servicio es tan importante como la vulnerabilidad asociada.
- Una buena evaluación de riesgos permite priorizar acciones de mitigación.
- Los hallazgos críticos deben abordarse antes que las vulnerabilidades potenciales.

---

# Autor

**Jonathan Forgiarini**

Estudiante de Ciberseguridad orientado a Blue Team / SOC Analyst.
