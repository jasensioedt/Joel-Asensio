# Copias de seguridad con la estrategia 3-2-1

Una copia de seguridad (backup) es un duplicado de los datos para poder recuperarlos si se pierden o se estropean. La estrategia 3-2-1 dice que hay que tener 3 copias de los datos, en 2 sitios distintos y con 1 de ellas fuera del servidor.

En esta práctica uso Restic, que cifra las copias y no guarda dos veces lo mismo (deduplicación). Hago una copia en el disco del servidor y otra en la nube (Mega), la automatizo con systemd y al final pruebo a restaurar.

## Datos que se copian

En el servidor tengo una web con Apache y una base de datos con MariaDB. Copio esto:

- Base de datos `tienda` (`/var/backups/mariadb/tienda.sql`): es lo más importante. Copia diaria, en disco local y en la nube.
- Página web (`/var/www/html`): copia diaria, en disco local y en la nube.
- Configuración (`/etc`): copia diaria, en disco local y en la nube.

La base de datos no la copio desde `/var/lib/mysql`, porque con el servicio encendido la copia puede salir mal. Hago un volcado con `mariadb-dump` y copio el fichero `.sql`.

`/etc` cambia poco, pero lo copio cada día igual, porque Restic solo guarda lo que ha cambiado y casi no ocupa.

## Estrategia 3-2-1

- 3 copias: los datos originales, el repositorio local y el repositorio de la nube.
- 2 soportes: el disco del servidor y Mega.
- 1 fuera del servidor: la de Mega, que además está cifrada.

```mermaid
flowchart LR
    A[Servidor: web, base de datos y /etc] -->|restic backup| B[Repositorio local /srv/restic-repo]
    B -->|restic copy con rclone| C[Repositorio en Mega]
    B -->|restic restore| D[/tmp/restore_test]
```

## Instalar los paquetes

Instalo Apache, MariaDB y Restic. La versión de rclone que viene en `apt` no tenía el remoto de Mega, así que la instalo con el script de la web oficial.

```bash
sudo -i
apt update
apt install -y apache2 mariadb-server restic curl
curl https://rclone.org/install.sh | bash
```

## Crear los datos de prueba

Creo una web sencilla y una base de datos con una tabla, para tener algo que copiar y luego borrar.

![Datos de prueba](../img/respaldos/crear_datos.png)

```bash
echo "<h1>Web de prueba</h1>" > /var/www/html/index.html
mariadb -e "CREATE DATABASE tienda; CREATE TABLE tienda.productos (id INT AUTO_INCREMENT PRIMARY KEY, nombre VARCHAR(50)); INSERT INTO tienda.productos (nombre) VALUES ('teclado'),('raton'),('monitor');"
mariadb -e "SELECT * FROM tienda.productos;"
```

## Configurar la nube

Con `rclone config` creo un remoto nuevo que se llama `practica`, de tipo `mega`, con mi usuario y contraseña. Después compruebo que conecta con `lsd`.

![Configuración de rclone](../img/respaldos/rclone_config.png)

```bash
rclone config
rclone lsd practica:
```

## Contraseña del repositorio

Genero una contraseña aleatoria y la guardo en un fichero con permisos `600`. Así solo root puede leerla y no tengo que escribirla en el script.

```bash
openssl rand -base64 32 > /root/.restic-pass
chmod 600 /root/.restic-pass
```

Guardo una copia de la contraseña fuera del servidor, porque sin ella no se puede restaurar nada.

## Crear los repositorios

Inicializo el repositorio local y el de la nube. Los dos se cifran con AES-256. El de la nube lo creo con `--from-repo` para que use la misma configuración que el local y se puedan copiar datos de uno a otro.

```bash
export RESTIC_PASSWORD_FILE=/root/.restic-pass
restic -r /srv/restic-repo init
restic -r rclone:practica:restic-backup init --from-repo /srv/restic-repo --from-password-file /root/.restic-pass --copy-chunker-params
```

## Script de copia

El script hace el volcado de la base de datos, copia todo al repositorio local, lo copia a la nube y borra los snapshots viejos. Me quedo con 7 diarios, 4 semanales y 6 mensuales.

```bash
#!/bin/bash
set -e
export RESTIC_PASSWORD_FILE=/root/.restic-pass
export RCLONE_CONFIG=/root/.config/rclone/rclone.conf
L=/srv/restic-repo
R=rclone:practica:restic-backup
mkdir -p /var/backups/mariadb
mariadb-dump --databases tienda > /var/backups/mariadb/tienda.sql
restic -r $L backup /etc /var/www/html /var/backups/mariadb
restic -r $R copy --from-repo $L --from-password-file $RESTIC_PASSWORD_FILE
for r in $L $R; do
    restic -r $r forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
done
```

## Primera copia

Ejecuto el script. Como es la primera vez, guarda todos los ficheros. En Mega aparece la carpeta `restic-backup` con el repositorio cifrado (`data`, `index`, `keys`, `locks`, `snapshots` y `config`).

![Primera copia](../img/respaldos/primera_copia.png)

```bash
/usr/local/bin/backup.sh
```

## Copia incremental

Añado una línea a la web y un producto a la base de datos, y vuelvo a ejecutar el script. Restic solo guarda lo que ha cambiado. Al final aplica la política de retención y se queda con los 2 snapshots, y después se comprueba el repositorio de la nube.

![Copia incremental](../img/respaldos/segunda_copia.png)

```bash
echo "<p>Cambio de prueba</p>" >> /var/www/html/index.html
mariadb -e "INSERT INTO tienda.productos (nombre) VALUES ('altavoces');"
/usr/local/bin/backup.sh
```

## Ver los snapshots

Miro los snapshots de los dos repositorios. En cada uno hay 2.

![Snapshots](../img/respaldos/snapshots.png)

```bash
restic -r /srv/restic-repo snapshots
restic -r rclone:practica:restic-backup snapshots
```

## Automatizar con systemd

Creo un servicio que ejecuta el script y un temporizador que lo lanza todos los días a las 02:00. Con `Persistent=true`, si el servidor estaba apagado a esa hora, la copia se hace cuando se enciende.

```bash
cat > /etc/systemd/system/proyecto-backup.service <<'EOF'
[Unit]
Description=Copia de seguridad con Restic
Wants=network-online.target
After=network-online.target mariadb.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
EOF
cat > /etc/systemd/system/proyecto-backup.timer <<'EOF'
[Unit]
Description=Copia de seguridad diaria a las 02:00

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF
systemctl daemon-reload
systemctl enable --now proyecto-backup.timer
```

Pruebo que el servicio funciona y miro cuándo se ejecutará la próxima vez.

```bash
systemctl start proyecto-backup.service
systemctl status proyecto-backup.service
systemctl list-timers proyecto-backup.timer
```

## Prueba de recuperación

Hago una copia nueva y después borro la web y la tabla de la base de datos, como si hubiera pasado un desastre.

```bash
/usr/local/bin/backup.sh
rm /var/www/html/index.html
mariadb -e "DROP TABLE tienda.productos;"
```

Restauro el último snapshot en `/tmp/restore_test`, que es una carpeta temporal, para ver que el contenido está bien antes de tocar nada. Con `cat` veo la web y con `grep` los datos de la tabla.

![Restauración](../img/respaldos/restauracion.png)

```bash
restic -r /srv/restic-repo restore latest --target /tmp/restore_test
cat /tmp/restore_test/var/www/html/index.html
grep "INSERT INTO" /tmp/restore_test/var/backups/mariadb/tienda.sql
```

Como está todo, lo copio otra vez a su sitio y compruebo que la tabla ha vuelto.

```bash
cp /tmp/restore_test/var/www/html/index.html /var/www/html/index.html
mariadb < /tmp/restore_test/var/backups/mariadb/tienda.sql
mariadb -e "SELECT * FROM tienda.productos;"
```

## Comprobar los repositorios

Para terminar, compruebo con `restic check` que los dos repositorios están bien. En los dos tiene que salir `no errors were found`.

![Check](../img/respaldos/check.png)

```bash
restic -r /srv/restic-repo check
restic -r rclone:practica:restic-backup check
```
