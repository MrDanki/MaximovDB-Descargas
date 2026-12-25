<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imagenes/logo-oscuro.png">
    <img src="imagenes/logo-claro.png" alt="MaximovDB" width="370">
  </picture>
</p>
 
<p align="center"><b>Tus datos más simples y accesibles.</b><br>Aprender, usar y aplicar.</p>
 
<p align="center"><a href="https://github.com/MrDanki/MaximovDB-Descargas/releases/latest"><b>⬇ Descargar la última versión para Windows</b></a></p>
 
![El diagrama de MaximovDB con el ejemplo de las mascotas](imagenes/diagrama.png)
 
MaximovDB es un programa para Windows con el que creas tus propias bases de datos sin saber de informática: gastos, clientes, libros, mascotas o lo que quieras. Dibujas qué quieres guardar, lo rellenas como en una hoja de cálculo y el programa lo mantiene ordenado.
 
Sirve también para estudiar: haces los diagramas que piden en clase y practicas SQL con tus propias tablas.
 
## Índice
 
- [Qué es una base de datos](#qué-es-una-base-de-datos)
- [Descargar e instalar](#descargar-e-instalar)
- [Tu primera base de datos, paso a paso](#tu-primera-base-de-datos-paso-a-paso)
- [Tres formas de ver lo mismo](#tres-formas-de-ver-lo-mismo)
- [Para clase: el diagrama entidad-relación](#para-clase-el-diagrama-entidad-relación)
- [Los ejemplos](#los-ejemplos)
- [Ponerlo a tu gusto](#ponerlo-a-tu-gusto)
- [Traer y llevarte tus datos](#traer-y-llevarte-tus-datos)
- [Copias de seguridad y contraseña](#copias-de-seguridad-y-contraseña)
- [Para quien programa](#para-quien-programa)
- [Preguntas frecuentes](#preguntas-frecuentes)
 
## Qué es una base de datos
 
Un sitio ordenado para guardar información. Cada una es un archivo de tu ordenador, y dentro tiene tablas.
 
| Palabra | Qué es |
|---|---|
| **Tabla** | Como una hoja de cálculo sobre una sola cosa: personas, mascotas, gastos… |
| **Fila** | Una de esas cosas, por ejemplo tu gata Luna. |
| **Columna** | Un dato de cada una: el nombre, la especie, la fecha de nacimiento… |
| **Enlace** | Une dos tablas, por ejemplo cada mascota con su dueño. |
 
**¿Y por qué no una hoja de cálculo?** Imagina que Ana tiene dos mascotas. En una hoja escribirías el teléfono de Ana dos veces y, si lo cambia, tendrías que corregirlo en las dos. Aquí Ana está apuntada una sola vez, y cada mascota dice de quién es. Cada persona puede tener varias mascotas, una mascota solo tiene una persona.
 
## Descargar e instalar
 
Se tarda un par de minutos. No hace falta instalar nada más, ni crear ninguna cuenta, ni saber de ordenadores.
 
**Qué necesitas:** un ordenador con Windows 10 u 11 de 64 bits, que son casi todos los de ahora. En Mac, Linux o el móvil no funciona.
 
### 1. Baja el archivo
 
1. Entra en la **[última versión](https://github.com/MrDanki/MaximovDB-Descargas/releases/latest)**.
2. Baja hasta donde pone «Assets». Si la lista está cerrada, pulsa esa palabra para abrirla.
3. Pulsa el archivo que empieza por **`MaximovDB-Setup`** y acaba en **`.exe`**. Ocupa unos 20 MB y se guarda en tu carpeta Descargas.
 
En esa lista hay más archivos, pero no te hacen falta:
 
| Archivo | Qué es | ¿Lo bajo? |
|---|---|---|
| `MaximovDB-Setup-….exe` | El instalador | **Sí, solo este** |
| `MaximovDB-Setup-….exe.sha256` | Una huella para comprobar que el instalador llegó entero | No |
| `Source code (zip)` y `(tar.gz)` | Los pone GitHub solo. Ahí no está el programa | No |
 
### 2. Ábrelo, aunque Windows avise
 
Haz doble clic en el archivo. Es normal que salga una ventana azul que dice que Windows protegió tu PC:
 
1. Pulsa **«Más información»**.
2. Pulsa **«Ejecutar de todas formas»**.
 
Sale porque el instalador no lleva una firma digital, que es de pago. No quiere decir que haya encontrado un virus. Tu navegador también puede avisar al bajarlo: elige conservar el archivo. Eso sí, descárgalo siempre desde esta página.
 
### 3. Sigue los pasos
 
El instalador está en español. Si no quieres cambiar nada, basta con ir pulsando «Siguiente».
 
1. **Para quién:** elige «Instalar para mí solamente». No pide permisos de administrador. La otra opción lo instala para todas las personas que usan ese ordenador, y sí los pide.
2. **La carpeta del programa:** deja la que viene.
3. **Acceso directo en el escritorio:** déjalo marcado para tener el icono a mano.
4. Pulsa «Instalar» y, al terminar, «Finalizar». MaximovDB se abre solo.
 
Después lo tienes en el escritorio y en el menú Inicio, con el nombre MaximovDB y el número de versión.
 
### Dónde queda cada cosa
 
| Qué | Dónde |
|---|---|
| **Tus bases de datos**, tus ajustes y las copias de seguridad | `C:\Users\tu_usuario\Documents\MaximovDB` |
| **El programa** | `C:\Users\tu_usuario\AppData\Local\Programs\MaximovDB` |
 
Van en sitios distintos a propósito: así puedes cambiar o quitar el programa sin tocar tus datos. Al crear una base de datos puedes elegir otra carpeta. Si no encuentras la tuya, ábrela en el programa y pulsa «Abrir carpeta», arriba.
 
### Actualizar
 
Al abrirse, el programa mira si hay una versión nueva. Cuando la hay, la flecha de abajo a la izquierda se pone verde:
 
1. Pulsa la flecha. Verás qué trae la versión nueva.
2. Pulsa «Actualizar ahora». El programa la descarga, se cierra, se instala y se vuelve a abrir.
 
**Tus bases de datos no se tocan.** Si no quieres que busque versiones nuevas, se quita en los ajustes, el icono que hay al lado de la flecha.
 
¿Tienes la 1.3.0 o una anterior? Baja el instalador de esta página y ábrelo, sin quitar antes la que tienes. Solo hace falta una vez: a partir de ahí se actualiza desde el programa.
 
### Desinstalar
 
En Windows, abre Configuración, entra en Aplicaciones, busca MaximovDB y pulsa «Desinstalar».
 
Se quita el programa, pero **tus bases de datos se quedan** en Documentos. Si lo vuelves a instalar, ahí siguen. Para borrarlas también, elimina a mano la carpeta MaximovDB de Documentos. Con ella se van las copias de seguridad, así que mira antes si quieres guardar algo.
 
## Tu primera base de datos, paso a paso
 
Al abrir el programa ves esta pantalla. Si quieres curiosear antes de crear nada, a la izquierda hay un ejemplo ya hecho. Cámbialo sin miedo: siempre se puede dejar como al principio.
 
![La pantalla de inicio](imagenes/inicio.png)
 
### 1. Crea la base de datos
 
Pulsa «Crear base de datos» y ponle nombre. Puedes empezar desde cero o partir de un ejemplo, con las tablas vacías o con datos de muestra.
 
<p align="center"><img src="imagenes/crear-base-de-datos.png" alt="La ventana de crear una base de datos, con los ejemplos" width="560"></p>
 
Si dices para qué la vas a usar, el programa te explica las cosas con las palabras de clase o con las de todos los días.
 
### 2. Crea tus tablas
 
Pulsa «Crear tabla» y escribe qué vas a guardar. Se abre con una sola columna:
 
- **Arriba, en azul,** el nombre de cada columna: qué es ese dato. El «+» de la derecha añade otra y la ✕ la quita.
- **Debajo del nombre,** su tipo: texto, número, fecha… Si lo dejas en «Automático», sale solo de lo que escribes. Marca «Obligatoria» si ese dato no puede faltar.
- **Más abajo, tus datos,** una fila para cada cosa. El «+» largo añade filas. También puedes rellenarlos después.
 
<p align="center"><img src="imagenes/crear-tabla.png" alt="La ventana de crear una tabla, con dos mascotas" width="760"></p>
 
### 3. Enlázalas
 
En «Diagrama», arrastra una columna hasta la otra tabla. Sale una línea que las une: en un lado pone 1 y en el otro N, que significa «varias». El programa no te deja poner una persona que no existe.
 
### 4. Rellénalas
 
Pulsa el «+» que hay al lado de la tabla, en la lista de la izquierda o en el diagrama, y rellena el formulario. Lo que está enlazado se elige de una lista, sin escribirlo cada vez.
 
<p align="center"><img src="imagenes/entrada.png" alt="El formulario para añadir un gasto" width="560"></p>
 
No hay que acordarse de guardar: cada cambio se guarda solo.
 
## Tres formas de ver lo mismo
 
Arriba hay tres pestañas. Son los mismos datos, así que lo que cambias en una se ve en las otras.
 
### Diagrama
 
El plano de tu base de datos, como el de la primera foto. Cada tabla es una caja y cada línea dice qué va con qué. Mueves las tablas con el ratón, acercas con la rueda y les cambias el icono y el color. Con «Ordenar» se colocan solas.
 
### Hoja
 
Se usa como una hoja de cálculo: pulsas una celda y escribes. Puedes copiar y pegar con una hoja de cálculo, ordenar por cualquier columna y deshacer con Ctrl+Z, aunque ya esté guardado.
 
![La pestaña Hoja con los gastos del ejemplo](imagenes/hoja.png)
 
### SQL
 
SQL es el lenguaje que se usa para preguntar a las bases de datos. No lo necesitas para usar MaximovDB, pero si lo estudias o te pica la curiosidad, aquí lo pruebas con tus propios datos. En la foto, cuánto ha gastado cada uno:
 
![La pestaña SQL, con una consulta y su resultado](imagenes/sql.png)
 
## Para clase: el diagrama entidad-relación
 
Es el dibujo de los rectángulos, los óvalos y los rombos. MaximovDB te lo enseña con un clic a partir de tus tablas, y si lo cambias, las tablas cambian con él.
 
![El diagrama entidad-relación del ejemplo de las mascotas](imagenes/entidad-relacion.png)
 
- **Rectángulo:** una entidad, una clase de cosa. Personas, mascotas.
- **Óvalo:** un atributo, un dato suyo. La clave principal va subrayada.
- **Rombo:** una relación, lo que une a las dos.
 
¿No sabes si es 1:N o N:M? Contesta a dos preguntas y el programa te lo dice, con un ejemplo de tus propios datos:
 
<p align="center"><img src="imagenes/preguntas.png" alt="Las dos preguntas para saber qué relación es" width="560"></p>
 
Los dos diagramas se guardan en PDF, para imprimir o entregar, o en PNG, como una imagen.
 
## Los ejemplos
 
Vienen siete, con sus tablas ya enlazadas. Puedes mirarlos o empezar desde uno.
 
| Ejemplo | Qué guarda |
|---|---|
| **Gastos Hogar** | Los gastos de casa, quién los paga y de qué tipo son. |
| **Usuarios** | Personas con su correo y su rol. |
| **Clientes y facturas** | Clientes, sus facturas y qué se cobra en cada una. |
| **Biblioteca** | Libros, autores y a quién se los has dejado. |
| **Mis juegos** | Videojuegos, horas, nota y si los has terminado. |
| **Mascotas** | Personas, mascotas y a qué veterinarios van. |
| **Notas de clase** | Alumnos, asignaturas y las notas de cada examen. |
 
## Ponerlo a tu gusto
 
Cada base de datos lleva su icono en 3D, y cada tabla, uno plano y uno de 16 colores. En «Personalización», a la izquierda, están todos, en dos pestañas: «Bases de Datos» y «Tablas». Ahí eliges cuáles se quedan, subes los tuyos, haces iconos con letras y juntas los que quieras en tus propios paquetes.
 
![La pantalla Personalización, con los iconos 3D por grupos](imagenes/personalizacion.png)
 
Para cambiar el de una tabla, pulsa su icono. El dibujo y el color se eligen en la misma ventana:
 
<p align="center"><img src="imagenes/icono-y-color.png" alt="Elegir el icono y el color de una tabla" width="700"></p>
 
## Traer y llevarte tus datos
 
| | Una tabla | La base de datos entera |
|---|---|---|
| **Traer** | Hojas de cálculo (`.xlsx`), CSV y JSON | SQLite y archivos `.sql` de MySQL o phpMyAdmin |
| **Llevarte** | CSV (se abre con cualquier hoja de cálculo), JSON y PDF | SQLite |
 
Tus datos son tuyos: puedes sacarlos cuando quieras y usarlos en otro programa.
 
## Copias de seguridad y contraseña
 
- **Copias automáticas.** Se hacen al abrir, al cerrar, cada 10 minutos si hay cambios y antes de borrar una tabla o una columna. Para volver a una, pulsa los tres puntos de la base de datos y elige «Copias de seguridad…».
- **Guarda alguna fuera del ordenador.** Las copias están en el mismo disco. Por si se estropea, copia de vez en cuando tus archivos `.mxdb` a un USB o a la nube.
- **Tablas con contraseña.** En los tres puntos, «Encriptado…» protege las tablas que elijas.
 
> [!WARNING]
> MaximovDB no guarda la contraseña. Si la pierdes, nadie puede recuperar esas tablas, ni siquiera quien hizo el programa. Apúntala en un sitio seguro.
 
## Para quien programa
 
Los programas hechos en Python 3.10 o posterior pueden usar una base de datos de MaximovDB, sin servidor. Pulsa «Conectar», elige la carpeta de tu programa y copia el código que te da. Los pasos están en la documentación del programa, en «Usarla en tus programas».
 
## Preguntas frecuentes
 
**¿Necesito internet?**
Solo para descargarlo y para buscar versiones nuevas. Lo demás funciona sin conexión.
 
**¿Dónde se guardan mis datos?**
En tu ordenador, en la carpeta MaximovDB, dentro de Documentos, si no eliges otra. Cada base de datos es un solo archivo que acaba en `.mxdb`.
 
**¿Cómo la paso a otro ordenador?**
Copia el archivo `.mxdb`, instala allí MaximovDB y pulsa «Abrir base de datos». Se ve igual, con sus colores y todo colocado.
 
**¿Qué pasa si borro algo sin querer?**
Ctrl+Z, en la pestaña «Hoja», deshace los cambios de las filas. Para volver más atrás están las copias de seguridad.
 
**¿Se pierden mis datos si actualizo o desinstalo el programa?**
No. Tus archivos se quedan donde están.
 
**¿Puede abrir el mismo archivo más de una persona a la vez?**
No. Cada archivo lo abre un solo programa a la vez. Guárdalo en tu ordenador, no en una carpeta de red.
 
**¿Dónde aprendo más?**
Dentro del programa, en el icono de la hoja, abajo a la izquierda. La documentación va paso a paso y con fotos.
 
---
 
<p align="center"><a href="https://github.com/MrDanki/MaximovDB-Descargas/releases/latest"><b>⬇ Descargar MaximovDB</b></a></p>
 
