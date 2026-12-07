# Actividad #9: Autenticación en Apache mediante módulo DBD y MySQL/MariaDB

En esta práctica se configura la autenticación de usuarios en **Apache HTTP Server** sobre **Ubuntu** respaldada por una base de datos **MySQL/MariaDB** a través del módulo **`mod_dbd`** y **`mod_authn_dbd`**, apoyándonos en la documentación oficial y en las guías indicadas en el enunciado.

---

## Resumen teórico (Documentación y guías recomendadas)

Antes de realizar la configuración, recopilamos los puntos clave de las referencias del enunciado:

- **Módulo `mod_dbd` (`https://httpd.apache.org/docs/2.4/mod/mod_dbd.html`):** Gestiona un *pool* de conexiones a bases de datos SQL para los módulos de Apache que lo requieren (`DBDriver`, `DBDParams`, `DBDMin`, `DBDKeep`, `DBDMax`, `DBDExptime`), evitando abrir y cerrar conexiones en cada petición.
- **Autenticación con `mod_authn_dbd` y MySQL/MariaDB (`HowtoForge` y `Rapid7`):** Permite validar usuarios y contraseñas almacenados en una tabla SQL mediante `AuthDBDUserPWQuery` en lugar de usar ficheros planos, apoyándose en el controlador `libaprutil1-dbd-mysql` y, opcionalmente, en caché con `authn_socache`.
- **Gestión de usuarios y permisos en MySQL (`DigitalOcean`):** Permite crear un usuario dedicado (`CREATE USER` o `GRANT ... IDENTIFIED BY ...`), otorgarle únicamente los privilegios necesarios sobre la base de datos de autenticación (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) y aplicar `FLUSH PRIVILEGES`.

---

## Paso 1: Instalar servidor de base de datos, controlador DBD y módulos de Apache

Instalamos el servidor de base de datos (MariaDB/MySQL) y el paquete `libaprutil1-dbd-mysql` para que Apache pueda conectarse mediante el driver `mysql`. Después habilitamos `dbd`, `authn_dbd` y `authn_socache` y reiniciamos Apache.

```bash
sudo apt update
sudo apt install -y mariadb-server mariadb-client libaprutil1-dbd-mysql
sudo a2enmod dbd authn_dbd authn_socache socache_shmcb
sudo systemctl restart apache2
```

*Verificación:* Ejecuta `apache2ctl -M | grep dbd` y comprueba que aparecen `dbd_module` y `authn_dbd_module` cargados.

> **[INSERTAR CAPTURA 1]:** *Terminal mostrando la instalación de `libaprutil1-dbd-mysql`, la activación de los módulos en Apache y el reinicio del servicio.*

---

## Paso 2: Crear la base de datos, el usuario con permisos y la tabla de autenticación

Accedemos a la consola de MySQL/MariaDB como `root` para crear la base de datos, un usuario específico con privilegios acotados a esa base de datos y la tabla donde se guardarán los usuarios y sus contraseñas cifradas.

```bash
sudo mysql -u root -p
```

Dentro del intérprete SQL ejecutamos:

```sql
CREATE DATABASE defaultsite_db;

CREATE USER 'defaultsite_admin'@'localhost' IDENTIFIED BY 'password';
GRANT SELECT, INSERT, UPDATE, DELETE ON defaultsite_db.* TO 'defaultsite_admin'@'localhost';
FLUSH PRIVILEGES;

USE defaultsite_db;

CREATE TABLE mysql_auth (
    username VARCHAR(191) NOT NULL,
    passwd VARCHAR(191),
    groups VARCHAR(191),
    PRIMARY KEY (username)
);
```

Generamos el *hash* de la contraseña para un usuario de prueba (por ejemplo, `siteuser`) con `htpasswd` y lo insertamos en la tabla `mysql_auth`:

```bash
htpasswd -bns siteuser siteuser
```

Con la salida generada (`{SHA}...`), insertamos el registro en la tabla:

```sql
INSERT INTO mysql_auth (username, passwd, groups)
VALUES ('siteuser', '{SHA}tk7HEH6Wo7SKT6+3FHCgiGnJ6dA=', 'sitegroup');
EXIT;
```

*Verificación:* Conéctate con `mysql -u defaultsite_admin -p defaultsite_db` y ejecuta `SELECT username, groups FROM mysql_auth;` para confirmar que el usuario existe y la tabla responde.

> **[INSERTAR CAPTURA 2]:** *Consola SQL mostrando la creación de la base de datos, la asignación de permisos y el registro insertado en `mysql_auth`.*

---

## Paso 3: Crear el directorio protegido y configurar Apache (`mod_dbd` + `mod_authn_dbd`)

Creamos el directorio que queremos proteger dentro de la raíz web de Apache y ajustamos su propietario:

```bash
sudo mkdir -p /var/www/html/protecteddir
echo "<h1>Acceso concedido a protecteddir (autenticación DBD)</h1>" | sudo tee /var/www/html/protecteddir/index.html
sudo chown -R www-data:www-data /var/www/html/protecteddir
```

Editamos la configuración del sitio por defecto (`/etc/apache2/sites-available/000-default.conf`) para definir el *pool* de conexiones `mod_dbd` y proteger `/var/www/html/protecteddir` con `mod_authn_dbd`:

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

Añadimos la configuración correspondiente:

```apache
DBDriver mysql
DBDParams "dbname=defaultsite_db user=defaultsite_admin pass=password"
DBDMin 4
DBDKeep 8
DBDMax 20
DBDExptime 300

<Directory /var/www/html/protecteddir>
    AuthType Basic
    AuthName "My Server"
    AuthBasicProvider dbd socache
    AuthnCacheProvideFor dbd
    AuthnCacheContext my-server
    AuthDBDUserPWQuery "SELECT passwd FROM mysql_auth WHERE username = %s"
    Require valid-user
</Directory>
```

Comprobamos la sintaxis y reiniciamos Apache:

```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
```

*Verificación:* La orden `sudo apache2ctl configtest` debe devolver `Syntax OK` sin errores de `DBDriver` ni `DBDParams`.

> **[INSERTAR CAPTURA 3]:** *Archivo de configuración de Apache con las directivas `DBD*` y `<Directory /var/www/html/protecteddir>` y salida `Syntax OK`.*

---

## Paso 4: Comprobar el acceso autenticado al directorio

Abrimos el navegador o consultamos desde terminal la ruta `http://localhost/protecteddir/` (o `http://<ip-del-servidor>/protecteddir/`):

- Si se cancela o se introducen credenciales incorrectas, el servidor devuelve `401 Unauthorized`.
- Al introducir `siteuser` y su contraseña correspondiente, Apache consulta `mysql_auth` mediante `mod_authn_dbd` y muestra el contenido protegido.

*Verificación:* Solicita la URL sin credenciales con `curl -I http://localhost/protecteddir/` y confirma que responde `HTTP/1.1 401 Unauthorized`.

> **[INSERTAR CAPTURA 4]:** *Solicitud de autenticación y acceso correcto al directorio protegido mediante credenciales almacenadas en la base de datos.*
