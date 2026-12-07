# Actividad #5: Directiva Directory

## 1. Creación de los directorios `dir1` y `dir2`

Creamos ambos directorios dentro de la raíz web de Apache (`/var/www/html`) y un archivo `index.html` de prueba en cada uno:

```bash
sudo mkdir -p /var/www/html/dir1 /var/www/html/dir2
echo "Directorio 1" | sudo tee /var/www/html/dir1/index.html
echo "Directorio 2" | sudo tee /var/www/html/dir2/index.html
```
<img width="1045" height="147" alt="imagen" src="https://github.com/user-attachments/assets/d370614d-e32f-4414-a6ac-33d1ce911b1c" />

<img width="896" height="265" alt="imagen" src="https://github.com/user-attachments/assets/bc8781d5-5dea-49b5-9679-d89c2179a513" />

---

## 2. Diferencia entre bloques de ejemplo y equivalencia con `Require`

### Bloque 1: `Order Deny,Allow`

```apache
<Directory /var/www/example1>
    Order Deny,Allow
    Deny from All
    Allow from 192.168.1.100
</Directory>
```

* **Explicación:** Al evaluarse primero `Deny` y después `Allow` (prevaleciendo la última regla que coincida), **niega el acceso a todos excepto a la IP `192.168.1.100`**.
* **Equivalencia en Apache 2.4:**

```apache
<Directory /var/www/example1>
    Require ip 192.168.1.100
</Directory>
```

### Bloque 2: `Order Allow,Deny`

```apache
<Directory /var/www/example1>
    Order Allow,Deny
    Deny from All
    Allow from 192.168.1.100
</Directory>
```

* **Explicación:** Se evalúan primero las reglas `Allow` y luego las `Deny` (el acceso está denegado por defecto y `Deny` siempre tiene prioridad). Al existir `Deny from All`, **niega el acceso a todos**.
* **Equivalencia en Apache 2.4:**

```apache
<Directory /var/www/example1>
    Require all denied
</Directory>
```

---

## 3. Reglas individuales de acceso para `dir1`

Todas estas directivas se aplican dentro de `<Directory /var/www/html/dir1>` en el archivo `/etc/apache2/sites-available/000-default.conf`, recargando el servicio con `sudo systemctl reload apache2` tras cada modificación.

### 3.1. Permitir acceso desde `10.3.0.100`

* **Apache 2.2 (obsoleto):** `Allow from 10.3.0.100`
* **Apache 2.4 (actual):** `Require ip 10.3.0.100`

Configuración en `/etc/apache2/sites-available/000-default.conf`:
```apache
<Directory /var/www/html/dir1>
    Require ip 10.3.0.100
</Directory>
```

Comandos ejecutados en terminal para editar, recargar y comprobar el acceso:
```bash
sudo nano /etc/apache2/sites-available/000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
curl -i http://localhost/dir1/
```

<img width="836" height="586" alt="imagen" src="https://github.com/user-attachments/assets/f285d193-770f-45fb-b3d2-3105685c576d" />

<img width="933" height="317" alt="imagen" src="https://github.com/user-attachments/assets/89df214d-b831-49de-835d-aa5d1847f220" />

### 3.2. Permitir acceso desde `"marisma.intranet"`

* **Apache 2.2 (obsoleto):** `Allow from marisma.intranet`
* **Apache 2.4 (actual):** `Require host marisma.intranet`

Configuración en `/etc/apache2/sites-available/000-default.conf`:
```apache
<Directory /var/www/html/dir1>
    Require host marisma.intranet
</Directory>
```

Comandos ejecutados en terminal para aplicar y comprobar el cambio:
```bash
sudo nano /etc/apache2/sites-available/000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
curl -i http://localhost/dir1/
```

<img width="487" height="109" alt="imagen" src="https://github.com/user-attachments/assets/a9239108-d766-4078-90bd-e950054e79f0" />


### 3.3. Permitir acceso desde cualquier subdominio de `"marisma.intranet"`

* **Apache 2.2 (obsoleto):** `Allow from .marisma.intranet`
* **Apache 2.4 (actual):** `Require host .marisma.intranet`

Configuración en `/etc/apache2/sites-available/000-default.conf`:
```apache
<Directory /var/www/html/dir1>
    Require host .marisma.intranet
</Directory>
```

Comandos ejecutados en terminal para aplicar la directiva y recargar Apache:
```bash
sudo nano /etc/apache2/sites-available/000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```
<img width="396" height="100" alt="imagen" src="https://github.com/user-attachments/assets/8f352e04-7997-4c0b-bcda-b00bdb4d8e19" />


### 3.4. Permitir acceso desde `"10.3.0.100"` con máscara `"255.255.0.0"`

* **Apache 2.2 (obsoleto):** `Allow from 10.3.0.100/255.255.0.0`
* **Apache 2.4 (actual):** `Require ip 10.3.0.100/255.255.0.0`

Configuración en `/etc/apache2/sites-available/000-default.conf`:
```apache
<Directory /var/www/html/dir1>
    Require ip 10.3.0.100/255.255.0.0
</Directory>
```

Comandos ejecutados en terminal para validar la sintaxis y recargar el servicio:
```bash
sudo nano /etc/apache2/sites-available/000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

<img width="435" height="86" alt="imagen" src="https://github.com/user-attachments/assets/a682552a-3fee-4abf-a2cd-391d847fa4af" />

<img width="1043" height="100" alt="imagen" src="https://github.com/user-attachments/assets/9d0351ab-ae96-46c8-9172-549a1562c701" />


---

## 4. Modificación final de acceso para `dir1`

* **Requisito:** Permitir acceso a `"marisma.intranet"` y denegarlo desde `"10.3.0.101"`.
* **Configuración en Apache 2.4:**

```apache
<Directory /var/www/html/dir1>
    <RequireAll>
        Require host marisma.intranet
        Require not ip 10.3.0.101
    </RequireAll>
</Directory>
```

Comandos ejecutados en terminal para aplicar y comprobar la regla en `dir1`:

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
curl -i http://localhost/dir1/
sudo tail -n 5 /var/log/apache2/error.log
```

![Captura 6 - Configuración RequireAll en dir1](capturas/06-dir1-config-final.png)
> *Bloque `<RequireAll>` editado en `/etc/apache2/sites-available/000-default.conf`.*

![Captura 7 - Prueba de acceso en dir1](capturas/07-dir1-prueba-final.png)
> *Comprobación del funcionamiento de la restricción desde navegador o terminal.*

---

## 5. Modificación final de acceso para `dir2`

* **Requisito:** Permitir acceso a `"10.3.0.100/8"` y denegarlo a `"marisma.intranet"`.
* **Configuración en Apache 2.4:**

```apache
<Directory /var/www/html/dir2>
    <RequireAll>
        Require ip 10.3.0.100/8
        Require not host marisma.intranet
    </RequireAll>
</Directory>
```

Comandos ejecutados en terminal para aplicar y comprobar la regla en `dir2`:

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
curl -i http://localhost/dir2/
sudo tail -n 5 /var/log/apache2/error.log
```

![Captura 8 - Configuración RequireAll en dir2](capturas/08-dir2-config-final.png)
> *Bloque `<RequireAll>` configurado para `/var/www/html/dir2`.*

![Captura 9 - Prueba de acceso en dir2](capturas/09-dir2-prueba-final.png)
> *Verificación final de acceso a `dir2` desde la máquina virtual Ubuntu.*
