# Actividad #6: Expresiones Regulares (Regex)

En esta práctica se resuelven los supuestos propuestos sobre **Expresiones Regulares**, apoyándonos en las lecturas recomendadas del enunciado, completando los ejercicios interactivos en **RegexOne** (`http://regexone.com`) y documentando cada solución.

---

## Resumen teórico (Lecturas recomendadas)

Antes de resolver los supuestos, revisamos las referencias recomendadas en el enunciado:

- **RexEgg (`http://www.rexegg.com/regex-quickstart.html`):** Guía rápida de consulta sobre metacaracteres, clases de caracteres (`\d`, `\w`, `[0-9]`, `[a-zA-Z]`), cuantificadores (`+`, `*`, `?`, `{n}`), grupos de captura `(...)` y grupos sin captura `(?:...)`.
- **RegExr (`http://www.regexr.com/`):** Editor interactivo online para probar, visualizar coincidencias y depurar expresiones regulares al instante.
- **Expresiones Regulares en Unix (`http://iie.fing.edu.uy/~vagonbar/unixbas/expreg.htm`):** Referencia sobre la sintaxis y el uso de expresiones regulares en entornos Unix.

---

## Paso 1: Resolver los problemas planteados en RegexOne

Accedemos a **RegexOne** (`http://regexone.com`) y completamos las lecciones prácticas para familiarizarnos con la construcción de patrones y la validación sobre los casos de prueba de la web.

> **[INSERTAR CAPTURA 1]:** *Navegador mostrando los ejercicios completados en `http://regexone.com`.*

> **[INSERTAR CAPTURA 2]:** *Comprobación de patrones o pruebas en RegexOne / RegExr.*

---

## Paso 2: Directorios en `/www/` cuyo nombre consista en tres dígitos

Expresión regular:
```regex
"^/www/(.+/)?[0-9]{3}"
```

- `^/www/` indica que la ruta comienza por `/www/`.
- `(.+/)?` permite subdirectorios intermedios opcionales seguidos de `/`.
- `[0-9]{3}` exige tres dígitos numéricos consecutivos en el nombre del directorio.

---

## Paso 3: Ficheros `*.gif`, `*.jpeg`, `*.jpg`, `*.png`

Expresión regular:
```regex
".+\.(gif|jpe?g|png)$"
```

- `.+` exige al menos un carácter para el nombre del fichero.
- `\.` escapa el punto literal previo a la extensión.
- `(gif|jpe?g|png)$` valida cualquiera de las extensiones solicitadas al final de la cadena (`jpe?g` cubre tanto `jpg` como `jpeg`).

---

## Paso 4: Directiva para redireccionar todos los GIF a ficheros JPEG en otro servidor

Directiva:
```apache
RedirectMatch "(.+)\.gif$" "[http://other.example.com/$1.jpg](http://other.example.com/$1.jpg)"
```

- `(.+)` captura en `$1` la ruta y el nombre base del fichero antes de `.gif`.
- `\.gif$` coincide con los recursos acabados en `.gif`.
- Redirige a `http://other.example.com/` reutilizando `$1` y cambiando la extensión a `.jpg`.

---

## Paso 5: Ficheros cuyo nombre corresponda con números enteros y decimales

Expresión regular:
```regex
(\d+\.)?\d+
```

- `(\d+\.)?` permite una parte entera seguida de un punto decimal opcional.
- `\d+` exige uno o más dígitos (como entero o como parte decimal).

---

## Paso 6: Números de teléfono en el formato Americano (`123-123-1234`)

Expresión regular:
```regex
\b\d{3}-?\d{3}-?\d{4}\b
```

- `\b` marca los límites de palabra.
- `\d{3}`, `\d{3}` y `\d{4}` representan los bloques de 3, 3 y 4 dígitos con guiones opcionales (`-?`).

---

## Paso 7: Palabras

Expresión regular:
```regex
[a-zA-Z]+
```

- Coincide con secuencias de una o más letras del alfabeto (mayúsculas o minúsculas).

---

## Paso 8: Códigos hexadecimales de color de 24 o 32 bits

Expresión regular:
```regex
(#|0x)?(?:[0-9A-F]{2}){3,4}
```

- `(#|0x)?` permite un prefijo opcional `#` o `0x`.
- `(?:[0-9A-F]{2}){3,4}` agrupa pares de dígitos hexadecimales (8 bits cada par) repetidos de 3 a 4 veces (24 o 32 bits).

---

## Paso 9: Palabras de 4 letras

Expresión regular:
```regex
\b\w{4}\b
```

- `\b` delimita el inicio y el fin de la palabra.
- `\w{4}` exige exactamente 4 caracteres de palabra.

---

## Paso 10: Números enteros (sin signo y con signo)

### 10.1. Número entero sin signo
```regex
\b\d+\b
```

### 10.2. Número entero con signo
```regex
[-+]?\d+
```

---

## Paso 11: Números reales y números reales con exponente

### 11.1. Números reales
```regex
[-+]?([0-9]*\.[0-9]+|[0-9]+)
```

### 11.2. Números reales con exponente
```regex
[-+]?[0-9]*\.?[0-9]+([eE][-+]?[0-9]+)?
```

---

## Paso 12: Email y números del 0 a 255

### 12.1. Email
```regex
\b[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}\b
```

### 12.2. Números del 0 a 255
```regex
^([01][0-9][0-9]|2[0-4][0-9]|25[0-5])$
```

- `[01][0-9][0-9]` cubre del `000` al `199`.
- `2[0-4][0-9]` cubre del `200` al `249`.
- `25[0-5]` cubre del `250` al `255`.

> **[INSERTAR CAPTURA 3]:** *Captura final de los ejercicios completados / comprobación en RegexOne.*
```
