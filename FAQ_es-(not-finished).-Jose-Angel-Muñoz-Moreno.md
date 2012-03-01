
**Tengo que buscar un archivo en la carpeta de mi perfil. ¿Dónde está guardada toda la información de mi perfil?**
PONER PUNTOS
Selecciona ayuda->Información acerca de la aplicación. Tienes toda la información en Rutas

**He añadido una página a mis marcadores, el icono de la estrella está brillando, pero no puedo ver el marcador en el Menú o en la barra de marcadores**
PONER PUNTOS
Cuando añades un marcador desde el icono de la estrella, es automáticamente añadido a la carpeta de marcadores sin clasificar
Encontrarás los marcadores sin clasificar en la biblioteca (Ctrl+Shift+O)
Puedes mover el marcador a otra carpeta desde la estrella o desde la biblioteca

**No puedo guardar ningún marcador y mi historial está vacio. ¿Qué puedo hacer?**

Primero, comprueba que tienes instalado el plugin Qt SQLite. En Debian, este paquete se llama libqt4-sql-sqlite.Si lo tienes instalado y aún sigues teniendo este problema, ejecuta Qupzilla desde la terminal y mira la salida(output). Si contiene algo así:

QSqlQuery::value: not positioned on a valid record   
QSqlQuery::value: not positioned on a valid record

entonces parece que tu base de datos de tu perfil está rota. Puedes comprobarlo con algunos visores de SQLite. Si tu base de datos está vacia,  puedes recuperarla creando un nuevo perfil. Si esto no funciona, por favor abre un nuevo problema(issue).

**Qupzilla está usando mucho % de mi CPU.¿Qué puedo hacer?**




