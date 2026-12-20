# FCT-Tarea-3

| Elemento | Máquina | Qué se copia y por qué | Qué NO se copia y por qué | Frecuencia y retención | RPO / RTO objetivo | Destino de la copia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Base de datos PostgreSQL de Moodle y roles globales** | `server2` | Una copia completa de la base de datos de Moodle y de los roles y usuarios globales de PostgreSQL. Aquí se guarda toda la información crítica: usuarios, notas, cursos, tareas entregadas y permisos. | Archivos temporales internos de PostgreSQL, registros antiguos ya archivados y datos temporales en memoria. | **Frecuencia:** Diaria por la noche, más copias cada 6 horas durante el día.<br>**Retención:** 7 copias diarias, 4 semanales y 3 mensuales. | **RPO:** 6 horas.<br>**RTO:** 30 minutos. | Repositorio de copias alojado en `server1` a través de SSH. |
| **Directorio `moodledata`** | `server1` | La carpeta `filedir`, que es donde Moodle guarda todos los apuntes, archivos subidos y entregas de los alumnos, además de los paquetes de idioma personalizados. | Las carpetas `cache`, `localcache`, `sessions`, `temp` y `trashdir`. Son archivos temporales o sesiones activas que Moodle vuelve a crear solo. Copiarlos ocuparía espacio sin sentido y podría dar errores al restaurar. | **Frecuencia:** Diaria mediante sincronización incremental.<br>**Retención:** 14 copias diarias y 4 semanales. | **RPO:** 24 horas.<br>**RTO:** 45 minutos. | Repositorio de copias alojado en `server2` a través de SSH. |
| **Código de Moodle y `config.php`** | `server1` | El archivo `config.php`, que tiene las contraseñas de conexión y rutas, el código base de Moodle y las carpetas de los plugins instalados. | Archivos ocultos de control de versiones o código fuente descargado sin instalar que ocupa espacio innecesario. | **Frecuencia:** Semanal y siempre antes o después de actualizar Moodle o instalar un plugin.<br>**Retención:** Las 4 últimas versiones funcionales. | **RPO:** 0 tras cada cambio.<br>**RTO:** 15 minutos. | Repositorio de copias alojado en `server2` a través de SSH. |
| **Configuración de sistema y servicios** | `server1` | Las carpetas `/etc/nginx`, `/etc/php`, `/etc/fail2ban`, `/etc/systemd/system`, los certificados SSL y los scripts creados en tareas anteriores. | Los programas instalados del sistema operativo, ya que se instalan rápido desde los repositorios oficiales, ni los registros en `/var/log`. | **Frecuencia:** Semanal y cada vez que se modifique algún servicio.<br>**Retención:** 4 semanas. | **RPO:** 0 tras cada cambio.<br>**RTO:** 20 minutos. | Repositorio de copias alojado en `server2` a través de SSH. |
| **Configuración de base de datos, caché y red** | `server2` | Las carpetas `/etc/postgresql`, `/etc/redis`, el archivo de cortafuegos `/etc/nftables.conf` y los servicios personalizados en `/etc/systemd/system`. | Los datos de memoria y sesiones de Redis. En Moodle, Redis solo sirve para acelerar la carga y guardar sesiones activas; si se pierde, los usuarios simplemente vuelven a iniciar sesión y la caché se reconstruye sola. | **Frecuencia:** Semanal y antes o después de tocar la configuración o el cortafuegos.<br>**Retención:** 4 semanas. | **RPO:** 0 tras cada cambio.<br>**RTO:** 15 minutos. | Repositorio de copias alojado en `server1` a través de SSH. |

## Destino y acceso: configuración del usuario backup, de la restricción de authorized_keys y del bloque de sshd (sin claves privadas), y prueba de que la clave solo permite transferir ficheros.

## Scripts: contenido de los scripts de copia de PostgreSQL y de Moodle (sin contraseñas) y salida de una ejecución manual.

### Script copia postgres

```
alex@server2:~$ sudo cat /usr/local/sbin/backup-postgres.sh
#!/usr/bin/env bash
set -euo pipefail

readonly DB_NAME="${1:-moodle_db}"
readonly DEFAULT_PASSWORD_FILE="/etc/restic/password"
readonly BACKUP_TAG="postgres-moodle"

TMP_DIR="$(mktemp -d /var/tmp/pg-backup.XXXXXX)"
chown postgres:postgres "$TMP_DIR"
chmod 0700 "$TMP_DIR"

cleanup() {
  rm -rf -- "$TMP_DIR"
}
trap cleanup EXIT

if [[ -z "${RESTIC_PASSWORD_FILE:-}" ]]; then
  RESTIC_PASSWORD_FILE="$DEFAULT_PASSWORD_FILE"
fi
export RESTIC_PASSWORD_FILE

runuser -u postgres -- pg_dump -Fc -f "$TMP_DIR/${DB_NAME}.dump" "$DB_NAME"
runuser -u postgres -- pg_dumpall --globals-only > "$TMP_DIR/globals.sql"
chmod 0600 "$TMP_DIR/${DB_NAME}.dump" "$TMP_DIR/globals.sql"

rbackup backup --tag "$BACKUP_TAG" "$TMP_DIR"
rbackup snapshots --host "$(hostname -s)" --tag "$BACKUP_TAG" --latest 1
```

### Script ejecucion postgres

``` 
alex@server2:~$ sudo /usr/local/sbin/backup-postgres.sh
repository 7114c091 opened (version 2, compression level auto)
no parent snapshot found, will read all files
[0:00] 100.00%  34 / 34 index files loaded

Files:           2 new,     0 changed,     0 unmodified
Dirs:            3 new,     0 changed,     0 unmodified
Added to the repository: 2.465 MiB (1021.848 KiB stored)

processed 2 files, 2.463 MiB in 0:01
snapshot 63eb75b9 saved
repository 7114c091 opened (version 2, compression level auto)
ID        Time                 Host        Tags             Paths                      Size
------------------------------------------------------------------------------------------------
d64f5794  2026-11-23 09:27:20  server2     postgres-moodle  /var/tmp/pg-backup.knuVmq  3.007 MiB
471b0544  2026-11-23 12:27:09  server2     postgres-moodle  /var/tmp/pg-backup.Jx9y3m  3.178 MiB
1237c190  2026-11-24 02:36:37  server2     postgres-moodle  /var/tmp/pg-backup.wt7Ubz  2.611 MiB
8ed80303  2026-11-25 02:39:37  server2     postgres-moodle  /var/tmp/pg-backup.yptNHn  2.613 MiB
56f1522e  2026-11-25 15:18:26  server2     postgres-moodle  /var/tmp/pg-backup.ueNBYk  1.977 MiB
616a8519  2026-11-26 02:38:27  server2     postgres-moodle  /var/tmp/pg-backup.Q9kGpq  2.617 MiB
bfe97d52  2026-11-27 02:36:37  server2     postgres-moodle  /var/tmp/pg-backup.0DVzn7  2.614 MiB
a9f66883  2026-11-28 02:42:37  server2     postgres-moodle  /var/tmp/pg-backup.8nFkmu  2.626 MiB
018b8e81  2026-11-29 02:35:27  server2     postgres-moodle  /var/tmp/pg-backup.RPH2fC  2.616 MiB
5341cf63  2026-11-30 02:33:37  server2     postgres-moodle  /var/tmp/pg-backup.ZXTzRJ  2.612 MiB
e5c35ea6  2026-12-01 02:31:38  server2     postgres-moodle  /var/tmp/pg-backup.WW0bbw  2.617 MiB
522e4dd0  2026-12-02 02:41:27  server2     postgres-moodle  /var/tmp/pg-backup.vf1kuH  3.036 MiB
62293760  2026-12-03 02:44:27  server2     postgres-moodle  /var/tmp/pg-backup.PYCUdR  3.026 MiB
020f72f6  2026-12-04 02:43:37  server2     postgres-moodle  /var/tmp/pg-backup.P0vsPj  3.019 MiB
b2f00005  2026-12-05 02:41:27  server2     postgres-moodle  /var/tmp/pg-backup.FAOMOi  3.019 MiB
0cec4df1  2026-12-06 02:33:37  server2     postgres-moodle  /var/tmp/pg-backup.arwiqD  3.011 MiB
70a9ed71  2026-12-07 02:43:37  server2     postgres-moodle  /var/tmp/pg-backup.E37YXr  3.024 MiB
954eb229  2026-12-08 02:31:37  server2     postgres-moodle  /var/tmp/pg-backup.rsKbqY  3.008 MiB
07ffdafb  2026-12-09 02:36:37  server2     postgres-moodle  /var/tmp/pg-backup.tol9So  3.016 MiB
6549ea1f  2026-12-10 02:41:27  server2     postgres-moodle  /var/tmp/pg-backup.KPEdkS  3.021 MiB
dbe3bc5a  2026-12-11 02:36:37  server2     postgres-moodle  /var/tmp/pg-backup.GU8tpI  3.019 MiB
9bdf07cf  2026-12-12 02:32:27  server2     postgres-moodle  /var/tmp/pg-backup.Iycom4  3.029 MiB
b4cdb49d  2026-12-13 02:32:37  server2     postgres-moodle  /var/tmp/pg-backup.9VXUHn  3.017 MiB
bfdde1b0  2026-12-14 02:37:37  server2     postgres-moodle  /var/tmp/pg-backup.Qc396i  3.014 MiB
6dfec285  2026-12-15 02:40:37  server2     postgres-moodle  /var/tmp/pg-backup.urLdUh  3.016 MiB
51d5bfd1  2026-12-16 02:42:37  server2     postgres-moodle  /var/tmp/pg-backup.zfB7CE  3.018 MiB
9d9adb87  2026-12-17 02:42:37  server2     postgres-moodle  /var/tmp/pg-backup.42SG47  3.023 MiB
8507ef27  2026-12-18 02:32:27  server2     postgres-moodle  /var/tmp/pg-backup.uyOfht  3.011 MiB
6d76bdb5  2026-12-19 02:42:37  server2     postgres-moodle  /var/tmp/pg-backup.2Cqk9M  3.017 MiB
f16b482c  2026-12-20 02:39:37  server2     postgres-moodle  /var/tmp/pg-backup.K2aOt7  3.014 MiB
63eb75b9  2026-12-20 16:56:48  server2     postgres-moodle  /var/tmp/pg-backup.Vkex9M  2.463 MiB
------------------------------------------------------------------------------------------------
31 snapshots
```

### Script copia moodle

```
alex@server1:~$ sudo cat /usr/local/sbin/backup-moodle.sh  
#!/usr/bin/env bash
set -euo pipefail

readonly MOODLE_DIR="/var/www/moodle"
readonly MOODLEDATA_DIR="/var/moodledata"
readonly RESTIC_REPO="sftp:backup@172.22.8.198:/repos/server1"
export RESTIC_REPOSITORY="$RESTIC_REPO"
export RESTIC_PASSWORD_FILE="/etc/restic/password"
readonly SFTP_CMD="ssh -i /root/.ssh/id_ed25519_backup backup@172.22.8.198 -s sftp"
readonly SYSTEMD_UNITS=(
  "/etc/systemd/system/moodle-backup.service"
  "/etc/systemd/system/moodle-backup.timer"
)

META_DIR=""
MAINTENANCE_ENABLED=0

run_as_www_data() {
  if [[ "${EUID:-$(id -u)}" -eq 0 ]]; then
    runuser -u www-data -- "$@"
  else
    sudo -u www-data "$@"
  fi
}

cleanup() {
  local exit_code=$?
  trap - EXIT

  if [[ "$MAINTENANCE_ENABLED" -eq 1 ]] && [[ -f "$MOODLE_DIR/admin/cli/maintenance.php" ]]; then
    run_as_www_data php "$MOODLE_DIR/admin/cli/maintenance.php" --disable || true
  fi

  if [[ -n "$META_DIR" ]] && [[ -d "$META_DIR" ]]; then
    rm -rf -- "$META_DIR"
  fi

  exit "$exit_code"
}
trap cleanup EXIT

for cmd in restic php; do
  if ! command -v "$cmd" >/dev/null 2>&1; then
    echo "Error: falta el comando requerido '$cmd'" >&2
    exit 1
  fi
done

if [[ ! -r "$RESTIC_PASSWORD_FILE" ]]; then
  echo "Error: no se puede leer '$RESTIC_PASSWORD_FILE'" >&2
  exit 1
fi

export RESTIC_REPOSITORY="$RESTIC_REPO"
readonly RESTIC_ARGS=(-o "sftp.command=$SFTP_CMD")

META_DIR="$(mktemp -d /tmp/moodle-meta.XXXXXX)"
chmod 700 "$META_DIR"

run_as_www_data php "$MOODLE_DIR/admin/cli/maintenance.php" --enable
MAINTENANCE_ENABLED=1

{
  echo "Fecha UTC: $(date -u '+%Y-%m-%d %H:%M:%S')"
  echo "Host: $(hostname -f 2>/dev/null || hostname)"

  if [[ -f "$MOODLE_DIR/version.php" ]]; then
    printf '\n=== version.php ===\n'
    grep -E '^\$(release|version|branch|maturity)' "$MOODLE_DIR/version.php" || true
  fi

  if [[ -f "$MOODLE_DIR/admin/cli/uninstall_plugins.php" ]]; then
    printf '\n=== Plugins (contrib) ===\n'
    php "$MOODLE_DIR/admin/cli/uninstall_plugins.php" --show-contrib 2>/dev/null || true
  fi

  printf '\n=== Estructura de plugins en moodle/local, mod, blocks, theme ===\n'
  find "$MOODLE_DIR" -maxdepth 3 \
    \( -path "*/local/*" -o -path "*/mod/*" -o -path "*/blocks/*" -o -path "*/theme/*" \) \
    -mindepth 1 2>/dev/null | sort || true
} > "$META_DIR/moodle-version-and-plugins.txt"

readonly CANDIDATE_PATHS=(
  "$MOODLEDATA_DIR"
  "$MOODLE_DIR/config.php"
  "$META_DIR"
  "/etc/nginx"
  "/etc/php"
  "/etc/fail2ban"
  "/etc/nftables.conf"
  "${SYSTEMD_UNITS[@]}"
)

BACKUP_TARGETS=()
for path in "${CANDIDATE_PATHS[@]}"; do
  if [[ -e "$path" ]]; then
    BACKUP_TARGETS+=("$path")
  fi
done

if [[ "${#BACKUP_TARGETS[@]}" -eq 0 ]]; then
  echo "Error: no hay rutas válidas para respaldar" >&2
  exit 1
fi

readonly EXCLUDES=(
  "--exclude=${MOODLEDATA_DIR%/}/cache"
  "--exclude=${MOODLEDATA_DIR%/}/localcache"
  "--exclude=${MOODLEDATA_DIR%/}/sessions"
  "--exclude=${MOODLEDATA_DIR%/}/temp"
  "--exclude=${MOODLEDATA_DIR%/}/trashdir"
  "--exclude=${MOODLEDATA_DIR%/}/muc"
)

restic "${RESTIC_ARGS[@]}" backup \
  --tag moodle-server1 \
  "${EXCLUDES[@]}" \
  "${BACKUP_TARGETS[@]}"

restic "${RESTIC_ARGS[@]}" snapshots --latest 1
```

### Salida copia moodle

```
alex@server1:~$ sudo /usr/local/sbin/backup-moodle.sh
== Modo de mantenimiento (https://moodle-testing.gonzalonazareno.org) ==
Su sitio está actualmente en modo de mantenimiento CLI (Interfaz de Línea de Comandos) No se permite acceso web .
repository f3b09a98 opened (version 2, compression level auto)
no parent snapshot found, will read all files
[0:00] 100.00%  2 / 2 index files loaded

Files:        6157 new,     0 changed,     0 unmodified
Dirs:         4576 new,     0 changed,     0 unmodified
Added to the repository: 44.115 MiB (14.918 MiB stored)

processed 6157 files, 46.697 MiB in 0:03
snapshot 3072ad62 saved
repository f3b09a98 opened (version 2, compression level auto)
ID        Time                 Host        Tags            Paths                       Size
-------------------------------------------------------------------------------------------------
97ea4286  2026-11-24 18:55:01  server1     moodle-server1  /etc/fail2ban               10.473 MiB
                                                           /etc/nftables.conf
                                                           /etc/nginx
                                                           /etc/php
                                                           /tmp/moodle-meta.ltheVx
                                                           /var/moodledata
                                                           /var/www/moodle/config.php

7bcf5b54  2026-11-24 18:57:46  server1     moodle-server1  /etc/fail2ban               10.473 MiB
                                                           /etc/nftables.conf
                                                           /etc/nginx
                                                           /etc/php
                                                           /tmp/moodle-meta.2TspR5
                                                           /var/moodledata
                                                           /var/www/moodle/config.php

3072ad62  2026-12-20 17:54:57  server1     moodle-server1  /etc/fail2ban               46.697 MiB
                                                           /etc/nftables.conf
                                                           /etc/nginx
                                                           /etc/php
                                                           /tmp/moodle-meta.JzKA9a
                                                           /var/moodledata
                                                           /var/www/moodle/config.php
-------------------------------------------------------------------------------------------------
3 snapshots
== Modo de mantenimiento (https://moodle-testing.gonzalonazareno.org) ==
El modo de mantenimiento está desactivado y el sitio vuelve a funcionar con normalidad
```

## systemd: ficheros .service y .timer de copia, retención, comprobación y frescura, salida de systemctl list-timers, de journalctl -u y de systemd-analyze security antes y después, y la prueba de detección de un fallo.

```
alex@server2:~$ sudo sudo cat /etc/systemd/system/backup-postgres.service 
[Unit]
Description=Backup logico de postgres
After=network-online.target postgresql.service
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/backup-postgres.sh moodle_db

alex@server2:~$ sudo sudo cat /etc/systemd/system/backup-postgres.timer   
[Unit]
Description= Bacup diario de posrtgres

[Timer]
OnCalendar=*-*-* 02:30:00
RandomizedDelaySec=15m
Persistent=true

[Install]
WantedBy=timers.target
```

### Comando prune

```
sudo rbackup -r /var/backups/repos/server2 forget \
  --prune \
  --tag postgres-moodle \
  --keep-daily 7 \
  --keep-weekly 4 \
  --keep-monthly 6 \
  --group-by host,tags
```
