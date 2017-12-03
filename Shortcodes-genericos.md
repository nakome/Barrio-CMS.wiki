> **Nota:** Todos los Shortcodes los puedes probar en el editor http://cmsbarrio.org/editor


## Blocks & Block

Un simple grid responsive para tener columnas en el texto.

    // cls = clase css
    // style = estilos css
    // bg = por si quieres un fondo de color o imagen
    // type = scroll o fixed
    // la url de la imagen no debe llevar http: o https:
    {Blocks}
        // en total los bloques sumaran 12 (4+4+4 = 12)
        // combinaciones
        // 12 - 8-4 - 6-6 4-4-4 - 3-3-3-3 

        // col = numero de columna
        // cls = clase css
        // style = 'stylos css'
        // bg = 'por si quieres un fondo de color o imagen '
        // la url de la imagen no debe llevar http: o https:
        {Block col='4'}Bloque de 4 {//Block}
        {Block col='4'}Bloque de 4 {//Block}
        {Block col='4'}Bloque de 4 {//Block}
    {/Blocks}


> **Nota:**  Puedes usar fondos en Blocks y Block con la variable bg

    // bg debe ir sin http: o https: para que markdown no lo convierta
    // puedes usar {url} para que se convierta en tu dirección de dominio
    {Blocks type='scroll' bg='//cmsbarrio.org/content/imagenes/demos/1.jpg'}
    // Podemos usera style,cls o bg para cambiar el aspecto 
    {Block col='12' style='padding:4em; color:white;'}
    // cambiamos el color de la cabecera
    {Text color='yellow'}### Cabecera{/Text}
    Texto de el bloque.
    {/Block}






## Iframes


> **Nota:** Solo acepta contenido seguro `https`


    // src = enlace del iframe
    // cls = clase css
    {Iframe src='monchovarela.es'}



## Youtube & Vimeo


    // id = id del video
    // cls = clase css
    {Youtube id='GxEc46k46gg'}


    // id = id del video
    // cls = clase css
    {Vimeo id='149129821'}


## Texto

    // bg = color del fondo
    // color = color del texto
    {Text bg='blue' color='white'}Text aqui{/Text}
    

## Alerts

    // type [primary|secondary|success|info|warning|danger|light|dark]
    {Alert type='primary'} **Primary!** This is a primary alert-check it out! {/Alert}

    // Ejemplo
    {Alert type='primary'}**Primary!** This is a primary alert-check it out!{/Alert}
    {Alert type='secondary'}**Secondary!** This is a primary alert-check it out!{/Alert}
    {Alert type='success'}**Success!** This is a primary alert-check it out!{/Alert}
    {Alert type='info'}**Info!** This is a primary alert-check it out!{/Alert}
    {Alert type='warning'}**Warning!** This is a primary alert-check it out!{/Alert}
    {Alert type='danger'}**Danger!** This is a primary alert-check it out!{/Alert}
    {Alert type='light'}**Light!** This is a primary alert-check it out!{/Alert}
    {Alert type='dark'}**Dark!** This is a primary alert-check it out!{/Alert}



## Botones

    // color = [primary|secondary|success|info|warning|danger|light|dark|link]
    // text = texto del boton
    // id =  id del boton (opcional)
    // href = dirección  (opcional)
    {Btn color='dark' text='Link' href='//example.com'}

    // Ejemplo
    {Btn color='primary' text='Primary' href='http://example.com'}
    {Btn color='secondary' text='Secondary' href='http://example.com'}
    {Btn color='success' text='Success' href='http://example.com'}
    {Btn color='info' text='Info' href='http://example.com'}
    {Btn color='warning' text='Warning' href='http://example.com'}
    {Btn color='danger' text='Danger' href='http://example.com'}
    {Btn color='light' text='Light' href='http://example.com'}
    {Btn color='dark' text='Dark' href='http://example.com'}
    {Btn color='link' text='href' link='http://example.com'}



### Columnas


    // cls = se le puede añadir cualquer classe
    {Blocks}
    // col = numero de columnas que al sumarse sean igual a 12
    // 4+4+4 o 3+3+3+3 o 6+6 o 8+4 o 4+8
    {Block col='4'}
    Labore ipsum ea dolor labore deserunt magna magna sit consequat magna eiusmod consequat.
    {/Block}
    {/Blocks}


### Barra de progreso

    // size = Tamaño de la barra
    // color = [success | info | warning | danger ]
    // cls = otra clase
    {ProgressBar  size='25' color='success'}
    {ProgressBar  size='30' color='info'}
    {ProgressBar  size='40' color='warning'}
    {ProgressBar  size='60' color='danger' cls='mb-5'}


## Servicios

    {Blocks cls='mt-4'}
    {Service
        icon='heart'
        cls='mb-5'
    }
    ### Crafted With Love
    Lorem ipsum dolor sit amet, consectetur adipisicing.
    {/Service}
    {/Blocks}

## Cards

    // Blocks para agrupar
    // col = numero de columna que sume 12 en total en el bloque
    // title =  titulo
    // img = imagen
    // cls = css class
    {Blocks}
    {Card col='4' title='heart' img='{ url}/content/imagenes/sin-imagen.svg'}
    Blocks que sumen 12 en total

    {Btn color='primary' text='Primary' id='btn' link='//example.com'}
    {/Card}
    {/Blocks}


## Acordeones

    // id = id del acordeon
    {Accordions id='acordeon'}
    // title = el titulo
    // cls = la clase ( si es active el acordeon se expande)
    {Accordion cls='active' title='Acordeon uno'}
    Lorem ipsum dolor sit amet, consectetur adipisicing elit. Possimus sit similique quidem, sint veniam amet nostrum facilis eius consectetur. Doloremque fuga, libero veritatis itaque nisi numquam earum. Ipsum explicabo, quasi.
    {/Accordion}
    {Accordion  title='Acordeon dos'}
    Lorem ipsum dolor sit amet, consectetur adipisicing elit. Hic quam quasi, officia nulla est possimus fugit nesciunt, dolores dolore eaque. Consequatur, ipsa. Voluptas, laborum voluptatum aliquid doloribus quos praesentium quod.
    {/Accordion}
    {Accordion  title='Acordeon tres'}
    Lorem ipsum dolor sit amet, consectetur adipisicing elit. Vero aperiam nemo adipisci cumque qui vitae nihil. Consequatur quo explicabo dolore quas, autem, temporibus repellendus nostrum qui in necessitatibus optio, non.
    {/Accordion}
    {/Accordions}


## Iconos

    // type = nombre
    // href = enlace
    {Icon type='facebook' href='//facebbok.com'}








Mas info [aqui](http://cmsbarrio.org/es/blog/shortcodes-plantilla)