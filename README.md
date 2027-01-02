<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imagenes/logo-oscuro.png">
    <img src="imagenes/logo-claro.png" alt="MaximovDB" width="370">
  </picture>
</p>

<p align="center"><b>Tus datos más simples y accesibles.</b></p>
<p align="center"><b>Web oficial y editor online: <a href="https://maximovdb.com">maximovdb.com</a></b></p>
<p align="center"><a href="https://github.com/MrDanki/MaximovDB-Descargas/releases/latest"><b>⬇ Descargar la última versión para Windows</b></a></p>

![El diagrama de MaximovDB con el ejemplo de una clínica de estética](imagenes/diagrama.png)

**Diseñado para novatos.** MaximovDB es un programa para Windows con el que creas tus propias bases de datos, aunque nunca hayas hecho una: gastos, clientes, libros, mascotas o lo que quieras. Así se usa:

- Dibujas tus tablas en un diagrama y ves cómo se enlazan. Trae ejemplos ya hechos para mirar y tocar sin miedo.
- Escribes tus datos como en una hoja de cálculo y les haces preguntas, sin escribir código.
- Pulsas «▶ Ejecutar» y tus tablas se abren como un programa hecho para ti.

## Índice

- [Qué es una base de datos](#qué-es-una-base-de-datos)
- [Descargar e instalar](#descargar-e-instalar)
- [Tu primera base de datos, paso a paso](#tu-primera-base-de-datos-paso-a-paso)
- [Úsala como un programa: «Ejecutar»](#úsala-como-un-programa-ejecutar)
- [Cuatro formas de ver lo mismo](#cuatro-formas-de-ver-lo-mismo)
- [Tus datos en un dibujo: el diagrama entidad-relación](#tus-datos-en-un-dibujo-el-diagrama-entidad-relación)
- [Los ejemplos](#los-ejemplos)
- [Ponerlo a tu gusto](#ponerlo-a-tu-gusto)
- [Traer y llevarte tus datos](#traer-y-llevarte-tus-datos)
- [Conectar a un servidor](#conectar-a-un-servidor)
- [Copias de seguridad y contraseña](#copias-de-seguridad-y-contraseña)
- [Para quien programa](#para-quien-programa)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Licencia](#licencia)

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

El instalador está en español. Si no quieres cambiar nada, basta con aceptar la licencia e ir pulsando «Siguiente».

1. **Para quién:** elige «Instalar para mí solamente». No pide permisos de administrador. La otra opción lo instala para todas las personas que usan ese ordenador, y sí los pide.
2. **La licencia:** léela y marca que la aceptas para poder seguir.
3. **La carpeta del programa:** deja la que viene.
4. **Acceso directo en el escritorio:** déjalo marcado para tener el icono a mano.
5. Pulsa «Instalar» y, al terminar, «Finalizar». MaximovDB se abre solo.

Después lo tienes en el escritorio y en el menú Inicio, con el nombre MaximovDB y el número de versión.

### Dónde queda cada cosa

| Qué | Dónde |
|---|---|
| **Tus bases de datos**, tus ajustes y las copias de seguridad | `C:\Users\tu_usuario\Documents\MaximovDB` |
| **El programa** | `C:\Users\tu_usuario\AppData\Local\Programs\MaximovDB` |

Van en sitios distintos a propósito: así puedes cambiar o quitar el programa sin tocar tus datos. Al crear una base de datos puedes elegir otra carpeta. Si no encuentras la tuya, ábrela en el programa, pulsa el botón «⋯», arriba, y «Abrir la carpeta».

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

Pulsa «Crear base de datos» y ponle nombre. Puedes empezar desde cero o partir de un ejemplo pequeño, mediano o grande, con las tablas vacías o con datos de muestra.

<p align="center"><img src="imagenes/crear-base-de-datos.png" alt="La ventana de crear una base de datos, con los ejemplos" width="560"></p>

Si dices para qué la vas a usar, el programa adapta cómo te explica las cosas. Se puede dejar sin elegir.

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

### 5. Ejecútala

Pulsa «▶ Ejecutar», arriba, y úsala como un programa. Es lo que ves a continuación. Otro día no hace falta ni abrirla antes: la flecha «▶» que tiene al lado, en la barra de la izquierda, la ejecuta directamente.

## Úsala como un programa: «Ejecutar»

«▶ Ejecutar» abre tus datos en una ventana limpia, para el día a día: apuntar, buscar y corregir sin ver las tablas por dentro. No hay que preparar nada, sale solo de tus tablas.

![La ventana de Ejecutar: el menú, la lista de clientes y la ficha de Ana Ruiz con sus citas](imagenes/ejecutar.png)

- **A la izquierda, el menú** con tus tablas y cuántas cosas hay en cada una. El «+» añade otra.
- **En el centro, la lista.** El embudo de cada columna la ordena o la filtra, por ejemplo para ver solo las citas de diciembre.
- **A la derecha, la ficha** de lo que eliges, con todo lo que tiene enlazado. Aquí, Ana Ruiz y sus citas.
- **Arriba, «Buscar en todo»** mira en todas las tablas a la vez.

La lista se puede guardar en PDF, CSV o JSON tal como la ves, y cada ficha, en PDF.

## Cuatro formas de ver lo mismo

Cuando quieres ver o cambiar las tablas por dentro, arriba hay cuatro pestañas, de la más fácil a la más difícil. Son los mismos datos, así que lo que cambias en una se ve en las otras.

### Diagrama

El plano de tu base de datos, como el de la primera foto. Cada tabla es una caja y cada línea dice qué va con qué. Mueves las tablas con el ratón, acercas con la rueda y les cambias el icono y el color. Con «Ordenar» se colocan solas. A la derecha hay piezas para dibujar: arrastra una tabla o una columna al dibujo y únelas con una línea.

El ojo que hay junto a una columna enlazada dice qué se ve de la otra tabla, por ejemplo el nombre del cliente en vez de su número. Púlsalo para elegir otra cosa.

### Hoja

Se usa como una hoja de cálculo: pulsas una celda y escribes. Puedes copiar y pegar con una hoja de cálculo y deshacer con Ctrl+Z, aunque ya esté guardado. El embudo de cada columna ordena y filtra, y «Buscar en todo» (Ctrl+F) busca en todas las tablas a la vez.

![La pestaña Hoja con los gastos del ejemplo](imagenes/hoja.png)

### Consultas

Una consulta es una pregunta a tus datos: cuánto ha gastado cada uno, qué facturas están sin pagar… Aquí se hace rellenando cajas, sin escribir código. En la foto, los gastos de Jose de más de 20 euros, del más caro al más barato:

![La pestaña Consultas, con dos condiciones y su resultado](imagenes/consultas.png)

También suma, cuenta y saca medias. Arriba se va escribiendo la misma pregunta en SQL, así que es una buena forma de aprenderlo. Una consulta nunca cambia tus datos.

### SQL

SQL es el lenguaje que se usa para preguntar a las bases de datos. No lo necesitas para usar MaximovDB, pero si te pica la curiosidad, aquí lo pruebas con tus propios datos. También puedes ejecutar un script de MySQL para crear tus tablas. Puedes tener varios archivos abiertos, y ejecutar todo o solo una orden. A la derecha salen bloques de código ya escritos con tu tabla y tus datos, por categorías. Antes de borrar filas te dice cuántas son y pregunta. En la foto, cuánto ha gastado cada uno:

![La pestaña SQL, con una consulta y su resultado](imagenes/sql.png)

## Tus datos en un dibujo: el diagrama entidad-relación

Es otra manera de ver tu base de datos, con rectángulos, óvalos y rombos: qué cosas guardas y qué tienen que ver entre ellas. MaximovDB te lo enseña con un clic a partir de tus tablas, y si lo cambias, las tablas cambian con él. También puedes dibujarlo tú, arrastrando las piezas de la derecha.

![El diagrama entidad-relación del ejemplo Notas de clase](imagenes/entidad-relacion.png)

- **Rectángulo:** una entidad, un tipo de cosa. Alumnos, asignaturas.
- **Óvalo:** un atributo, un dato suyo, como el nombre. La clave principal va subrayada.
- **Rombo:** una relación, lo que une a las dos. Un alumno va a varias asignaturas, y a una asignatura van varios alumnos.
- **Línea doble:** es obligatorio. Aquí, cada nota tiene que ser de un alumno.
- **Óvalo doble:** caben varios valores, como los teléfonos de una persona.
- **Óvalo con rayitas:** no se guarda, se calcula con otros, como un total.
- **Óvalo unido a otros óvalos:** está hecho de partes, como una dirección con su calle y su ciudad.

¿No sabes si es 1:N o N:M? Contesta a dos preguntas y el programa te lo dice, con un ejemplo de tus propios datos:

<p align="center"><img src="imagenes/preguntas.png" alt="Las dos preguntas para saber qué relación es" width="560"></p>

Los dos diagramas se guardan en PDF, para imprimir, o en PNG, como una imagen.

## Los ejemplos

Vienen seis, con sus tablas ya enlazadas y datos inventados. Puedes mirarlos o empezar desde uno.

| Ejemplo | Tamaño | Qué guarda |
|---|---|---|
| **Gastos Hogar** | Pequeño, 3 tablas | Los gastos de casa, quién los paga y de qué tipo son. |
| **Clínica de estética** | Pequeño, 3 tablas | Clientes, servicios y las citas de cada día. |
| **Notas de clase** | Pequeño, 4 tablas | Alumnos, a qué asignaturas van y sus notas. |
| **Restaurante** | Mediano, 8 tablas | Empleados, mesas, reservas, platos y pedidos. |
| **Veterinario** | Mediano, 8 tablas | Clientes, sus mascotas, las citas y los tratamientos. |
| **Contabilidad** | Grande, 15 tablas | Lo que un negocio pequeño vende, compra, cobra y paga. |

Siempre hay uno en la barra de la izquierda. Para poner otro, pulsa el icono de las dos flechas que tiene al lado.

## Ponerlo a tu gusto

En «Personalización», a la izquierda, eliges los colores del programa. Hay seis paletas, tres oscuras y tres claras, y cambian al momento:

![La pantalla Personalización, con las seis paletas](imagenes/personalizacion.png)

- **Tu propia paleta.** Con tres colores basta: los demás salen solos, para que siempre se lea bien. Si quieres afinar, están en «Más colores».
- **Un color para cada base de datos.** Su ventana de «Ejecutar» puede llevar otra paleta. Se elige en sus tres puntos, y una línea debajo del nombre enseña cuál tiene.
- **Tus iconos.** Cada base de datos lleva uno en 3D, y cada tabla, uno plano y uno de 16 colores. En «Iconos» eliges cuáles se quedan, subes los tuyos, haces iconos con letras y juntas los que quieras en tus propios paquetes.

Para cambiar el de una tabla, pulsa su icono. El dibujo y el color se eligen en la misma ventana. Arriba, escribe lo que buscas: con «cita» o «reserva» sale el calendario.

<p align="center"><img src="imagenes/icono-y-color.png" alt="Elegir el icono y el color de una tabla" width="700"></p>

## Traer y llevarte tus datos

| | Una tabla | La base de datos entera |
|---|---|---|
| **Traer** | Hojas de cálculo (`.xlsx`), CSV y JSON | SQLite y archivos `.sql` de MySQL o phpMyAdmin |
| **Llevarte** | CSV (se abre con cualquier hoja de cálculo), JSON y PDF | SQLite y `.sql`, para MySQL, MariaDB u otro MaximovDB |

Al llevarte una tabla en CSV o JSON, las columnas enlazadas llevan lo que has elegido para verlas, como el nombre del cliente.

Tus datos son tuyos: puedes sacarlos cuando quieras y usarlos en otro programa.

## Conectar a un servidor

¿Tienes una web con su base de datos? MaximovDB también abre las que están en un servidor MySQL o MariaDB, en tu hosting o en tu propio ordenador, como la de XAMPP. Pulsa «Conectar a un servidor», a la izquierda, y copia los datos del panel de tu hosting.

![Las reservas de una web, abiertas desde su servidor](imagenes/servidor.png)

- **Mira sin miedo.** Se abre en modo vista, que no cambia nada, y lo que cambia en el servidor aparece solo.
- **Cambia cuando quieras.** «Permitir cambios…» te pide otra vez la contraseña. Lo que escribes en la «Hoja» llega al pulsar «Guardar en el servidor», y lo demás, al momento.
- **Hazte una copia.** «Hacer una copia», en los tres puntos, la convierte en una base de datos de tu ordenador para probar lo que quieras.

Si no conecta, busca «MySQL remoto» en el panel de tu hosting y permite tu IP. No se abren las de más de 60 MB. La contraseña no se guarda.

> [!WARNING]
> Con los cambios permitidos trabajas con los datos reales de tu web. Ahí Ctrl+Z no los recupera y MaximovDB no hace copias: haz una en tu hosting antes de un cambio grande.

## Copias de seguridad y contraseña

- **Copias automáticas.** Se hacen al abrir, al cerrar, cada 10 minutos si hay cambios y antes de borrar una tabla o una columna. Para volver a una, pulsa los tres puntos de la base de datos y elige «Copias de seguridad…».
- **Guarda alguna fuera del ordenador.** Las copias están en el mismo disco. Por si se estropea, copia de vez en cuando tus archivos `.mxdb` a un USB o a la nube.
- **Tablas con contraseña.** En los tres puntos, «Encriptado…» protege las tablas que elijas.

> [!WARNING]
> MaximovDB no guarda la contraseña. Si la pierdes, nadie puede recuperar esas tablas, ni siquiera quien hizo el programa. Apúntala en un sitio seguro.

## Para quien programa

Los programas hechos en Python 3.10 o posterior pueden usar una base de datos de MaximovDB, sin servidor. Pulsa el botón «⋯», arriba, y «Conectar con un programa…», elige la carpeta de tu programa y copia el código que te da. Los pasos están en la documentación del programa, en «Usarla en tus programas».

## Preguntas frecuentes

**¿Necesito internet?**
Solo para descargarlo, para buscar versiones nuevas y para abrir una base de datos de un servidor en internet. Lo demás funciona sin conexión.

**¿Dónde se guardan mis datos?**
En tu ordenador, en la carpeta MaximovDB, dentro de Documentos, si no eliges otra. Cada base de datos es un solo archivo que acaba en `.mxdb`. Las de un servidor siguen en su servidor.

**¿Cómo la paso a otro ordenador?**
Copia el archivo `.mxdb`, instala allí MaximovDB y pulsa «Abrir base de datos». Se ve igual, con sus colores y todo colocado.

**¿Qué pasa si borro algo sin querer?**
Ctrl+Z, en la pestaña «Hoja», deshace los cambios de las filas. Para volver más atrás están las copias de seguridad. En una base de datos de un servidor no hay ninguna de las dos cosas.

**¿Se pierden mis datos si actualizo o desinstalo el programa?**
No. Tus archivos se quedan donde están.

**¿Tengo que saber SQL?**
No. Con «Diagrama», «Hoja», «Consultas» y «Ejecutar» se hace todo lo normal sin escribir código.

**Un archivo no se abre en otro ordenador y dice que es de una versión más nueva. ¿Qué hago?**
Actualiza MaximovDB en ese ordenador. Algunas cosas nuevas no las entienden las versiones anteriores.

**¿Puede abrir el mismo archivo más de una persona a la vez?**
Desde ordenadores distintos, no: guárdalo en el tuyo, no en una carpeta de red. En el mismo ordenador sí pueden tenerlo abierto varios programas a la vez, si todos usan MaximovDB 1.4.3 o posterior.

**¿Dónde aprendo más?**
Dentro del programa, en el icono de la hoja, abajo a la izquierda. La documentación va paso a paso y con fotos.

## Licencia

Copyright © 2026 Daniel Lop Barbara. Todos los derechos reservados.

MaximovDB es gratis, también para trabajar, pero no es de código abierto. Las condiciones están en [LICENCIA.txt](LICENCIA.txt), que también habla de las versiones anteriores a la 1.4.2. Las piezas de otros autores están en [AVISOS-DE-TERCEROS.txt](AVISOS-DE-TERCEROS.txt).

---

<p align="center"><a href="https://github.com/MrDanki/MaximovDB-Descargas/releases/latest"><b>⬇ Descargar MaximovDB</b></a></p>
