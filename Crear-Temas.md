

En **Barrio CMS** tu puedes crear todo tipo de plantillas, desde un blog una pagina tipo _landing page_  etc...

> **Nota:** la mejor forma de aprender a crear temas es modificando otros  [aqui tienes una lista ](https://github.com/nakome/Barrio-themes)
 

La estructura de los temas se compone de:

    -  nombre de la carpeta que contiene el tema.
        - archivo func.php  ( si no esta nos daría error ).
        - carpeta assets donde meteremos todos los scripts y estilos.
        - carpeta inc , aquí se encuentran los includes ( head.inc.html, footer.inc.html )
        - archivo index.html, que se puede usar para páginas estáticas.
        - archivo blog.html, es el encargado de buscar en la carpeta  todos los artículos que haya.
        - archivo blog-post.html, es el que enseña el articulo.
        - archivo root.html , es el que sale al iniciar la página 
        - archivo 404.html , es el que sale en caso de error.


> **Nota:** _siempre puedes cambiar todo esto y ponerlo como tu quieras es solo para comenzar_.

### Crear plantilla

Vamos a crear una plantilla a la que llamaremos **home.html**:

    <?php include 'inc/head.inc.html' ?> // incluimos el archivo de la carpeta inc
    <?php include 'inc/header.inc.html' ?> // incluimos el archivo de la carpeta inc
    <main>
        <?php Barrio::actionRun('theme_before); ?> // aqui iran las acciones antes del contenido
        <h3><?php echo $page['title']; ?></h3> // Titulo de la pagina
        <?php echo $page['content']; ?> // Contenido de la pagina Markdown,shortcodes etc
        <?php Barrio::actionRun('theme_after); ?> // aqui iran las acciones despues del contenido
    </main>
    <?php include 'inc/footer.inc.html' ?> // incluimos el archivo de la carpeta inc


En primer lugar incluimos **head.inc.html** que es donde se encuentra los **metatags** y **estilos**.

Luego incluimos **header.inc.html** que es donde se encuentra la navegación y el titulo de la pagina.

Las acciones  `Barrio::actionRun('theme_after')` y `Barrio::actionRun('theme_after'')` se ponen por que a la hora de crear una extensión puedes hacer que se cargen ahi.

Ahora añadimos `<?php echo $page['content']; ?>` que es el encargado de enseñar el contenido del archivo, si por ejemplo queremos enseñar el titulo usamos `<?php echo $page['title']; ?>` o si queremos poner la descripción usamos `<?php echo $page['description']; ?>`, de todos modos puedes usar `var_dump($page)` para ver todo lo que puedes usar.

Ahora solo quedaría incluir **footer.inc.html** que es donde su nombre indica el pie de la página con los scripts y el cierre del body.

También podemos crear una plantilla sin incluir el **head** o el **footer** pero asi es mas ordenado.

> **Nota:** _Estas son todas las variables que acepta `$page` si están incluidas en el archivo.


    Title = El titulo de la página
    Description = Descripción de la página
    Tags = Etiquetas de la página
    Author = Author de la página
    Image = Imagen de la página
    Date = Fecha
    Robots, = Si quieres que indexe o no google
    Keywords = keywords de la página
    Template = plantilla html que usara (index.html,articulo.html etc...)
    Url = Un link para enseñar o enlazar.
    Category = categoría
    Published = publicado o no.


> Las etiquetas **title**, **description**, **keywords** y **author** si no se escriben se usarán las de el archivo **config.php**.


Si queremos leer todos los archivos de una carpeta usaremos :
        
    // Usamos la acción pagination llamando a la carpeta blog y limitándose a 6 archivos.
    Barrio::actionRun('Pagination',['blog',6]); 


