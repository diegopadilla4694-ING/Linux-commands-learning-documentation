# Automatización de Tareas en Linux (Scripts y Temporizadores)

En la administración de sistemas Linux (y un punto clave en la auditoría de seguridad/escalada de privilegios en Hack The Box), automatizar tareas repetitivas es fundamental. Esto se logra combinando **scripts** con herramientas de programación como **`cron`** o los **temporizadores de `systemd`**.

---

## 1. Fundamentos de Scripts en Bash

Un script es simplemente un archivo de texto que contiene una serie de comandos que se ejecutan secuencialmente.

### Estructura Básica
1. **Shebang (`#!/bin/bash`):** Debe ir en la primera línea. Indica al sistema qué intérprete debe ejecutar el archivo.
2. **Comandos:** Las instrucciones que queremos automatizar.
3. **Permisos de ejecución:** El archivo debe tener permiso `+x` para poder ejecutarse directamente.

### Ejemplo Práctico (`backup.sh`)
```bash
#!/bin/bash

# Variables
ORIGEN="/var/www/html"
DESTINO="/backups/web_$(date +%F).tar.gz"

# Crear el respaldo comprimido
tar -czf $DESTINO $ORIGEN

echo "Respaldo completado en: $DESTINO"
```

### Preparación para ejecutar:
```bash
chmod +x backup.sh
./backup.sh
```

---

## 2. Temporizadores de `systemd` (Timers)

En las distribuciones modernas de Linux, los **Systemd Timers** son la alternativa moderna y más flexible al clásico `cron`. Funcionan en parejas: un archivo `.service` (qué hacer) y un archivo `.timer` (cuándo hacerlo).

### Paso 1: Crear el Servicio (`.service`)
Se guarda en `/etc/systemd/system/mi_tarea.service`. Define el script que se ejecutará.

```ini
[Unit]
Description=Ejecutar mi script de respaldo

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```
*(Nota: `Type=oneshot` indica que el servicio ejecuta una tarea y termina, no se queda corriendo en segundo plano).*

### Paso 2: Crear el Temporizador (`.timer`)
Se guarda con el **mismo nombre** en `/etc/systemd/system/mi_tarea.timer`. Define la frecuencia.

```ini
[Unit]
Description=Temporizador para el script de respaldo

[Timer]
# Ejecutar 5 minutos después de iniciar el sistema
OnBootSec=5min
# Ejecutar cada 24 horas después de la última ejecución
OnUnitActiveSec=24h
# Opcional: Usar formato calendario (ej. todos los días a las 3:00 AM)
# OnCalendar=*-*-* 03:00:00

[Install]
WantedBy=timers.target
```

### Paso 3: Activar y Gestionar el Temporizador
Una vez creados ambos archivos, se gestionan con `systemctl`:

* **Recargar demonios (obligatorio tras crear/editar archivos):**
  `sudo systemctl daemon-reload`
* **Habilitar e iniciar el temporizador (NO el `.service`):**
  `sudo systemctl enable --now mi_tarea.timer`
* **Ver todos los temporizadores activos y cuándo se ejecutarán:**
  `systemctl list-timers --all`

---

## 3. El Método Clásico: `cron` y `crontab`

Aunque `systemd` es el estándar moderno, `cron` sigue estando presente en casi todos los sistemas Linux y es muy común encontrarlo en máquinas de HTB.

### Sintaxis de `crontab`
Cada línea en un archivo `crontab` sigue esta estructura de 5 campos de tiempo seguidos del comando:

```text
* * * * * /ruta/al/script.sh
│ │ │ │ │
│ │ │ │ └── Día de la semana (0 - 7) (Domingo = 0 o 7)
│ │ │ └──── Mes (1 - 12)
│ │ └────── Día del mes (1 - 31)
│ └──────── Hora (0 - 23)
└────────── Minuto (0 - 59)
```

### Ejemplos Comunes de `cron`
* **Cada minuto:** `* * * * * /ruta/script.sh`
* **Todos los días a medianoche:** `0 0 * * * /ruta/script.sh`
* **Cada lunes a las 8:30 AM:** `30 8 * * 1 /ruta/script.sh`
* **Cada 15 minutos:** `*/15 * * * * /ruta/script.sh`

### Comandos Principales
* **Editar el crontab del usuario actual:** `crontab -e`
* **Listar las tareas programadas del usuario actual:** `crontab -l`
* **Ver tareas programadas a nivel de sistema:** `cat /etc/crontab` o revisar los directorios `/etc/cron.hourly/`, `/etc/cron.daily/`, etc.

---

## 4. Nota de Seguridad (Enfoque Hack The Box)

En entornos de pentesting y CTF, las tareas automatizadas son un vector clásico de **Escalada de Privilegios (Privilege Escalation)**:
1. **Permisos débiles en scripts:** Si `root` ejecuta un script cada minuto mediante `cron` o un `timer`, y nuestro usuario tiene permisos de escritura sobre ese archivo `.sh`, podemos inyectar comandos maliciosos para obtener una *reverse shell* como `root`.
2. **Rutas relativas (PATH Hijacking):** Si un script automatizado llama a un comando sin su ruta absoluta (ej. `tar` en lugar de `/usr/bin/tar`), un atacante podría manipular la variable `$PATH` para ejecutar un binario falso.