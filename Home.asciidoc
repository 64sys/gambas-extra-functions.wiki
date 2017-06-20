**Welcome to the gambas-extra-functions wiki!
![xxx](https://github.com/belmotek/gambas-extra-functions/blob/master/tools-header.jpg)

GEF es una recopilación de funciones que en general son comunes a muchos proyectos de gambas. Esto permite agilizar y estandarizar la programación e intenta mejorar la colaboración en equipo.

## Como están organizadas las funciones.
Las funciones están contenidas en archivos .module y de acuerdo a la finalidad del proyecto en que se usen estas funciones aplicaran algunos de estos módulos u otros. por ejemplo si se hace un proyecto web o de terminal de ordenes este no podra usar MDesk.module puesto que este tiene funciones que trabajan con componentes de escritorio como gb.gui.

==== gambas-extra-functions ====
### MData.module
*DBSqlite*  __As Connection__
1. stxDB __String[]__
2. Opt.strMod __String__
Inicia una base de datos o la crea y la inicia. Devuelve una conexion y como parametro de entrada requiere una matriz con los parametros de la base. Si la base de datos no existe, entonces crea una y la inicia.   ' Si la base de datos si existe, entonces puede hacer dos cosas, iniciarla o crear una copia de respaldo y crear una base nueva. stxDB contiene los paramentros de la base. 0 - DBHost. 1 - DBName. 2 - DBPath
*RecordNew*  __As Integer__
1. connDB __Connection__
2. strTable __String__
3. stxDBFields __String[][]__
4. stxValues __String[]__
 Inserta un registro nuevo en la base de datos. Si este es insertado correctamente la funcion devuelve la clave de dicho registro, de lo contratio devuelve -1
*RecordKey*  __As String__
1. strTable __String__
2. stxDBFields __String[][]__
 Devuelve el nombre del campo clave de la tabla.\nconnDB As Connection es laq conxión a la base de  datos.\nstrTable As String es el nombre de la tabla sobre la que intenta saber que tipo de campo es.\nstrFieldCheck As String Es el campo a verificar.\nstrValueCheck As String Es el valor del registro para el campo a verificar.\nstxDBFields As String[] Es la lista de todos los campos de la base de datos.
*RecordForeign*  __As String__
1. connDB __Connection__
2. strTable __String__
3. strFieldCheck __String__
4. strValueCheck __String__
5. stxDBFields __String[][]__
 Devuelve la clave en la tabla foránea para un valor de texto si el campo es referenciado o -1 si el campo no es referenciado o no existe el valor en el campo a mostrar.
*RecordNewRef*  __As Integer__
1. connDB __Connection__
2. strTable __String__
3. stxDBFields __String[][]__
4. stxValues __String[]__
 Inserta un registro nuevo en la base de datos, ctnVal es una coleccion opcional del pares de campo:valor.
*getFields*  __As String[][]__
1. connDB __Connection__
2. strTbl __String__
3. strMod __String__
4. Opt.stxTitles __String[][]__
Extraccion de la lista de campos de la tabla que se pasa como parametro.
*getFields*  __As String[][]__
1. connDB __Connection__
2. strTbl __String__
3. strMod __String__
4. Opt.stxTitles __String[][]__
Extraccion de la lista de campos de la tabla que se pasa como parametro.
*getTables*  __As String[]__
1. connDB __Connection__
2. Opt.strMod __String__
Extraccion de la lista de tablas de la conexión. s ele pasan dos parametros, la conexión a la base de datos y el tipo view|table
*getFieldInfo*  __As String[]__
1. connDB __Connection__
2. strTab __String__
3. strFld __String__

*getIndex*  __As String[]__
1. connDB __Connection__
2. strTab __String__
