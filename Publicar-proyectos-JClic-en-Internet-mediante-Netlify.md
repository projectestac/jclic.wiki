[Netlify](https://netlify.com) es un servicio de alojamiento de contenidos web muy potente, con muchísimas opciones que permiten desarrollar proyectos de todo tipo.

Netlify ofrece actualmente (abril de 2021) una [modalidad de uso gratuito](https://www.netlify.com/pricing/) para proyectos personales, que seguramente será suficiente para publicar vuestras actividades JClic.

## Proceso de publicación de proyectos JClic en Netlify

El proceso para publicar un proyecto JClic en Netlify es muy sencillo y solo requiere tres pasos:

1 - [Registrarse](https://app.netlify.com/signup) en el servicio Netlify mediante una cuenta de correo electrónico (o desde servicios como GitHub, GitLab o BitBucket).

2 - Exportar nuestro proyecto JClic al formato HTML5 SCORM desde el menú `Archivo` de [JClic Author](http://clic.xtec.cat/es/jclic/download.htm). Esto generará un archivo _nombreproyecto.scorm.zip_ en nuestra carpeta `Usuario/JClic/scorm`.

3 - Acceder a Netlify con nuestro usuario creado en el paso 1 y activar la pestaña **Sites**. En la parte inferior de la página se muestra un recuadro con el texto _"Want to deploy a new site without connecting to Git? Drag and drop your site output folder here"_. Aquí es donde hay que arrastrar el archivo _nombreproyecto.scorm.zip_ creado en el paso 2.

Con esta operación nuestro proyecto quedará automáticamente publicado, accesible mediante una URL del tipo `https://xxx-xxx-xxx.netlify.app` que podemos compartir con cualquier otro usuario de Internet.

## Incrustar el proyecto en un blog o página web
Si tienes un blog o página web puedes incluir las actividades en él escribiendo una línea de código HTML similar a esta:

`<iframe src="https://xxx-xxx-xxx.netlify.app" width="100%" height="700" allowFullScreen="true"></iframe>`

Puedes jugar con los valores `width` y `height` hasta obtener el tamaño deseado. En el ejemplo, el player HTML5 ocupará toda la anchura disponible y tendrá una altura de 700 píxeles.

## Opciones avanzadas de Netlify
Netlify te permite también utilizar un dominio propio para personalizar las URL de tus proyectos, o conectarlos directamente con [repositorios de código Git](https://es.wikipedia.org/wiki/Git). Consulta la [documentación](https://docs.netlify.com/) para conocer todas sus posibilidades.
