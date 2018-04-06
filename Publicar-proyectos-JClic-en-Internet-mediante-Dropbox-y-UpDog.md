En este documento se explica como publicar tus proyectos JClic en formato HTML5 utilizando una cuenta de [Dropbox](https://db.tt/nhYlxDNI) y el servicio [Updog](https://updog.co).

### Aviso
JClic no tiene ninguna relación con Dropbox ni con UpDog. Después de evaluar diversas soluciones de publicación web, nos ha parecido que la combinación _Dropbox + UpDog_ es una de las más sencillas y económicas (de hecho, es gratuita si se requiere un único sitio web). Al tratarse de proveedores externos, no podemos garantizar que los servicios aquí descritos se mantengan en el tiempo.

### Requisitos previos
- Tener instalada una versión actualizada del programa [JClic Author](http://clic.xtec.cat/es/jclic/download.htm) en un ordenador con Linux, Mac o Windows.
- Disponer de una cuenta de usuario de Dropbox. Si no tienes Dropbox puedes utilizar [este enlace](https://db.tt/nhYlxDNI) para solicitalo gratuitamente.

### Activación del servicio Updog
Updog es un servicio gratuito que permite publicar tus archivos de Dropbox, haciéndolos accesibles desde cualquier ordenador o dispositivo conectado a Internet.
Para activar el servicio:
- Visita la web https://updog.co y accede con tu usuario de Dropbox.
- Al acceder por primera vez se te solicitará el permiso para vincular tu cuenta de Dropbox a Updog. Esto no implica facilitar a Updog el acceso completo a todos tus archivos de Dropbox, sinó solamente a los que se encuentren en la carpeta `Aplicaciones/updog`. Haz clic en **Permitir**.
- Haz clic en el botón **Create new site**.
- A continuación se solicita un nombre para tu sitio web, que tendrá una dirección del tipo `http://nombresitio.updog.co`. Es conveniente elegir un nombre apropiado, ya que formará parte de la dirección final de tu web y una vez elegido **no se puede cambiar**. Puedes dejar en blanco el campo *Domain*, que solo utilizarás si decides registrar un dominio propio en Internet.
- Una vez activado el servicio se creará en tu cuenta de Dropbox la carpeta `Aplicaciones/updog/nombresitio` (o `Apps/updog/nombresitio`). Todos los archivos que coloques en esta carpeta se publicarán de manera automática en Internet.
- La cuenta gratuita de Updog solamente permite crear un sitio web. Si necesitas alojar diversos sitios puedes contratar el servicio "Pro".

__NOTA__: Updog permite también utilizar un usuario Google, pero en este caso te solicitará acceso completo (incluyendo modificación y borrado) a TODOS los documentos almacenados en tu Google Drive, lo que puede suponer un riesgo de seguridad importante. Utilizando Dropbox garantizamos que el acceso se concede únicamente a los documentos ubicados en la carpeta `Aplicaciones/updog`.

## Publicación del proyecto JClic en Internet
- Pon en marcha JClic Author, abre el proyecto que deseas publicar y activa el menú **Archivo - Exportar a HTML5...**. Se recomienda dejar desmarcada la casilla _Exportar también otros proyectos JClic existentes en la carpeta actual_.
- Esta operación generará la carpeta `JClic/export/nombreproyecto` con todos los archivos necesarios para visualizar las actividades. Arrastra o copia esta carpeta dentro de `Dropbox/Aplicaciones/updog/nombresitio` y espera a que Dropbox sincronice el contenido.
 
   La publicación de la carpeta puede hacerse también mediante la interfaz web de Dropbox: basta con identificarse en [Dropbox](https://dropbox.com), navegar por el árbol de directorios hasta llegar a `Aplicaciones - updog - nombresitio`, y soltar ahí la carpeta carpeta de exportación de nuestro proyecto, arrastrándola desde el administrador de archivos.
- A partir de este momento ya se puede acceder a tu proyecto desde cualquier ordenador o dispositivo conectado a Internet mediante la URL:
`https://nombresitio.updog.co/nombreproyecto`

## Incrustar el proyecto en un blog o página web
Si tienes un blog o página web puedes incluir las actividades en él escribiendo una linea de código HTML similar a esta:

`<iframe src="https://nombresitio.updog.co/nombreproyecto" width="100%" height="700" allowFullScreen="true"></iframe>`

Puedes jugar con los valores `width` y `height` hasta obtener el tamaño deseado. En el ejemplo, el player HTML5 ocupará toda la anchura disponible y tendrá una altura de 700 píxels.

Para añadir otro proyecto a tu sitio web solo tienes que exportarlo a HTML5 con JClic Author, arrastrar la carpeta resultante desde `JClic/export` a `Dropbox/updog/nombresitio` y esperar a que se sincronice. El único límite será la capacidad de tu cuenta de Dropbox.

Si tienes conocimientos básicos de HTML podrás personalizar la página principal de tu sitio (archivo `index.html` en `Dropbox/Aplicaciones/updog/nombresitio`) para que actúe como índice de los proyectos publicados y facilite compartirlos en blogs, plataformas educativas y redes sociales.
