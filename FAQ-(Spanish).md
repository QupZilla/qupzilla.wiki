**Tengo que buscar un archivo en la carpeta de mi perfil. ¿Dónde está guardada toda la información de mi perfil?**


Selecciona ayuda->Información acerca de la aplicación. Tienes toda la información en Rutas.

**He añadido una página a mis marcadores, el icono de la estrella está brillando, pero no puedo ver el marcador en el Menú o en la barra de marcadores**.

Cuando añades un marcador desde el icono de la estrella, es automáticamente añadido a la carpeta de marcadores sin clasificar.
Encontrarás los marcadores sin clasificar en la biblioteca (Ctrl+Shift+O).
Puedes mover el marcador a otra carpeta desde la estrella o desde la biblioteca.

**No puedo guardar ningún marcador y mi historial está vacio. ¿Qué puedo hacer?**

Primero, comprueba que tienes instalado el plugin Qt SQLite. En Debian, este paquete se llama libqt4-sql-sqlite.Si lo tienes instalado y aún sigues teniendo este problema, ejecuta Qupzilla desde la terminal y mira la salida(output). Si contiene algo así:

       QSqlQuery::value: not positioned on a valid record   
       QSqlQuery::value: not positioned on a valid record

entonces parece que tu base de datos de tu perfil está rota. Puedes comprobarlo con algunos visores de SQLite. Si tu base de datos está vacia,  puedes recuperarla creando un nuevo perfil. Si esto no funciona, por favor abre un nuevo problema(issue).

**Qupzilla está usando mucho % de mi CPU.¿Qué puedo hacer?**

Este problema suele estar causado por algún contenido flash ejecutándose en la página(normalmente un anuncio mal codificado).Tienes tres opciones para solucionar esto:

 * Desactiva completamente Flash en Preferencias -> Navegación -> Configuración Web ->Permitir plugins.

 * Utiliza Click to Flash plugin en Preferencias ->Plugins ->Webkit plugins ->Permitir Click to Flash plugin. Tendrás que activar cada contenido flash de cada página manualmente.

 * Utiliza AdBlock para filtrar anuncios en  -> Herramientas ->Bloqueador de publicidad. Si tu lista está vacia,actualízala pulsando Actualizar EasyList.


**He oído que Qupzilla puede importar marcadores de otros navegadores, pero no puedo encontrar esa herramienta**.

Esta herramienta se ha añadido en la versión 1.0.0-rc1. Si estás usando una versión más antigua,por favor actualiza descargando paquetes de instalación desde Github o desde tu repertorio. Entonces encontrarás la opción de importar marcadores en ->Archivo ->Importar marcadores. El asistente te guiará por los distintos pasos.

**La página xyz ofrece menos funciones en Qupzilla que en otro navegador. ¿Puedo cambiar el agente de usuario?**

Puedes cambiar el agente de usuario, pero no es posible desde Preferencias.
Necesitas editar el archivo settings.ini en la carpeta de tu perfil. Ábrelo desde un editor de texto y encuentra esta línea:

    [Web-Browser-Settings]

Añade después esto: UserAgent=YourUserAgent version 0.1.2.3 /Linux. Quedará esto:

    [Web-Browser-Settings]
    UserAgent=YourUserAgent version 0.1.2.3 /Linux
    allowFlash=true
    ...

Por supuesto, puedes cambiar YourUserAgent version 0.1.2.3 /Linux por el agente que prefieras.

![Change user agent](http://img705.imageshack.us/img705/797/screenshot504e8f0a.png)

Con la versión 1.1.8, serás capaz de cambiar el agente de usuario en 
 Preferencias->Otros->Cambiar la identificación del navegador.

Animamos a todos los usuarios a actualizar Qupzilla a la última versión disponible.

**He abierto Qupzilla, pero es muy diferente de los pantallazos (muy feo)**.

Es probable que hayas descargado tarball de otra distribución de Linux y hayas ejecutado Qupzilla desde él.
Necesitas mover archivos de    /usr/share/qupzilla a  /usr/share/qupzilla en tu sistema.
Para encontrar la ruta: Ayuda->Información acerca de la aplicación->Rutas->Datos.
Después de reiniciarlo, debería estar bien.

**¿Cómo puedo obtener el comando de la línea de salida (output) en Windows?**

Tienes que, obviamente, ejecutar qupzilla.exe en una línea de comando. Puedes hacerlo siguiendo estos pasos:

  * Abre Inicio->Ejecutar-> escribe  cmd.exe  -> Enter.

  * Ahora tienes que entrar en el directorio donde está qupzilla.exe. Por ejemplo:    cd C:\\Program Files\QupZilla.

  * Para obtener la salida, tienes que ejecutar  qupzilla.exe 1> output.txt 2>&1 y la salida estará escrita en el archivo        de output.txt

**¿Cómo puedo depurar Qupzilla en caso de bloqueo?**

Asumo que estás usando Linux y tienes instalado gdb:
Primero, necesitas construir Qupzilla con símbolos depuradores. Se hace añadiendo  CONFIG += debug   en el archivo src/defines.pri.  Entonces empieza la sesión:

      gdb ./path/to/your/compiled/qupzilla

Entrarás en la consola de gdb. Escribe:

      start

Qupzilla debería estar ejecutándose. Sigue los pasos para reproducir el bloqueo y gdb te informará sobre esto. Ahora escribe

      backtrace

y ahora tienes el "backtrace" del bloqueo que puedes pegar en el problema(issue).

Nota: Por favor, borra  caracteres # de tu "backtrace" cuando lo estés pegando en el problema. 
La mejor manera de enviar backtraces es subirlos a [gist](https://gist.github.com)

**He conseguido compilar Qupzilla en FreeBSD, pero cuando intento ejecutarlo, solo me aparece una ventana negra**.

Hay un problema con los gráficos del sistema en FreeBSD con (probablemente) controladores de NVDIA. Puedes evitarlo ejecutando Qupzilla con los gráficos nativos del sistema:

       qupzilla -graphicssystem native

Pero ejecutarlo con estos gráficos es muy lento. Para solucionarlo, tienes que establecer 3 sysctls:

       kern.ipc.shmmax=67108864
       kern.ipc.shmall=32768
       kern.ipc.shm_allow_removed=1

Puedes hacerlo de dos formas:

  * poniéndolos en  etc/sysctl.conf  y ejecutando   /etc/rc.d/sysctl restart.

  * estableciéndolos manualmente con:


          sysctl kern.ipc.shmmax=67108864
          sysctl kern.ipc.shmall=32768
          sysctl kern.ipc.shm_allow_removed=1


        

      








