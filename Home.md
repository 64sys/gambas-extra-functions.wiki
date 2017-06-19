Welcome to the gambas-extra-functions wiki!
![xxx](https://github.com/belmotek/gambas-extra-functions/blob/master/tools-header.jpg)

GEF es una recopilación de funciones que en general son comunes a muchos proyectos de gambas. Esto permite agilizar y estandarizar la programación e intenta mejorar la colaboración en equipo.

## Como están organizadas las funciones.
Las funciones están contenidas en archivos .module y de acuerdo a la finalidad del proyecto en que se usen estas funciones aplicaran algunos de estos módulos u otros. por ejemplo si se hace un proyecto web o de terminal de ordenes este no podra usar MDesk.module puesto que este tiene funciones que trabajan con componentes de escritorio como gb.gui.
### MData.module
AskForField
Parámetros
strTable As String, stxFields As String[][]) As String[]
Devuelve informacion sobre el campo que se pregunta, devuelve una matriz con 10 valores de texto. Se le pasan el nombre de la tabla el campo y una matriz de 2 Dimensiones con tod ala informacion en bruto que genera la función getFiles
Parámetros
).</br>Depende de si es una tabla o una vista:</br>Tabla:</br>00 TableName \ n01 FieldName[ From gb.db]</br>02 FieldType[ From gb.db]</br>03 Unique[YU |NU]</br>04 Null / Not Null[YN |NN]</br>05 Primary Key[YK |NK]</br>06 Autoincrement[YA |NA]</br>07 ForeignTableName</br>08 ForeignFieldIndexName</br>09 ForeignFieldShowName</br>Vista:</br>00 ViewName</br>01 FieldName[ From gb.db]</br>02 FieldType[ From gb.db]</br>03 Order["asc" | "desc" | ""]</br>04 Filter Type["=" / "<>" | ">"/"<" | ">="/"<=" | "like"/"not like" | "in" ]</br>05 Filter Value</br>06 Width</br>07 Spare > Future For Functions</br>08 Spare</br>09 Spare
DBSqlite
Parámetros
stxDB As String[], Optional strMod As String) As Connection
Inicia una base de datos o la crea y la inicia. Devuelve una conexion y como parametro de entrada requiere una matriz con los parametros de la base. Si la base de datos no existe, entonces crea una y la inicia.   ' Si la base de datos si existe, entonces puede hacer dos cosas, iniciarla o crear una copia de respaldo y crear una base nueva. stxDB contiene los paramentros de la base. 0 - DBHost. 1 - DBName. 2 - DBPath
getFieldInfo
Parámetros
connDB As Connection, strTab As String, strFld As String) As String[]
getFields
Parámetros
connDB As Connection, strTbl As String, strMod As String, Optional stxTitles As String[][]) As String[][]
Extraccion de la lista de campos de la tabla que se pasa como parametro.
getIndex
Parámetros
connDB As Connection, strTab As String) As String[]
getTableFields
Parámetros
connDB As Connection, strTab As String) As String[][]
Extraccion de la informacion de la estructura de una tabla.
getTables
Parámetros
connDB As Connection, Optional strMod As String) As String[]
Extraccion de la lista de tablas de la conexión. s ele pasan dos parametros, la conexión a la base de datos y el tipo view|table
getViewFields
Parámetros
connDB As Connection, strView As String) As String[][]
Extraccion de la informacion de la estructura de una vista.
RecordDelete
Parámetros
connDB As Connection, strTable As String, stxDBFields As String[][], intKey As Integer) As Integer
 Devuelve -1 si no existe o un numero 
Parámetros
la clave) si existe el texto que se pasa como parametro junto con la tabla y el campo.
RecordExist
Parámetros
connDB As Connection, strTable As String, strFieldVal As String, strFieldKey As String, strValue As String) As Integer
 Devuelve -1 si no existe o un numero 
Parámetros
la clave) si existe el texto que se pasa como parametro junto con la tabla y el campo.
RecordForeign
Parámetros
connDB As Connection, strTable As String, strFieldCheck As String, strValueCheck As String, stxDBFields As String[][]) As String
 Devuelve la clave en la tabla foránea para un valor de texto si el campo es referenciado o -1 si el campo no es referenciado o no existe el valor en el campo a mostrar.
RecordKey
Parámetros
strTable As String, stxDBFields As String[][]) As String
 Devuelve el nombre del campo clave de la tabla.\nconnDB As Connection es laq conxión a la base de  datos.\nstrTable As String es el nombre de la tabla sobre la que intenta saber que tipo de campo es.\nstrFieldCheck As String Es el campo a verificar.\nstrValueCheck As String Es el valor del registro para el campo a verificar.\nstxDBFields As String[] Es la lista de todos los campos de la base de datos.
RecordNew
Parámetros
connDB As Connection, strTable As String, stxDBFields As String[][], stxValues As String[]) As Integer
 Inserta un registro nuevo en la base de datos. Si este es insertado correctamente la funcion devuelve la clave de dicho registro, de lo contratio devuelve -1
RecordNewRef
Parámetros
connDB As Connection, strTable As String, stxDBFields As String[][], stxValues As String[]) As Integer
 Inserta un registro nuevo en la base de datos, ctnVal es una coleccion opcional del pares de campo:valor.
RecordNewRefTest
Parámetros
cnx As Connection, stxTbl As String[], stxIns As String[][]) As Integer
 Inserta un registro nuevo en la base de datos.
RecordNewTest
Parámetros
cnx As Connection, strTbl As String, stxIns As String[][]) As Integer
 Inserta un registro nuevo en la base de datos.
RecordWrite
Parámetros
connDB As Connection, strTable As String, stxEdit As String[][], stxValues As String[]) As Integer
 Inserta un registro nuevo en la base de datos, ctnVal es una coleccion opcional del pares de campo:valor.
SqlMake
Parámetros
strTbl As String, stxFld As String[][]) As String
TableMake1
Parámetros
cnx As Connection, stxParam As String[]) As Integer
<p>Crea una tabla en la conexion que se le pasa como parametro. Donde el orden de los paramentros dentro de la matriz debe ser el siguiente:</p><ul><li>0 Nombre de la tabla</li><li>1 Nombre del campo clave</li><li>2 Nombre del resto de los campos</li><li>N Nombre del ultimo campo</li></ul>
TableMake2
Parámetros
cnx As Connection, stxParam As String[]) As Integer
<p>Crea una tabla de combinacion de otras dos tablas en la conexion que se le pasa como parametro. Donde el orden de los paramentros dentro de la matriz debe ser el siguiente:</p><ul><li>0 Nombre de la tabla 1</li><li>1 Nombre del campo clave 1</li><li>2 Nombre del campo a mostrar 1</li><li>3 Nombre de la tabla 21</li><li>4 Nombre del campo clave 2</li><li>5 Nombre del campo a mostrar 2</li></ul>
ViewMake1
Parámetros
cnx As Connection, stxParam As String[]) As Integer
<p>Crea una Vista en la conexion que se le pasa como parametro.</p><p>La funcion trabaja con campos que se llaman TABLA+i y TABLA+n donde n es un numero correlativo</p><p>Todos los vinculas seran left join y el orden sera por la segunda columna</p><p>Por ejemplo para una tabla de productos donde hay un campo color y otro clase y ambos son tablas relacionadas</p><p></p><p>Donde el orden de los paramentros dentro de la matriz debe ser el siguiente:</p><ul><li>0 Nombre de la tabla base</li><li>1 Este y en adelante, nombre las tablas secundarias</li></ul><p>Para el ejemplo</p><ul><li>0 productos</li><li>1 color</li><li>2 clase</li></ul><p>Donde <b>color</b> tendra los campos colori, color1 y <b>clase<b> tendrá los campos clasei, clase1. La tabla principal tendra los campos productosi, productos1, productos2</p>
