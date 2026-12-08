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

<img width="1239" height="330" alt="imagen" src="https://github.com/user-attachments/assets/90331abd-5e8a-46d8-b040-b41dbe7b69bb" />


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
<img width="1082" height="417" alt="imagen" src="https://github.com/user-attachments/assets/6b8a9517-e115-47a9-9145-a6a6785c6df7" />

<img width="805" height="123" alt="imagen" src="https://github.com/user-attachments/assets/107906ec-782e-404c-a599-db1c86920368" />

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

<img width="509" height="341" alt="imagen" src="https://github.com/user-attachments/assets/4756bb16-51ea-4b9a-b153-81922028a2bc" />

<img width="1037" height="110" alt="imagen" src="https://github.com/user-attachments/assets/72776982-4e53-42f6-b907-5b0d82ae8789" />

---

## Paso 4: Comprobar el acceso a `grupo1` y `grupo2`

Probamos en el navegador o desde consola accediendo a `http://localhost/grupo1/` y `http://localhost/grupo2/`:
- Con un usuario de **`dominio1`** (`user1` o `user2`) el acceso es concedido en ambos directorios.
<img width="632" height="180" alt="imagen" src="https://github.com/user-attachments/assets/280ead25-0977-4417-b42f-c61d7ff0258f" />

- Con un usuario de **`dominio2`** (`user3` o `user4`) el servidor rechaza el acceso (`401 Unauthorized`).
<img width="675" height="341" alt="imagen" src="https://github.com/user-attachments/assets/ca220cf6-43b4-42d7-afed-3a8c93eff79e" />


---

## Paso 5: Instalar y asegurar phpMyAdmin

Instalamos `phpmyadmin` junto con las extensiones PHP habituales (`php-mbstring`, `php-zip`, `php-gd`, `php-json`, `php-curl`) y habilitamos la extensión `mbstring` si es necesario:

```bash
sudo apt update
sudo apt install -y phpmyadmin php-mbstring php-zip php-gd php-curl
sudo phpenmod mbstring
sudo systemctl restart apache2
```

<img width="1019" height="619" alt="imagen" src="https://github.com/user-attachments/assets/3feb4bab-aed6-425f-9bee-55492b52b005" />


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

<img width="755" height="484" alt="imagen" src="https://github.com/user-attachments/assets/99bc158a-04c3-475e-93f1-a5c5ed4f3e72" />

<img width="1051" height="691" alt="imagen" src="https://github.com/user-attachments/assets/d6a53770-37ff-46ef-8dba-8971607c90fb" />


