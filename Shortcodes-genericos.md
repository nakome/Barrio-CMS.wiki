
## Iframes


> **Nota:** Solo acepta contenido seguro `https`


    // src = enlace del iframe
    // clase = clase css
    {Iframe src='monchovarela.es'}



## Youtube & Vimeo


    // id = id del video
    // clase = clase css
    {Youtube id='GxEc46k46gg'}


    // id = id del video
    // clase = clase css
    {Vimeo id='149129821'}


## Texto

    // bg = color del fondo
    // color = color del texto
    {Texto bg='blue' color='white'}Text aqui{/Texto}
    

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
    // link = direcciÃ³n  (opcional)
    {Btn color='dark' text='Link' link='//example.com'}

    // Ejemplo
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


    // clase = se le puede añadir cualquer classe
    {Bloques}
    // col = numero de columnas que al sumarse sean igual a 12
    // 4+4+4 o 3+3+3+3 o 6+6 o 8+4 o 4+8
    {Bloque col='4'}
    Labore ipsum ea dolor labore deserunt magna magna sit consequat magna eiusmod consequat.
    {/Bloque}
    {/Bloques}


### Barra de progreso

    // size = Tamaño de la barra
    // color = [success | info | warning | danger ]
    // clase = otra clase
    {Barra  size='25' color='success'}
    {Barra  size='30' color='info'}
    {Barra  size='40' color='warning'}
    {Barra  size='60' color='danger' clase='mb-5'}


## Servicios

    {Bloques clase='mt-4'}
    {Servicio
        icon='heart'
        clase='mb-5'
    }
    ### Crafted With Love
    Lorem ipsum dolor sit amet, consectetur adipisicing.
    {/Servicio}
    {/Bloques}

## Cards

    // Bloques para agrupar
    // col = numero de columna que sume 12 en total en el bloque
    // title =  titulo
    // img = imagen
    // clase = css class
    {Bloques}
    {Card col='4' title='heart' img='{ url}/content/imagenes/sin-imagen.svg'}
    bloques que sumen 12 en total

    {Btn color='primary' text='Primary' id='btn' link='//example.com'}
    {/Card}
    {/Bloques}


## Acordeones

    // id = id del acordeon
    {Acordeones id='acordeon'}
    // title = el titulo
    // clase = la clase ( si es active el acordeon se expande)
    {Acordeon clase='active' title='Acordeon uno'}
    Lorem ipsum dolor sit amet, consectetur adipisicing elit. Possimus sit similique quidem, sint veniam amet nostrum facilis eius consectetur. Doloremque fuga, libero veritatis itaque nisi numquam earum. Ipsum explicabo, quasi.
    {/Acordeon}
    {Acordeon  title='Acordeon dos'}
    Lorem ipsum dolor sit amet, consectetur adipisicing elit. Hic quam quasi, officia nulla est possimus fugit nesciunt, dolores dolore eaque. Consequatur, ipsa. Voluptas, laborum voluptatum aliquid doloribus quos praesentium quod.
    {/Acordeon}
    {Acordeon  title='Acordeon tres'}
    Lorem ipsum dolor sit amet, consectetur adipisicing elit. Vero aperiam nemo adipisci cumque qui vitae nihil. Consequatur quo explicabo dolore quas, autem, temporibus repellendus nostrum qui in necessitatibus optio, non.
    {/Acordeon}
    {/Acordeones}


## Iconos

    // type = nombre
    // link = enlace
    {Icono type='facebook' link='//facebbok.com'}


Mas info [aqui](http://cmsbarrio.org/es/blog/shortcodes-plantilla)