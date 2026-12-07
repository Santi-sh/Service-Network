# Actividad #6: Expresiones Regulares (Regex) en Ubuntu

En esta práctica se resuelven los supuestos propuestos sobre **Expresiones Regulares**, apoyándonos en las lecturas recomendadas del enunciado, completando los ejercicios interactivos de **RegexOne** y validando cada patrón en nuestra máquina virtual **Ubuntu** mediante las utilidades de línea de comandos `grep` y `sed`.

---

## Resumen teórico (Lecturas recomendadas)

Antes de pasar a la resolución de los supuestos, revisamos los conceptos fundamentales a partir de la documentación recomendada en el enunciado:

- **RexEgg (`http://www.rexegg.com/regex-quickstart.html`):** Guía rápida de referencia sobre metacaracteres, clases de caracteres (`\d`, `\w`, `[0-9]`, `[a-zA-Z]`), cuantificadores (`+`, `*`, `?`, `{n}`), grupos de captura `(...)` y no captura `(?:...)`.
- **RegExr (`http://www.regexr.com/`):** Herramienta web interactiva utilizada para construir, probar y depurar cada expresión regular en tiempo real antes de llevarla a la consola.
- **Expresiones Regulares en Unix (`http://iie.fing.edu.uy/~vagonbar/unixbas/expreg.htm`):** Documentación sobre el uso de expresiones regulares en entornos Unix/Linux y herramientas de línea de comandos.

---

## Paso 1: Resolver los problemas interactivos en RegexOne

Accedemos a la plataforma **RegexOne** (`http://regexone.com`) y completamos las lecciones prácticas para afianzar la construcción de patrones sobre cadenas de texto reales.

> **[INSERTAR CAPTURA 1]:** *Navegador mostrando los ejercicios completados en la web de `http://regexone.com`.*

---

## Paso 2: Preparar el entorno de pruebas en Ubuntu

Abrimos una terminal en nuestra máquina virtual Ubuntu y creamos un directorio de trabajo para probar y comprobar cada expresión regular en consola.

```bash
mkdir -p ~/practica_regex
cd ~/practica_regex
```

> **[INSERTAR CAPTURA 2]:** *Terminal mostrando la creación del directorio `~/practica_regex` y el acceso al mismo.*

---

## Paso 3: Directorios en `/www/` cuyo nombre consista en tres dígitos

Expresión regular:
```regex
^/www/(.+/)?[0-9]{3}
```

- `^/www/` indica que la ruta comienza por `/www/`.
- `(.+/)?` permite subdirectorios intermedios opcionales terminados en `/`.
- `[0-9]{3}` exige tres dígitos numéricos consecutivos en el nombre del directorio.

Comprobación en Ubuntu:
```bash
printf "/www/123\n/www/sub/456\n/www/12\n/www/abc\n" | grep -E '^/www/(.+/)?[0-9]{3}'
```

---

## Paso 4: Ficheros `*.gif`, `*.jpeg`, `*.jpg`, `*.png`

Expresión regular:
```regex
.+\.(gif|jpe?g|png)$
```

- `.+` exige al menos un carácter para el nombre del fichero.
- `\.` escapa el punto literal anterior a la extensión.
- `(gif|jpe?g|png)$` coincide con cualquiera de las extensiones indicadas al final de la cadena (`jpe?g` acepta tanto `jpg` como `jpeg`).

Comprobación en Ubuntu:
```bash
printf "foto.jpg\nimagen.jpeg\nanimacion.gif\nicono.png\ndocumento.pdf\n" | grep -E '.+\.(gif|jpe?g|png)$'
```

---

## Paso 5: Directiva para redireccionar todos los GIF a ficheros JPEG en otro servidor

Directiva para **Apache HTTP Server** (`RedirectMatch`):
```apache
RedirectMatch "(.+)\.gif$" "[http://other.example.com/$1.jpg](http://other.example.com/$1.jpg)"
```

- `(.+)` captura en `$1` la ruta y el nombre del fichero antes de `.gif`.
- `\.gif$` filtra las peticiones terminadas en `.gif`.
- En el destino se redirige a `http://other.example.com/` manteniendo `$1` y cambiando la extensión a `.jpg`.

Simulación y comprobación de la sustitución en Ubuntu mediante `sed -E`:
```bash
printf "/imagenes/banner.gif\n/logo.gif\n/foto.png\n" | sed -E 's|(.+)\.gif$|[http://other.example.com/](http://other.example.com/)\1.jpg|'
```

> **[INSERTAR CAPTURA 3]:** *Terminal mostrando la ejecución y salida de los comandos de prueba de los Pasos 3, 4 y 5.*

---

## Paso 6: Ficheros cuyo nombre corresponda con números enteros y decimales

Expresión regular:
```regex
(\d+\.)?\d+
```

- `(\d+\.)?` permite una parte entera seguida de un punto decimal opcional.
- `\d+` exige uno o más dígitos (como número entero o como parte decimal).

Comprobación en Ubuntu (`grep -P` para soportar `\d`):
```bash
printf "123\n45.67\n0.99\nprueba\n" | grep -P '(\d+\.)?\d+'
```

---

## Paso 7: Números de teléfono en el formato Americano (`123-123-1234`)

Expresión regular:
```regex
\b\d{3}-?\d{3}-?\d{4}\b
```

- `\b` marca los límites de palabra.
- `\d{3}`, `\d{3}` y `\d{4}` representan los bloques de 3, 3 y 4 dígitos, con guiones opcionales (`-?`).

Comprobación en Ubuntu:
```bash
printf "123-123-1234\n555-867-5309\n1231231234\n12-34\n" | grep -P '\b\d{3}-?\d{3}-?\d{4}\b'
```

---

## Paso 8: Palabras

Expresión regular:
```regex
[a-zA-Z]+
```

- Coincide con secuencias de una o más letras del alfabeto inglés (mayúsculas o minúsculas).

Comprobación en Ubuntu:
```bash
printf "Redes\nUbuntu\n1234\nHola_Mundo\n" | grep -E '[a-zA-Z]+'
```

> **[INSERTAR CAPTURA 4]:** *Terminal mostrando la validación en consola de los Pasos 6, 7 y 8.*

---

## Paso 9: Códigos hexadecimales de color de 24 o 32 bits

Expresión regular:
```regex
(#|0x)?(?:[0-9A-F]{2}){3,4}
```

- `(#|0x)?` permite un prefijo opcional `#` o `0x`.
- `(?:[0-9A-F]{2}){3,4}` agrupa pares de dígitos hexadecimales (1 byte = 8 bits cada par), repitiéndose entre 3 veces (24 bits) y 4 veces (32 bits).

Comprobación en Ubuntu:
```bash
printf "FF5733\n#00FF00\n0x1A2B3C4D\n#12\n" | grep -P '(#|0x)?(?:[0-9A-F]{2}){3,4}'
```

---

## Paso 10: Palabras de 4 letras

Expresión regular:
```regex
\b\w{4}\b
```

- `\b` delimita el inicio y el fin de la palabra.
- `\w{4}` exige exactamente 4 caracteres de palabra.

Comprobación en Ubuntu:
```bash
printf "hola\nred\nredes\nping\nhost\n" | grep -P '\b\w{4}\b'
```

---

## Paso 11: Números enteros (sin signo y con signo)

### 11.1. Número entero sin signo
Expresión regular:
```regex
\b\d+\b
```

Comprobación en Ubuntu:
```bash
printf "0\n255\n1024\n-10\n" | grep -P '\b\d+\b'
```

### 11.2. Número entero con signo
Expresión regular:
```regex
[-+]?\d+
```

Comprobación en Ubuntu:
```bash
printf "+42\n-100\n0\n25\n" | grep -P '[-+]?\d+'
```

---

## Paso 12: Números reales y números reales con exponente

### 12.1. Números reales
Expresión regular:
```regex
[-+]?([0-9]*\.[0-9]+|[0-9]+)
```

Comprobación en Ubuntu:
```bash
printf "42\n-3.14\n.5\n+10.25\nabc\n" | grep -E '[-+]?([0-9]*\.[0-9]+|[0-9]+)'
```

### 12.2. Números reales con exponente
Expresión regular:
```regex
[-+]?[0-9]*\.?[0-9]+([eE][-+]?[0-9]+)?
```

Comprobación en Ubuntu:
```bash
printf "1.5e-10\n2E+4\n3.14\n-7\n" | grep -E '[-+]?[0-9]*\.?[0-9]+([eE][-+]?[0-9]+)?'
```

> **[INSERTAR CAPTURA 5]:** *Terminal mostrando la salida de las pruebas de los Pasos 9, 10, 11 y 12.*

---

## Paso 13: Email y números del 0 a 255

### 13.1. Email
Expresión regular:
```regex
\b[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}\b
```

Comprobación en Ubuntu:
```bash
printf "alumno@ejemplo.com\nusuario.redes_26@dominio.es\ncorreo-invalido@\n" | grep -P '\b[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}\b'
```

### 13.2. Números del 0 a 255
Expresión regular:
```regex
^([01][0-9][0-9]|2[0-4][0-9]|25[0-5])$
```

- `[01][0-9][0-9]` cubre de `000` a `199`.
- `2[0-4][0-9]` cubre de `200` a `249`.
- `25[0-5]` cubre de `250` a `255`.

Comprobación en Ubuntu:
```bash
printf "000\n128\n199\n249\n255\n256\n300\n" | grep -E '^([01][0-9][0-9]|2[0-4][0-9]|25[0-5])$'
```

> **[INSERTAR CAPTURA 6]:** *Terminal mostrando la comprobación de Email y números del 0 a 255 en Ubuntu.*
