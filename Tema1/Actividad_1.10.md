# Actividad #10: Configuración de HTTPS en AWS EC2 (Certificado Autofirmado y Let's Encrypt)

En esta práctica se configura el protocolo seguro **HTTPS** sobre un servidor web **Apache** desplegado en una instancia **EC2 de AWS** (Ubuntu). El proceso se divide en dos fases:
1. Creación y configuración de un **certificado SSL/TLS autofirmado** mediante `OpenSSL`.
2. Configuración de un dominio dinámico gratuito en **No-IP** y obtención de un **certificado SSL/TLS válido** emitido por **Let's Encrypt** usando `Certbot`.

---

## Requisitos Previos en AWS

Antes de comenzar con la configuración en el servidor, preparamos la infraestructura en AWS:

1. **Lanzar una instancia EC2** con sistema operativo **Ubuntu Server** (20.04 / 22.04 / 24.04 LTS) y una **IP Pública** asignada.
2. **Configurar el Grupo de Seguridad (Security Group)** de la instancia abriendo los siguientes puertos en las reglas de entrada (*Inbound rules*):
   - **SSH (Puerto 22):** Para conectarnos por terminal.
   - **HTTP (Puerto 80):** Necesario para el tráfico web normal y para la validación de Let's Encrypt.
   - **HTTPS (Puerto 443):** Necesario para el tráfico web cifrado.
  

<img width="1709" height="833" alt="imagen" src="https://github.com/user-attachments/assets/24b83b53-50dc-4d08-8b8b-49a041715d18" />


3. Conectarse a la instancia por SSH y actualizar los repositorios e instalar **Apache**:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install apache2 -y
```

<img width="1534" height="759" alt="imagen" src="https://github.com/user-attachments/assets/6f26a221-0ada-4a12-8e8b-2303113a83f1" />


---

## Parte 1: Certificado SSL/TLS Autofirmado con OpenSSL

### 1.1. Creación del certificado y la clave privada
Utilizamos la herramienta `openssl` para generar simultáneamente una clave privada RSA de 2048 bits y un certificado autofirmado válido por 365 días:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/apache-selfsigned.key \
  -out /etc/ssl/certs/apache-selfsigned.crt
```

Durante el proceso nos solicitará rellenar una serie de campos (país, provincia, localidad, organización, etc.). El más importante es **`Common Name`**, donde debemos introducir la **IP pública de nuestra instancia EC2**.

<img width="1920" height="413" alt="imagen" src="https://github.com/user-attachments/assets/4048ab56-cd9c-488a-a0e0-b205548d088c" />


### 1.2. Activación del módulo SSL y configuración del Virtual Host
Habilitamos el módulo `ssl` de Apache:
```bash
sudo a2enmod ssl
```

Editamos el archivo de configuración del Virtual Host por defecto para SSL (`/etc/apache2/sites-available/default-ssl.conf`):
```bash
sudo nano /etc/apache2/sites-available/default-ssl.conf
```

Buscamos las directivas `SSLCertificateFile` y `SSLCertificateKeyFile` y las modificamos para que apunten a los archivos que acabamos de generar:
```apache
<IfModule mod_ssl.c>
    <VirtualHost _default_:443>
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html

        ErrorLog \${APACHE_LOG_DIR}/error.log
        CustomLog \${APACHE_LOG_DIR}/access.log combined

        SSLEngine on

        SSLCertificateFile      /etc/ssl/certs/apache-selfsigned.crt
        SSLCertificateKeyFile   /etc/ssl/private/apache-selfsigned.key

        <FilesMatch "\.(cgi|shtml|phtml|php)\$">
            SSLOptions +StdEnvVars
        </FilesMatch>
        <Directory /usr/lib/cgi-bin>
            SSLOptions +StdEnvVars
        </Directory>
    </VirtualHost>
</IfModule>
```

> 📸 **[CAPTURA 3: Contenido del archivo `/etc/apache2/sites-available/default-ssl.conf` mostrando las rutas del certificado y la clave privada configuradas]**

### 1.3. Activación del sitio y comprobación
Habilitamos el Virtual Host SSL, comprobamos que la sintaxis de Apache sea correcta y reiniciamos el servicio:
```bash
sudo a2ensite default-ssl.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Accedemos desde el navegador a `https://<IP_PUBLICA_EC2>`. Al ser un certificado autofirmado, el navegador mostrará una advertencia de seguridad (*"La conexión no es privada"* o *"Riesgo potencial de seguridad"*). Aceptamos el riesgo para continuar y verificamos que carga la página de Apache por HTTPS.

> 📸 **[CAPTURA 4: Navegador mostrando la advertencia de certificado autofirmado y posteriormente la página de Apache cargada bajo `https://<IP_PUBLICA_EC2>` junto con los detalles del certificado]**

---

## Parte 2: HTTPS con Let's Encrypt y Certbot (Dominio No-IP)

Para obtener un certificado reconocido por los navegadores sin advertencias de seguridad, necesitamos un nombre de dominio asociado a nuestra IP pública.

### 2.1. Registro en No-IP y configuración DNS
1. Nos registramos de forma gratuita en [No-IP](https://noip.com).
2. En el panel de control (*Dynamic DNS > No-IP Hostnames*), creamos un nuevo **Hostname** (por ejemplo: `practica-aws-redes.ddns.net`) seleccionando el tipo de registro **DNS Host (A)** y apuntando a la **IP pública de nuestra instancia EC2**.

> 📸 **[CAPTURA 5: Panel de control de No-IP mostrando el nombre de dominio creado y apuntando correctamente a la IP pública de la instancia EC2]**

### 2.2. Configuración del Virtual Host HTTP en Apache
Antes de lanzar Certbot, creamos un Virtual Host específico para nuestro dominio en el puerto 80 para que Let's Encrypt pueda validar que somos los propietarios del dominio.

Creamos el directorio web y un archivo `index.html` de prueba:
```bash
sudo mkdir -p /var/www/practica-https
echo "<h1>Practica HTTPS con Let's Encrypt en AWS EC2</h1>" | sudo tee /var/www/practica-https/index.html
```

Creamos el archivo de configuración del sitio (`/etc/apache2/sites-available/practica-https.conf`):
```bash
sudo nano /etc/apache2/sites-available/practica-https.conf
```

Añadimos la siguiente configuración (sustituyendo el `ServerName` por tu dominio de No-IP):
```apache
<VirtualHost *:80>
    ServerName tu-dominio.ddns.net
    DocumentRoot /var/www/practica-https

    ErrorLog \${APACHE_LOG_DIR}/error.log
    CustomLog \${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Activamos el nuevo sitio, desactivamos el sitio SSL autofirmado anterior para evitar conflictos, y recargamos Apache:
```bash
sudo a2dissite default-ssl.conf
sudo a2ensite practica-https.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

### 2.3. Instalación de Certbot y emisión del certificado
Instalamos `certbot` junto con el complemento específico para Apache:
```bash
sudo apt install certbot python3-certbot-apache -y
```

Ejecutamos Certbot indicando nuestro dominio de No-IP:
```bash
sudo certbot --apache -d tu-dominio.ddns.net
```

Durante la ejecución interactiva:
1. Introducimos nuestro correo electrónico para avisos de renovación.
2. Aceptamos los términos del servicio (`Y`).
3. Indicamos si deseamos compartir el correo con la EFF (`N`).
4. Certbot verificará el dominio, descargará el certificado de Let's Encrypt y modificará automáticamente nuestro Virtual Host de Apache para habilitar HTTPS y redirigir el tráfico HTTP a HTTPS.

> 📸 **[CAPTURA 6: Terminal mostrando la ejecución exitosa de `sudo certbot --apache` con el mensaje `Successfully deployed certificate`]**

### 2.4. Verificación final y renovación automática
Comprobamos que el temporizador de renovación automática de Certbot está activo en el sistema:
```bash
sudo systemctl status certbot.timer
```

Finalmente, abrimos el navegador y accedemos a `https://ddns.net`. Comprobamos que la conexión es segura, que aparece el candado sin advertencias y que el certificado está emitido por **Let's Encrypt**.

> 📸 **[CAPTURA 7: Navegador mostrando la web cargada mediante `https://ddns.net` con el candado de seguridad válido y la información del certificado emitido por Let's Encrypt]**
