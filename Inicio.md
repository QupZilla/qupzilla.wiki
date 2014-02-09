# QupZilla

### Sobre el proyecto
QupZilla es un navegador nuevo, rápido, seguro y de código abierto. QupZilla está bajo la licencia GPL version 3 o cualquier otra versión posterior (a tu elección).
El motivo de empezar con este proyecto ha sido aprender lo esencial sobre Qt/C++.  
Ha evolucionado desde la idea básica de desarrollar un navegador simple a ser muy usable y rápido. Dicho ésto, de momento no puede remplazar a navegadores populares como Firefox. Sin embargo, puede y seguro que es una alternativa rápida y ligera para aquellos que quieren navegar el Web a toda pastilla.  


QupZilla lo desarrolla y mantiene el dueño del proyecto, `David Rosca <nowrep@gmail.com>` con la ayuda de otros colaboradores, principalmente con temas gráficos y traducciones a otros idiomas.

### Funcionalidades
QupZilla trata de añadir nuevas funcionalidades con cada versión. Actualmeten QupZilla tiene implementedo todas las funcionalidades estándar de un navegador web. Además de ésto, QupZilla tiene un montón de funcionalidades muy interesantes como 


+ Arranque muy rápido - puedes empezar a usar QupZilla en un abrir y cerrar de ojos
+ Nvegación superrápida - con el núclo de QWebKit core, QupZilla muestra las páginas en un momento
+ Gestor de certificados SSL - nunca te deja visitar páginas con certificados malignos sin antes decírtelo 
+ Gestor de motores de búsqueda - with OpenSearch support and suggestions  
+ Temas del navegador - con el soporte de temas, puedes hacer que tu navegador tenga una apariencia única
+ Marcación rápida - accede a tus páginas favoritas fácilmente
+ API de Windows 7 - QupZilla usa los "JumpLists" y el fondo borroso de la barra de tareas de Windows 7
+ Multiplatforma - soporta todas las plataformas más populares y permite que se use en cualquier parte  
+ Extensiones - AdBlock, GreaseMonkey, gestos del ratón, teclas de acceso de navegacióny mucho más... 

También puedes usar el intérprete de órdenes para interacturar con QupZilla.  

    Usage: qupzilla [options] URL

    QupZilla options:
      -h or --help                            print this message 
      -a or --authors                         print QupZilla authors 
      -v or --version                         print QupZilla version 

      -p=PROFILE or --profile=PROFILE         start with specified profile 
      -ne or --no-extensions                  start without extensions 

    Options to control running QupZilla:
      -nt or --new-tab                        open new tab
      -nw or --new-window                     open new window
      -pb or --private-browsing               start private browsing
      -dm or --download-manager               show download manager
      -ct=URL or --current-tab=URL            open URL in current tab
      -ow=URL or --open-window=URL            open URL in new window

     Example: qupzilla http://www.google.com
              will run QupZilla with google.com page
              (or add tab with google.com if already running)

## Colaboración
Si quieres colaborar con QupZilla de alguna forma, no dudes en escribirme a <nowrep@gmail.com> para más información o simplemente haz un "fork" de QupZilla  :-)  

Por el momento, seré más feliz que un regaliz si encuentro a alguien que:  

+ añada nuevas traducciones ([visita](https://github.com/QupZilla/qupzilla/wiki/Translating) para más información)  
+ añada nuevos temas ([visita](https://github.com/QupZilla/qupzilla/wiki/Themes) para más información)  
+ y mucho más...  