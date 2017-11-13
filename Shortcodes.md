# Shortcodes

Una de las mejores formas a mi a parecer de junto a **Markdown** hacen que sea mas facil editar una pagina.

Estes son los shortcodes por defecto que están en la carpeta extensiones/shortcodes  puedes crear los que quieres poniéndolos en la carpeta func.php de la plantilla

### Estructura de la funcion del shortcode


    /**
    *   Nombre del shortcode
    *   {Nombre  attributo=''}
    */
    Barrio::shortcodeAdd('Nombre', function ($atributos) {
        // extraemos los atributos (en este caso $src)
        extract($atributos);
        // el codigo del enlace
        $src = (isset($src)) ? $src : '';
        $clase = (isset($clase)) ? $clase : 'iframe mt-2 mb-4';
        // comprobamos que exista el $src
        if ($src) {
            $html = '<section class="'.$clase.'">';
            $html .= '<iframe src="https://'.$src.'" frameborder="0" allowfullscreen></iframe>';
            $html .= '</section>';
            $html = preg_replace('/\s+/', ' ', $html);
            return $html;
            // si no se pone el atributo id que avise
        } else {
            return "<span style=\"display: inline-block; background: red; color: white; padding: 2px 8px; border-radius: 10px; font-family: 'Lucida Console', Monaco, monospace, sans-serif; font-size: 80%\"><b>Barrio</b>: Este shortocode le falta el id</span>";
        }
    });
    
Ahora lo llamaremos en cualquier archivo asi:
    
    // usar comillas simples y si se pone un enlace no usar http o https  solo poner //  ( ejemplo  //example.com)
     {Nombre  attributo='' enlace='//example.com'}



### Shortcode Avanzado

También podemos usar un shortcode para encapsular un párrafo o fotos etc.

**Ejemplo:**

    /**
    *   Texto
    *   {Texto bg='blue' color='white'}Color texto{/Texto}
    */
    Barrio::shortcodeAdd('Texto', function ($atributos, $contenido) {
        // extraemos los atributos (en este caso $color)
        extract($atributos);
        // definimos el color, por defecto sera blue (tienen que ser en ingles)
        $color = (isset($color)) ? $color : '';
        $bg = (isset($bg)) ? $bg : '';
        // parseamos para poder usar markdown
        $contenido = Parsedown::instance()->text($contenido);
        // aplicamos un filtro para escribir dentro del shortcode
        $resultado = Barrio::applyFilter('content', '<div class="p-2" style="color:'.$color.';background-color:'.$bg.'">'.$contenido.'</div>');
        // quitamos espacios en blanco para minimizar el contenido
        $resultado = preg_replace('/\s+/', ' ', $resultado);
        if ($contenido) {
            return $resultado;
        } else {
            return "<span style=\"display: inline-block; background: red; color: white; padding: 2px 8px; border-radius: 10px; font-family: 'Lucida Console', Monaco, monospace, sans-serif; font-size: 80%\"><b>Barrio</b>: Este shortocode le falta el contenido</span>";
        }
    });


### Iframes

    // src = enlace del iframe
    // clase = clase css
    { Iframe src='monchovarela.es'}

### Youtube & Vimeo

    // id = id del video
    // clase = clase css
     { Youtube id='GxEc46k46gg'}

    // id = id del video
    // clase = clase css
     { Vimeo id='149129821'}

### Texto

    // bg = color del fondo
    // color = color del texto
     { Texto bg='blue' color='white'}Text aqui{/Texto}

### Alerts

    // type [primary|secondary|success|info|warning|danger|light|dark]
    { Alert type='primary'} **Primary!** This is a primary alert-check it out! {/Alert}

    // Ejemplo
    {Alert type='primary'}**Primary!** This is a primary alert-check it out!{/Alert}
    {Alert type='secondary'}**Secondary!** This is a primary alert-check it out!{/Alert}
    {Alert type='success'}**Success!** This is a primary alert-check it out!{/Alert}
    {Alert type='info'}**Info!** This is a primary alert-check it out!{/Alert}
    {Alert type='warning'}**Warning!** This is a primary alert-check it out!{/Alert}
    {Alert type='danger'}**Danger!** This is a primary alert-check it out!{/Alert}
    {Alert type='light'}**Light!** This is a primary alert-check it out!{/Alert}
    {Alert type='dark'}**Dark!** This is a primary alert-check it out!{/Alert}

### Botones
    
    // type = [outline ]
    // color = [primary|secondary|success|info|warning|danger|light|dark|link]
    // text = texto del boton
    // id =  id del boton (opcional)
    // link = direcciÃ³n  (opcional)
    { Btn color='dark' text='Link' link='//example.com'}
    
    // ejemplo
    {Btn color='primary' text='Primary' link='http://example.com'}
    {Btn color='secondary' text='Secondary' link='http://example.com'}
    {Btn color='success' text='Success' link='http://example.com'}
    {Btn color='info' text='Info' link='http://example.com'}
    {Btn color='warning' text='Warning' link='http://example.com'}
    {Btn color='danger' text='Danger' link='http://example.com'}
    {Btn color='light' text='Light' link='http://example.com'}
    {Btn color='dark' text='Dark' link='http://example.com'}
    {Btn color='link' text='Link' link='http://example.com'}

### Columnas

    // clase = se le puede añadir cualquier clase
    { Bloques}

    // col = numero de columnas que al sumarse sean igual a 12
    { Bloque col='4'}
    Labore ipsum ea dolor labore deserunt magna magna sit consequat magna eiusmod consequat.
    {/Bloque}

    { Bloque col='4'}
    Labore ipsum ea dolor labore deserunt magna magna sit consequat magna eiusmod consequat.
    {/Bloque}

    { Bloque col='4'}
    Labore ipsum ea dolor labore deserunt magna magna sit consequat magna eiusmod consequat.
    {/Bloque}

    {/Bloques}
    {/Code}


### Barra de progreso

    // size = Tamaño de la barra
    // color = [success | info | warning | danger ]
    // clase = otra clase
    { Barra  size='25' color='success'}

    // Ejemplo
    {Barra  size='25' color='success'}
    {Barra  size='30' color='info'}
    {Barra  size='40' color='warning'}
    {Barra  size='60' color='danger' clase='mb-5'}

### Servicios

    { Bloques clase='mt-4'}

    { Servicio
        icon='heart'
        clase='mb-5'
    }
    ### Crafted With Love
    Lorem ipsum dolor sit amet, consectetur adipisicing.
    {/Servicio}

    { Servicio
        icon='laptop'
        clase='mb-5 text-center'
    }
    ### Web Developement
    Lorem ipsum dolor sit amet, consectetur adipisicing.
    {/Servicio}

    { Servicio
        icon='video'
        clase='mb-5 text-right'
    }
    ### Video Editing
    Lorem ipsum dolor sit amet, consectetur adipisicing.
    {/Servicio}

    {/Bloques}



### Cards

    // Bloques para agrupar
    // col = numero de columna que sume 12 en total en el bloque
    // title =  titulo
    // img = imagen
    // clase = css class
    { Bloques}
    { Card col='4' title='heart' img='{ url}/content/imagenes/sin-imagen.svg'}
    bloques que sumen 12 en total

    { Btn color='primary' text='Primary' id='btn' link='//example.com'}
    {/Card}
    { Card col='4' title='heart' img='{ url}/content/imagenes/sin-imagen.svg'}
    bloques que sumen 12 en total

    { Btn color='primary' text='Primary' id='btn' link='//example.com'}
    {/Card}
    { Card col='4' title='heart' img='{ url}/content/imagenes/sin-imagen.svg'}
    bloques que sumen 12 en total

    { Btn color='primary' text='Primary' id='btn' link='//example.com'}
    {/Card}
    {/Bloques}


### Acordeones

    // id = id del acordeon
    { Acordeones id='acordeon'}
    // title = el titulo
    // clase = la clase ( si es active el acordeon se expande)
    { Acordeon clase='active' title='Acordeon uno'}
    Lorem ipsum dolor sit amet, consectetur adipisicing elit. Possimus sit similique quidem, sint veniam amet nostrum facilis eius consectetur. 
    {/Acordeon}
    { Acordeon  title='Acordeon dos'}
    Lorem ipsum dolor sit amet, consectetur adipisicing elit. Hic quam quasi, officia nulla est possimus fugit nesciunt, dolores dolore eaque.
    {/Acordeon}
    { Acordeon  title='Acordeon tres'}
    Lorem ipsum dolor sit amet, consectetur adipisicing elit. Vero aperiam nemo adipisci cumque qui vitae nihil. Consequatur quo explicabo 
    {/Acordeon}
    {/Acordeones}


### Iconos

    // type = nombre
    // link = enlace
    { Icono type='facebook' link='//facebbok.com'}
