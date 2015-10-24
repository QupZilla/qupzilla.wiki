**Tengo que buscar un archivo en la carpeta de mi perfil. ¿Dónde está guardada toda la información de mi perfil?**


Selecciona ayuda->Información acerca de la aplicación. Tienes toda la información en rutas.

**He añadido una página a mis marcadores, el icono de la estrella está brillando, pero no puedo ver el marcador en el menú o en la barra de marcadores**.

Cuando añades un marcador usando el icono de la estrella, se añade automáticamente a la carpeta de marcadores sin clasificar.
Encontrarás los marcadores sin clasificar en la biblioteca (Ctrl+Shift+O).
Puedes mover el marcador a otra carpeta desde la estrella o desde la biblioteca.

**No puedo guardar ningún marcador y mi historial está vacío. ¿Qué puedo hacer?**

Primero, comprueba que tienes instalado el plugin Qt SQLite. En Debian, este paquete se llama libqt4-sql-sqlite.Si lo tienes instalado y aún sigues teniendo este problema, ejecuta QupZilla desde la terminal y mira la salida(output). Si contiene algo así:

       QSqlQuery::value: not positioned on a valid record   
       QSqlQuery::value: not positioned on a valid record

entonces parece que tu base de datos de tu perfil está dañada. Puedes comprobarlo con algunos visores de SQLite. Si tu base de datos está vacía,  puedes recuperarla creando un nuevo perfil. Si ésto no funciona, por favor abre una incidencia nueva.

**QupZilla está usando mucho % de mi CPU.¿Qué puedo hacer?**

Este problema suele lo suele causar algún contenido en Flash que esa ejecutándose en la página (normalmente un anuncio mal codificado).Tienes tres opciones para solucionar esto:

 * Desactivando completamente Flash en Preferencias -> Navegación -> Configuración Web ->Permitir complementos.

 * Utilizando el complemento Click to Flash en Preferencias ->Complementos ->Complementos de Webkit ->Permitir complemento Click to Flash. Tendrás que activar manualmente cada contenido en Flash de cada página.

 * Utilizando AdBlock para filtrar anuncios en  -> Herramientas ->Bloqueador de publicidad. Si tu lista está vacía, actualízala pulsando Actualizar EasyList.


**He oído que QupZilla puede importar marcadores de otros navegadores, pero no puedo encontrar esa herramienta**.

Esta herramienta se ha añadido en la versión 1.0.0-rc1. Si estás usando una versión más antigua,por favor actualízate descargando los paquetes de instalación en Github o de un repositorio. Entonces encontrarás la opción de importar marcadores en ->Archivo ->Importar marcadores. El asistente te guiará por los distintos pasos.

**La página xyz ofrece menos funciones en QupZilla que en otro navegador. ¿Puedo cambiar el agente de usuario?**

Puedes cambiar el agente de usuario, pero no es posible desde Preferencias.
Necesitas editar el archivo settings.ini en la carpeta de tu perfil. Ábrelo desde un editor de texto y encuentra esta línea:

    [Web-Browser-Settings]

Añade después esto: UserAgent=YourUserAgent version 0.1.2.3 /Linux. Quedará así:

    [Web-Browser-Settings]
    UserAgent=YourUserAgent version 0.1.2.3 /Linux
    allowFlash=true
    ...

Por supuesto que puedes cambiar YourUserAgent version 0.1.2.3 /Linux al agente que prefieras.

![Change user agent](http://img705.imageshack.us/img705/797/screenshot504e8f0a.png)

Con la versión 1.1.8, podrás cambiar el agente de usuario en 
 Preferencias->Otros->Cambiar la identificación del navegador.

Animamos a todos los usuarios a actualizar Qup>illa a la última versión disponible.

**He abierto QupZilla, pero nada tiene que ver con las capturas de pantalla (es muy feo)**.

Es probable que hayas descargado un tarball de otra distribución de Linux y hayas ejecutado QupZilla desde ahí.
Necesitas mover archivos de    /usr/share/qupzilla a  /usr/share/qupzilla en tu sistema.
Para encontrar la ruta: Ayuda->Información acerca de la aplicación->Rutas->Datos.
Después de reiniciarlo, debería estar bien.

**¿Cómo puedo obtener la salida del intérprete de órdenes en Windows?**

Tienes que, obviamente, ejecutar qupzilla.exe en el intérprete de órdenes (cmd). Puedes hacerlo siguiendo estos pasos:

  * Abre Inicio->Ejecutar-> escribe  cmd.exe  -> Intro.

  * Ahora tienes que entrar en el directorio donde está qupzilla.exe. Por ejemplo:    cd C:\\Program Files\QupZilla.

  * Para obtener la salida, tienes que ejecutar  qupzilla.exe 1> output.txt 2>&1 y la salida estará escrita en el archivo output.txt

**¿Cómo puedo depurar QupZilla en caso de que se quede colgado?**

Supongo que estás usando Linux y tienes instalado gdb:
Primero, necesitas compilar QupZilla con símbolos de depuración. Se hace añadiendo  CONFIG += debug   en el archivo src/defines.pri.  Entonces empieza la sesión:

      gdb ./path/to/your/compiled/qupzilla

Entrarás en la consola de gdb. Escribe:

      start

QupZilla debería estar ejecutándose. Sigue los pasos para reproducir el cuelgue y gdb te informará sobre esto. Ahora escribe

      backtrace

y ahora tienes la traza del culegue que puedes pegar en la incidencia.

Nota: Por favor, borra  los caracteres # de tu traza después de pegarlo en la incidencia. 
La mejor manera de enviar trazas es subiéndolos a [gist](https://gist.github.com)

**He conseguido compilar QupZilla en FreeBSD, pero cuando intento ejecutarlo, sólo me aparece una ventana en negro**.

Hay un problema con los gráficos del sistema en FreeBSD (probablemente) con los controladores de NVIDIA. Puedes evitarlo ejecutando QupZilla con los gráficos nativos del sistema:

       qupzilla -graphicssystem native

Ten en cuenta que ejecutarlo con estos gráficos es muy lento. Para solucionarlo, tienes que establecer 3 sysctls:

       kern.ipc.shmmax=67108864
       kern.ipc.shmall=32768
       kern.ipc.shm_allow_removed=1

Puedes hacerlo de dos formas:

  * poniéndolos en  etc/sysctl.conf  y ejecutando   /etc/rc.d/sysctl restart.

  * estableciéndolos manualmente con:


          sysctl kern.ipc.shmmax=67108864
          sysctl kern.ipc.shmall=32768
          sysctl kern.ipc.shm_allow_removed=1
