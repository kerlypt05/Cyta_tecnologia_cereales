# Tecnología de Productos Derivados de Cereales y Bebidas Alcohólicas (6741) · Universidad de Burgos

Simuladores de apoyo a las clases del **Bloque II, alimentos derivados de cereales**, Grado en Ciencia y Tecnología de los Alimentos.

Prof. Kerly Palacios · Departamento de Biotecnología y Ciencia de los Alimentos

**Acceso:** las páginas piden una clave común, que se publica en UBUVirtual. La puerta de esta asignatura es **verde**, para distinguirla de los espacios de Panificación y Pastelería (9057), que son rojo y azul.

| Recurso | Tema | Carpeta |
|---|---|---|
| Banco de ensayos reológicos de harinas: alveógrafo de Chopin, índice de caída, farinógrafo y extensógrafo | Tema 1 · Panificación | `banco-ensayos/` |

## Organización

- Cada recurso tiene su carpeta, con una página de acceso (`index.html`) y el simulador (`simulador.html`).
- `assets/logo_ubu.png`: logo de la Universidad de Burgos que muestran las páginas.
- Las páginas están **cifradas** (AES-256-GCM con clave derivada por PBKDF2-SHA256, 600 000 iteraciones). Sin la clave no se puede leer el contenido ni en la web ni en este repositorio: lo que se publica es solo la puerta de acceso y un bloque cifrado.
- Las fuentes en claro **no** están en el repositorio. Se conservan aparte y `.gitignore` impide subirlas por descuido.
- `herramientas/cifrar_paginas.py` cifra las páginas y se usa también para cambiar la clave de curso.

En este repositorio solo se publica material para estudiantes.

## Versiones

| Recurso | Versión | Fecha | Contenido |
|---|---|---|---|
| Banco de ensayos reológicos de harinas | 5.0 | diciembre de 2026 | Escenas 3D y animaciones nuevas (30 pasos), tres casos por ensayo (rango inferior, dentro y fuera del rango), curvas recalculadas a partir de sus parámetros, lectura conjunta y fichas de proteína, gluten húmedo, Zeleny y Mixolab |
| Banco de ensayos reológicos de harinas | 4.0 | noviembre de 2026 | Cuatro módulos: alveógrafo de Chopin, índice de caída, farinógrafo Brabender y extensógrafo Brabender, con casos docentes y gráficas comparativas |

## Mantenimiento

Las páginas se generan y se cifran a partir de una carpeta de fuentes en claro que **no** está en este repositorio.

- **Cifrar o cambiar la clave:**
  ```
  python3 herramientas/cifrar_paginas.py --fuentes CARPETA_FUENTES --salida . --clave "CLAVE" --tema verde
  ```
  y subir los `.html` cambiados. La clave no se guarda en ningún archivo: se escribe en ese comando.
- **Actualizar el simulador:** sustituir `banco-ensayos/simulador.html` en la carpeta de fuentes y volver a cifrar.
- **Cerrar sesión en un navegador:** añadir `?salir` al final de la dirección de cualquier página.

El parámetro `--tema` elige el color de la puerta: `rojo` y `azul` para los espacios de 9057, `verde` para esta asignatura. Cada asignatura guarda su clave por separado en el navegador, de modo que entrar en un espacio no abre el otro.

Requisito: Python 3 con `pip install cryptography`.

## Procedencia de los datos

Las condiciones de los ensayos siguen los métodos ISO y AACC de referencia. Los tres casos combinan valores publicados con otros construidos con fines docentes dentro de intervalos publicados. No se declara conformidad con las normas: el material es ilustrativo y docente.
