Barrio CMS usa archivos **Markdown** alojados en la carpeta **content**, esta seria la estructura la carpeta **content**

    - content
          - en
              - blog
                - index.md
                - hello-world.md
              - 404.md
              - index.md
              - about.md
        -  es
              - blog
                - index.md
                - hola-mundo.md
              - 404.md
              - index.md
              - acerca-de.md
      - index.md
      - imagenes
        -  imagenes de las paginas iran aqui 


> Al guardar los archivos debemos guardarlos en letra pequeña y sin espacios.



Esta es la **estructura** básica de un archivo:

    Title = El título de la página
    Description = Descripción de la página
    Template = plantilla html que usará (index,articulo etc...) sin .html la extensión
    ---

    Aqui ira el contenido de la página



Esta es la **estructura** completa de un archivo:

    Title = El titulo de la página
    Description = Descripción de la página
    Tags = Etiquetas de la página
    Author = Author de la página
    Image = Imagen de la página (direccíon entera)
    Date = Fecha en formato d/m/Y
    Robots = Si quieres que indexe o no en google por defecto index,follow
    Keywords = keywords de la página
    Template = plantilla html que usara (index,blog-post etc...)
    Category = categoría
    ---

    Aqui ira el contenido de la página







Por defecto podemos usar varios tipos de **Shortcodes** que son:

**Nota:** Los tengo que poner con el corchete separado pero tienen que ir sin separación._

`{url} = Es la dirección de nuestra web`

Por ejemplo `{url}/nosotros` se convierte en:

http://localhost/nosotros

Luego hay otros como son:

    {more} que recorta el articulo como si fuera un read more.
    {email} enseña el email que tenemo en config.php


El Shortcode **{php}**

Podemos usarla para añadir **Php** simple en nuestros archivos como por ejemplo:

`{php} echo 'Hola Mundo'; {/php}`

El resultado sería:

Hola Mundo
