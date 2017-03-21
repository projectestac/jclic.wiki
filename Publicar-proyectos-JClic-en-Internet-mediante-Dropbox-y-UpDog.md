En este documento se explica como publicar tus proyectos JClic en formato HTML5 utilizando tu cuenta actual de [Dropbox](https://db.tt/nhYlxDNI) y el servicio [UpDog](https://updog.co).

### Requisitos previos:
- Tener instalada una versión actualizada del programa [JClic Author](http://clic.xtec.cat/es/jclic/download.htm) en un ordenador con Linux, Mac o Windows.
- Disponer de una cuenta de usuario de Dropbox sincronizada en el ordenador. Si no tienes Dropbox puedes utilizar [este enlace](https://db.tt/nhYlxDNI) para registrarte gratuitamente.

### Activación del servicio UpDog:
UpDog es un servicio gratuito que permite publicar en Internet tus archivos de Dropbox, haciéndolos así accesibles a cualquier ordenador o dispositivo conectado a la red.
Para activar el servicio:
- Visita la web [https://updog.co] y accede con tu usuario de Dropbox o Google+.
- Al acceder por primera vez se te solicitará el permiso para vincular tu cuenta de Dropbox a Updog. Esto no implica facilitar a Updog el acceso completo a todos tus archivos de Dropbox, sinó solamente a los que se encuentren en la carpeta `Aplicaciones/updog`. Haz clic en **Permitir**.
- Te encontrarás con un botón **Create new site**. Haz clic en él.
- A continuación se solicita un nombre para tu sitio web, que tendrá una dirección del tipo `http://nombre.updog.co`. Es conveniente elegir un nombre apropiado, ya que será la dirección final de tu web y una vez elegido **no se puede cambiar**. Puedes dejar en blanco el campo *Domain*, que solo utilizarás si decides registrar un dominio de Internet.
- Una vez activado "Updog" verás que se ha creado una carpeta "Aplicaciones/updog" (o "Apps/updog") en tu Dropbox. Esta carpeta contiene a su vez otra carpeta con el nombre que hayas elegido para tu web (vamos a llamarla "nombredetuweb"). Todo lo que coloques en esta carpeta se publicará automáticamente en Internet.

- Finalmente, exporta tu proyecto JClic a HTML5 con una versión actualizada de JClic Author, y copia la carpeta resultante (que vamos a llamar "nombredelproyecto" y normalmente estará en JClic\export) dentro de la carpeta Dropbox\Aplicaciones\updog\nombredetuweb. Espera un momento a que Dropbox se sincronice, y ya puedes acceder a las actividades desde cualquier navegador con la URL:
https://nombredetuweb.updog.co/nombredelproyecto

A partir de ahí ya puedes compartir el enlace directamente, y si tienes un blog o página web puedes presentar las actividades incrustadas escribiendo un código "iframe" similar a este:

<iframe src="https://nombredetuweb.updog.co/nombredelproyecto" width="100%" height="600" allowFullScreen="true"></iframe>

¡Espero que funcione!
