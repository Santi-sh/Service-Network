# Actividad #7: Reescritura

En esta práctica se configura y comprueba el funcionamiento del módulo **`mod_rewrite`** en **Apache HTTP Server** sobre **Ubuntu**, apoyándonos en la documentación oficial sobre mapeo de contenidos y realizando los ejercicios prácticos propuestos sobre reescritura y redirección de URLs.

---

## Resumen teórico (Documentación oficial)

Antes de implementar las reglas de reescritura, revisamos los conceptos clave en la documentación recomendada del enunciado:

- **Mapeo de URLs a ubicaciones del sistema de archivos (`http://httpd.apache.org/docs/current/urlmapping.html`):** Explica cómo Apache traduce una URL solicitada por el cliente hacia un recurso físico en el servidor mediante directivas como `DocumentRoot`, `Alias` y `Redirect`.
- **Módulo `mod_rewrite` (`http://httpd.apache.org/docs/current/mod/mod_rewrite.html`):** Motor basado en reglas y expresiones regulares que permite manipular y reescribir URLs al vuelo antes de que Apache resuelva la petición.
- **Directivas principales:**
  - `RewriteEngine On`: Activa el motor de reescritura en el contexto actual (`VirtualHost`, `<Directory>` o `.htaccess`).
  - `RewriteBase`: Establece el prefijo de URL base para reescrituras relativas dentro de directorios.
  - `RewriteCond`: Define condiciones previas que deben cumplirse para que se ejecute la regla siguiente.
  - `RewriteRule`: Define el patrón de búsqueda (expresión regular), la URL de destino y las banderas (*flags*) como `[L]` (*Last*), `[R=301]` (*Redirect*) o `[NC]` (*No Case*).

---

## Paso 1: Habilitar el módulo `mod_rewrite` y preparar el entorno

Por defecto, `mod_rewrite` viene instalado en Apache 2.4 en Ubuntu, pero deshabilitado. Lo activamos con `a2enmod`, instalamos PHP (necesario para probar los scripts dinámicos de los ejemplos) y reiniciamos el servicio.

```bash
sudo a2enmod rewrite
sudo apt update && sudo apt install -y php libapache2-mod-php
sudo systemctl restart apache2
```

<img width="1070" height="407" alt="imagen" src="https://github.com/user-attachments/assets/e00b455f-d974-4e65-83ef-a0d0a31a5650" />

---

## Paso 2: Configurar la directiva `<Directory>` (sin usar `.htaccess`)

Tal como indica la nota del enunciado, en lugar de utilizar archivos `.htaccess`, incluimos las directivas de reescritura directamente dentro del bloque `<Directory /var/www/html>` del archivo de configuración de nuestro sitio (`/etc/apache2/sites-available/000-default.conf`), lo que además mejora el rendimiento del servidor.

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

Estructura base dentro del `<VirtualHost *:80>`:

```apache
<Directory /var/www/html>
    Options FollowSymLinks
    AllowOverride None
    RewriteEngine On
    RewriteBase /

    # Aquí iremos añadiendo las reglas RewriteRule de cada ejercicio
</Directory>
```

---

## Paso 3: Ejercicios prácticos (`pledin` - Módulo `mod_rewrite` en Apache)

Realizamos los ejercicios propuestos en el artículo de referencia (`http://www.josedomingo.org/pledin/2011/10/ejemplos-del-modulo-rewrite-en-apache-2-2/`), creando los ficheros necesarios en `/var/www/html/` y probando cada regla.

### 3.1. Reescritura simple de una página HTML a otra (`pagina1.html` → `pagina2.html`)

Creamos dos ficheros de prueba sencillos en `/var/www/html/`:

```bash
echo "<h1>Esta es la Página 1</h1>" | sudo tee /var/www/html/pagina1.html
echo "<h1>Esta es la Página 2 (destino reescrito)</h1>" | sudo tee /var/www/html/pagina2.html
```
<img width="1166" height="92" alt="imagen" src="https://github.com/user-attachments/assets/c3c402bf-2987-4942-8e0b-9f18eb425b94" />

Añadimos la regla en `<Directory /var/www/html>`:
```apache
RewriteRule ^pagina1\.html$ pagina2.html [L]
```

<img width="491" height="197" alt="imagen" src="https://github.com/user-attachments/assets/afbd5b38-4ce3-4073-90dc-5a04aa2ae1de" />


- **Funcionamiento:** Cuando el usuario solicita `http://localhost/pagina1.html`, Apache sirve internamente el contenido de `pagina2.html` sin que cambie la URL en la barra de direcciones del navegador.

### 3.2. URLs amigables con parámetros (`operacion.php`)

Creamos el script `/var/www/html/operacion.php` que recibe tres parámetros por `GET` (`op`, `op1` y `op2`):

```bash
sudo nano /var/www/html/operacion.php
```

Contenido de `operacion.php`:
```php
<?php
$op  = $_GET['op']  ?? '';
$op1 = $_GET['op1'] ?? 0;
$op2 = $_GET['op2'] ?? 0;

if ($op === 'suma') {
    echo "<h1>Resultado: $op1 + $op2 = " . ($op1 + $op2) . "</h1>";
} elseif ($op === 'resta') {
    echo "<h1>Resultado: $op1 - $op2 = " . ($op1 - $op2) . "</h1>";
} else {
    echo "<h1>Operación no válida</h1>";
}
?>
```
<img width="803" height="314" alt="imagen" src="https://github.com/user-attachments/assets/5d178e44-2def-48ee-8797-1de28a337d96" />


Añadimos la regla de reescritura en `<Directory /var/www/html>`:
```apache
RewriteRule ^([a-z]+)/([0-9]+)/([0-9]+)$ operacion.php?op=$1&op1=$2&op2=$3 [L]
```

- `([a-z]+)` captura en `$1` el nombre de la operación (solo letras minúsculas).
- `([0-9]+)` captura en `$2` el primer operando numérico.
- `([0-9]+)` captura en `$3` el segundo operando numérico.
- **Funcionamiento:** Al acceder a una URL limpia como `http://localhost/suma/5/3`, Apache la traduce internamente a `operacion.php?op=suma&op1=5&op2=3`.

<img width="800" height="218" alt="imagen" src="https://github.com/user-attachments/assets/fd7052e0-5851-4d6c-877d-6515b1184996" />

---

## Paso 4: Ejemplos adicionales de redirecciones útiles (`elarraydejota`)

Siguiendo la guía complementaria de redirecciones comunes con `mod_rewrite`, probamos también reglas con condiciones (`RewriteCond`) y redirecciones externas (`[R=301]`) dentro de `<Directory /var/www/html>`, validando la sintaxis y recargando Apache antes de probar en el navegador.

### 4.1. Redirección de dominio sin `www` a dominio con `www` (o viceversa)

```apache
RewriteCond %{HTTP_HOST} ^ejemplo\.com$ [NC]
RewriteRule ^(.*)$ [http://www.ejemplo.com/$1](http://www.ejemplo.com/$1) [R=301,L]
```

- `RewriteCond %{HTTP_HOST}` comprueba si el dominio solicitado no lleva `www`.
- `[R=301,L]` devuelve una redirección permanente HTTP `301` hacia la URL con `www` conservando la ruta capturada en `$1`.

**Cómo probarlo en el navegador:**
1. Añade temporalmente `127.0.0.1 ejemplo.com` en `/etc/hosts` (`sudo nano /etc/hosts`), valida la configuración con `sudo apache2ctl configtest` y recarga Apache con `sudo systemctl reload apache2`.
2. Abre las herramientas de desarrollador del navegador (`F12` -> pestaña **Red / Network**) y visita `http://ejemplo.com/pagina2.html`.
3. Observa la respuesta `301` y la cabecera `Location` hacia `http://www.ejemplo.com/pagina2.html` (después retira la línea `127.0.0.1 ejemplo.com` de `/etc/hosts` para no alterar tu entorno).

> **[INSERTAR CAPTURA 4.1]:** *Navegador (con herramientas de red abiertas o barra de direcciones) mostrando la redirección `301` de `ejemplo.com` hacia `www.ejemplo.com`.*

### 4.2. Redirección de HTTP a HTTPS

```apache
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
```

- Comprueba si la conexión no está cifrada (`%{HTTPS} off`) y redirige automáticamente a la versión `https://`.

**Cómo probarlo en el navegador:**
1. Añade la regla dentro de `<Directory /var/www/html>`, ejecuta `sudo apache2ctl configtest && sudo systemctl reload apache2`.
2. Entra en `http://localhost/pagina2.html` en el navegador y observa cómo intenta pasar a `https://localhost/pagina2.html` (si no tienes SSL/HTTPS configurado en Apache, mostrará aviso o error de conexión HTTPS; comenta o elimina la regla después para seguir trabajando en `http://localhost`).

> **[INSERTAR CAPTURA 4.2]:** *Navegador mostrando el intento o redirección hacia `https://` al solicitar la versión `http://`.*

### 4.3. Evitar *Hotlinking* de imágenes desde sitios externos

```apache
RewriteCond %{HTTP_REFERER} !^$
RewriteCond %{HTTP_REFERER} !^http://(www\.)?ejemplo\.com/ [NC]
RewriteRule \.(gif|jpe?g|png)$ - [F,NC,L]
```

- Bloquea (`[F]` - *Forbidden 403*) la carga directa de imágenes `.gif`, `.jpg`, `.jpeg` y `.png` si la petición proviene de una web externa distinta a nuestro dominio.

**Cómo probarlo en el navegador:**
1. Crea un archivo de imagen de prueba en `/var/www/html/prueba.png`, valida la configuración con `sudo apache2ctl configtest` y recarga con `sudo systemctl reload apache2`.
2. Prepara una página HTML local (por ejemplo `externo.html` servida o abierta con un `Referer` distinto a `ejemplo.com`, o una pequeña página en otro puerto/host local) que incluya `<img src="http://localhost/prueba.png">`, ábrela en el navegador y revisa en `F12` -> **Red (Network)** el código `403 Forbidden` en la petición a `prueba.png`.

> **[INSERTAR CAPTURA 4.3]:** *Navegador (con la pestaña de Red o la vista de la página) mostrando el bloqueo `403 Forbidden` al cargar la imagen desde un origen externo.*

---

## Paso 5: Verificar la sintaxis, reiniciar Apache y comprobar en el navegador

Validamos que no haya errores de sintaxis en la configuración de Apache y recargamos el servicio:

```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
```

> **[INSERTAR CAPTURA 3]:** *Terminal mostrando `Syntax OK` tras ejecutar `sudo apache2ctl configtest`.*

Finalmente, abrimos el navegador web en nuestra máquina virtual Ubuntu y comprobamos los resultados:
1. Accedemos a `http://localhost/pagina1.html` y verificamos que se muestra el contenido de `pagina2.html` manteniendo `pagina1.html` en la URL.
2. Accedemos a `http://localhost/suma/5/3` y verificamos que `operacion.php` muestra `Resultado: 5 + 3 = 8`.

> **[INSERTAR CAPTURA 4]:** *Navegador mostrando la petición `http://localhost/pagina1.html` cargando el contenido de la Página 2.*

> **[INSERTAR CAPTURA 5]:** *Navegador mostrando la URL amigable `http://localhost/suma/5/3` ejecutando `operacion.php` correctamente.*
