# Actividad #9.2: Autenticación Digest

En esta práctica se configura la **autenticación HTTP Digest** (`mod_auth_digest` y `htdigest`) en **Apache HTTP Server** sobre **Ubuntu** para restringir el acceso a dos subdirectorios (`grupo1` y `grupo2`) del *VirtualHost* por defecto según el dominio (*realm*) del usuario, y se lleva a cabo la instalación y aseguramiento de **phpMyAdmin**.

---

## Resumen teórico (Documentación recomendada)

Antes de configurar el servidor, revisamos las fuentes indicadas en el enunciado:

- **Autenticación Digest en Apache (`mod_auth_digest` y `htdigest`):** A diferencia de la autenticación *Basic* (que envía las credenciales codificadas en Base64 y requiere HTTPS para no exponerse), *Digest* utiliza un desafío/respuesta con funciones *hash* evitando enviar la contraseña en claro por la red. En Apache, el fichero generado con `htdigest` almacena `usuario:realm:hash` y exige que el `AuthName` coincida con el *realm* asignado al crear el usuario.
- **Instalación y aseguramiento de phpMyAdmin:** Permite administrar bases de datos MySQL/MariaDB desde una interfaz web, requiriendo configurar la integración con Apache, establecer una clave secreta (`blowfish_secret`) y reforzar el acceso para evitar exposiciones innecesarias.

---

## Paso 1: Habilitar `mod_auth_digest` y crear los subdirectorios `grupo1` y `grupo2`

Activamos el módulo `auth_digest` en Apache, reiniciamos el servicio y creamos los subdirectorios `grupo1` y `grupo2` dentro del directorio raíz del *VirtualHost* por defecto (`/var/www/html/`), junto con un archivo `index.html` de prueba en cada uno.

```bash
sudo a2enmod auth_digest
sudo systemctl restart apache2

sudo mkdir -p /var/www/html/grupo1 /var/www/html/grupo2
echo "<h1>Zona privada - Grupo 1 (dominio1)</h1>" | sudo tee /var/www/html/grupo1/index.html
echo "<h1>Zona privada - Grupo 2 (dominio1)</h1>" | sudo tee /var/www/html/grupo2/index.html
```

> **[INSERTAR CAPTURA 1]:** *Terminal mostrando la activación de `auth_digest` y la creación de los directorios `grupo1` y `grupo2` con sus ficheros de prueba.*

---

## Paso 2: Crear usuarios con `htdigest` en `dominio1` y `dominio2`

Creamos el directorio `/etc/apache2/auth` para almacenar el fichero de claves *digest* y damos de alta usuarios en **`dominio1`** y en **`dominio2`** con la utilidad `htdigest` (usamos `-c` únicamente al crear el fichero por primera vez para no sobrescribirlo después).

```bash
sudo mkdir -p /etc/apache2/auth

# Creamos el fichero y el primer usuario en dominio1
sudo htdigest -c /etc/apache2/auth/usuarios_digest dominio1 user1

# Añadimos un segundo usuario en dominio1
sudo htdigest /etc/apache2/auth/usuarios_digest dominio1 user2

# Añadimos usuarios en dominio2
sudo htdigest /etc/apache2/auth/usuarios_digest dominio2 user3
sudo htdigest /etc/apache2/auth/usuarios_digest dominio2 user4

sudo chown root:www-data /etc/apache2/auth/usuarios_digest
sudo chmod 640 /etc/apache2/auth/usuarios_digest
```

> **[INSERTAR CAPTURA 2]:** *Terminal mostrando la ejecución de `htdigest` creando usuarios en `dominio1` y `dominio2` y el contenido de `/etc/apache2/auth/usuarios_digest`.*

---

## Paso 3: Configurar el acceso a `grupo1` y `grupo2` en el VirtualHost por defecto

Editamos la configuración del *VirtualHost* por defecto (`/etc/apache2/sites-available/000-default.conf`) para proteger tanto `/var/www/html/grupo1` como `/var/www/html/grupo2` mediante autenticación *Digest* (`AuthType Digest`), asignando `AuthName "dominio1"` en ambos casos para que **solo puedan acceder los usuarios del dominio `dominio1`** (`user1` y `user2`, quedando bloqueados los de `dominio2`).

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

Añadimos los bloques `<Directory>` dentro de `<VirtualHost *:80>`:

```apache
<Directory /var/www/html/grupo1>
    AuthType Digest
    AuthName "dominio1"
    AuthDigestProvider file
    AuthUserFile /etc/apache2/auth/usuarios_digest
    Require valid-user
</Directory>

<Directory /var/www/html/grupo2>
    AuthType Digest
    AuthName "dominio1"
    AuthDigestProvider file
    AuthUserFile /etc/apache2/auth/usuarios_digest
    Require valid-user
</Directory>
```

Comprobamos la sintaxis de Apache y aplicamos los cambios:

```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
```

> **[INSERTAR CAPTURA 3]:** *Configuración de `/etc/apache2/sites-available/000-default.conf` y salida de `sudo apache2ctl configtest` (`Syntax OK`).*

---

## Paso 4: Comprobar el acceso a `grupo1` y `grupo2`

Probamos en el navegador o desde consola accediendo a `http://localhost/grupo1/` y `http://localhost/grupo2/`:
- Con un usuario de **`dominio1`** (`user1` o `user2`) el acceso es concedido en ambos directorios.
- Con un usuario de **`dominio2`** (`user3` o `user4`) el servidor rechaza el acceso (`401 Unauthorized`).

> **[INSERTAR CAPTURA 4]:** *Ventana de autenticación Digest y acceso correcto a `grupo1` y `grupo2` con un usuario de `dominio1` (y denegación con un usuario de `dominio2`).*

---

## Paso 5: Instalar y asegurar phpMyAdmin

Instalamos `phpmyadmin` junto con las extensiones PHP habituales (`php-mbstring`, `php-zip`, `php-gd`, `php-json`, `php-curl`) y habilitamos la extensión `mbstring` si es necesario:

```bash
sudo apt update
sudo apt install -y phpmyadmin php-mbstring php-zip php-gd php-curl
sudo phpenmod mbstring
sudo systemctl restart apache2
```

> **[INSERTAR CAPTURA 5]:** *Terminal mostrando la instalación de `phpmyadmin` y el reinicio de Apache.*

Para reforzar la seguridad del acceso a `phpMyAdmin`, restringimos su directorio en Apache (por ejemplo, limitando el acceso a la red local o combinándolo con autenticación adicional) y verificamos la configuración:

```bash
sudo nano /etc/phpmyadmin/apache.conf
```

Dentro del bloque `<Directory /usr/share/phpmyadmin>` podemos restringir el acceso a la IP/red local si lo deseamos (por ejemplo, `Require ip 127.0.0.1 ::1`), comprobamos la sintaxis y recargamos Apache:

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Accedemos en el navegador a `http://localhost/phpmyadmin` e iniciamos sesión con nuestro usuario de base de datos.

> **[INSERTAR CAPTURA 6]:** *Pantalla de inicio de sesión o panel de `phpMyAdmin` en `http://localhost/phpmyadmin`.*
