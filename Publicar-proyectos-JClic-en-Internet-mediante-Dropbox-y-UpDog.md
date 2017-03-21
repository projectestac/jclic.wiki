En este documento se explica como publicar tus proyectos JClic en formato HTML5 utilizando tu cuenta actual de [Dropbox](https://db.tt/nhYlxDNI) y el servicio [Updog](https://updog.co).

### Requisitos previos
- Tener instalada una versión actualizada del programa [JClic Author](http://clic.xtec.cat/es/jclic/download.htm) en un ordenador con Linux, Mac o Windows.
- Disponer de una cuenta de usuario de Dropbox sincronizada en el ordenador. Si no tienes Dropbox puedes utilizar [este enlace](https://db.tt/nhYlxDNI) para solicitar una gratuitamente.

### Activación del servicio Updog
Updog es un servicio gratuito que permite publicar tus archivos de Dropbox, haciéndolos accesibles a cualquier ordenador o dispositivo conectado a Internet.
Para activar el servicio:
- Visita la web [https://updog.co] y accede con tu usuario de Dropbox.
- Al acceder por primera vez se te solicitará el permiso para vincular tu cuenta de Dropbox a Updog. Esto no implica facilitar a Updog el acceso completo a todos tus archivos de Dropbox, sinó solamente a los que se encuentren en la carpeta `Aplicaciones/updog`. Haz clic en **Permitir**.
- Haz clic en el botón **Create new site**.
- A continuación se solicita un nombre para tu sitio web, que tendrá una dirección del tipo `http://nombre-sitio.updog.co`. Es conveniente elegir un nombre apropiado, ya que será la dirección final de tu web y una vez elegido **no se puede cambiar**. Puedes dejar en blanco el campo *Domain*, que solo utilizarás si decides registrar un dominio propio en Internet.
- Una vez activado el servicio, observa que se habrá creado en tu ordenador una nueva carpeta ubicada en  `Dropbox/Aplicaciones/updog/nombre-sitio` (o `Dropbox/Apps/updog/nombre-sitio`). Todos los archivos que coloques en esta carpeta se publicarán de manera automática en Internet.
- La cuenta gratuita de Updog solo permite crear un sitio web. Si necesitas alojar diversos sitios puedes contratar el servicio "Pro".

## Publicación del proyecto JClic en Internet
- Pon en marcha JClic Author, abre el proyecto que quieres publicar y ves a **Herramientas - Nuevo: Exportar a SCORM y HTML5**. Se recomienda dejar desmarcada la casilla _Exportar también otros proyectos JClic existentes en la carpeta actual_.
- Esto generará una carpeta `JClic/export/nombre-de-tu-proyecto` con todos los archivos necesarios para visualizar las actividades. Arrastra o copia esta carpeta dentro de `Dropbox/Aplicaciones/updog/nombre-sitio` y espera a que Dropbox sincronice el contenido.
- A partir de este momento ya se puede acceder a tu proyecto desde cualquier ordenador o dispositivo conectado a Internet con la URL:
`https://nombre-sitio.updog.co/nombre-proyecto`

## Incrustar el proyecto en un blog o página web
Si tienes un blog o página web puedes presentar las actividades incrustadas escribiendo un código HTML similar a este:

`<iframe src="https://nombre-sitio.updog.co/nombre-proyecto" width="100%" height="700" allowFullScreen="true"></iframe>`

Puedes jugar con los valores `width` y `height` hasta obtener el tamaño deseado. En el ejemplo, el player HTML5 ocupará toda la anchura disponible y tendrá una altura de 700 píxels.
