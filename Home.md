Welcome to the gambas-extra-functions wiki!
![xxx](https://github.com/belmotek/gambas-extra-functions/blob/master/tools-header.jpg)

GEF es una recopilación de funciones que en general son comunes a muchos proyectos de gambas. Esto permite agilizar y estandarizar la programación e intenta mejorar la colaboración en equipo.

## Como están organizadas las funciones.
Las funciones están contenidas en archivos .module y de acuerdo a la finalidad del proyecto en que se usen estas funciones aplicaran algunos de estos módulos u otros. por ejemplo si se hace un proyecto web o de terminal de ordenes este no podra usar MDesk.module puesto que este tiene funciones que trabajan con componentes de escritorio como gb.gui.

==== gambas-extra-functions ====
==== MData.module ====
** DBSqlite ** //As Connection //
^ Nombre ^ Tipo ^
| stxDB | String[] |
| Opt.strMod | String |
Inicia una base de datos o la crea y la inicia. Devuelve una conexion y como parametro de entrada requiere una matriz con los parametros de la base. Si la base de datos no existe, entonces crea una y la inicia.   ' Si la base de datos si existe, entonces puede hacer dos cosas, iniciarla o crear una copia de respaldo y crear una base nueva. stxDB contiene los paramentros de la base. 0 - DBHost. 1 - DBName. 2 - DBPath
** RecordNew ** //As Integer //
^ Nombre ^ Tipo ^
| connDB | Connection |
| strTable | String |
| stxDBFields | String[][] |
| stxValues | String[] |
 Inserta un registro nuevo en la base de datos. Si este es insertado correctamente la funcion devuelve la clave de dicho registro, de lo contratio devuelve -1
** RecordKey ** //As String //
^ Nombre ^ Tipo ^
| strTable | String |
| stxDBFields | String[][] |
 Devuelve el nombre del campo clave de la tabla.\nconnDB As Connection es laq conxión a la base de  datos.\nstrTable As String es el nombre de la tabla sobre la que intenta saber que tipo de campo es.\nstrFieldCheck As String Es el campo a verificar.\nstrValueCheck As String Es el valor del registro para el campo a verificar.\nstxDBFields As String[] Es la lista de todos los campos de la base de datos.
** RecordForeign ** //As String //
^ Nombre ^ Tipo ^
| connDB | Connection |
| strTable | String |
| strFieldCheck | String |
| strValueCheck | String |
| stxDBFields | String[][] |
 Devuelve la clave en la tabla foránea para un valor de texto si el campo es referenciado o -1 si el campo no es referenciado o no existe el valor en el campo a mostrar.
** RecordNewRef ** //As Integer //
^ Nombre ^ Tipo ^
| connDB | Connection |
| strTable | String |
| stxDBFields | String[][] |
| stxValues | String[] |
 Inserta un registro nuevo en la base de datos, ctnVal es una coleccion opcional del pares de campo:valor.
** getFields ** //As String[][] //
^ Nombre ^ Tipo ^
| connDB | Connection |
| strTbl | String |
| strMod | String |
| Opt.stxTitles | String[][] |
Extraccion de la lista de campos de la tabla que se pasa como parametro.
** getFields ** //As String[][] //
^ Nombre ^ Tipo ^
| connDB | Connection |
| strTbl | String |
| strMod | String |
| Opt.stxTitles | String[][] |