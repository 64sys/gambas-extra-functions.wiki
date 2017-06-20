Welcome to the gambas-extra-functions wiki!
![xxx](https://github.com/belmotek/gambas-extra-functions/blob/master/tools-header.jpg)

GEF es una recopilación de funciones que en general son comunes a muchos proyectos de gambas. Esto permite agilizar y estandarizar la programación e intenta mejorar la colaboración en equipo.

## Como están organizadas las funciones.
Las funciones están contenidas en archivos .module y de acuerdo a la finalidad del proyecto en que se usen estas funciones aplicaran algunos de estos módulos u otros. por ejemplo si se hace un proyecto web o de terminal de ordenes este no podra usar MDesk.module puesto que este tiene funciones que trabajan con componentes de escritorio como gb.gui.
===== gambas-extra-functions ========= MData.module ====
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

Extraccion de la lista de campos de la tabla que se pasa como parametro.
** getTables ** //As String[] //
^ Nombre ^ Tipo ^
| connDB | Connection |
| Opt.strMod | String |

Extraccion de la lista de tablas de la conexión. s ele pasan dos parametros, la conexión a la base de datos y el tipo view|table
** getFieldInfo ** //As String[] //
^ Nombre ^ Tipo ^
| connDB | Connection |
| strTab | String |
| strFld | String |


** getIndex ** //As String[] //
^ Nombre ^ Tipo ^
| connDB | Connection |
| strTab | String |


** getTableFields ** //As String[][] //
^ Nombre ^ Tipo ^
| connDB | Connection |
| strTab | String |

Extraccion de la informacion de la estructura de una tabla.
** getViewFields ** //As String[][] //
^ Nombre ^ Tipo ^
| connDB | Connection |
| strView | String |

Extraccion de la informacion de la estructura de una vista.
** getViewFields ** //As String[][] //
^ Nombre ^ Tipo ^
| connDB | Connection |
| strView | String |

Extraccion de la informacion de la estructura de una vista.
** getViewFields ** //As String[][] //
^ Nombre ^ Tipo ^
| connDB | Connection |
| strView | String |

Extraccion de la informacion de la estructura de una vista.
** SqlMake ** //As String //
^ Nombre ^ Tipo ^
| strTbl | String |
| stxFld | String[][] |


** TableMake1 ** //As Integer //
^ Nombre ^ Tipo ^
| cnx | Connection |
| stxParam | String[] |

<p>Crea una tabla en la conexion que se le pasa como parametro. Donde el orden de los paramentros dentro de la matriz debe ser el siguiente:</p><ul><li>0 Nombre de la tabla</li><li>1 Nombre del campo clave</li><li>2 Nombre del resto de los campos</li><li>N Nombre del ultimo campo</li></ul>
** TableMake2 ** //As Integer //
^ Nombre ^ Tipo ^
| cnx | Connection |
| stxParam | String[] |

<p>Crea una tabla de combinacion de otras dos tablas en la conexion que se le pasa como parametro. Donde el orden de los paramentros dentro de la matriz debe ser el siguiente:</p><ul><li>0 Nombre de la tabla 1</li><li>1 Nombre del campo clave 1</li><li>2 Nombre del campo a mostrar 1</li><li>3 Nombre de la tabla 21</li><li>4 Nombre del campo clave 2</li><li>5 Nombre del campo a mostrar 2</li></ul>
** ViewMake1 ** //As Integer //
^ Nombre ^ Tipo ^
| cnx | Connection |
| stxParam | String[] |

Crea una Vista en la conexion que se le pasa como parametro. La funcion trabaja con campos que se llaman TABLA+i y TABLA+n donde n es un numero correlativo. Todos los vinculas seran left join y el orden sera por la segunda columna. Por ejemplo para una tabla de productos donde hay un campo color y otro clase y ambos son tablas relacionadas. Donde el orden de los paramentros dentro de la matriz debe ser el siguiente: <ul><li>0 Nombre de la tabla base</li><li>1 Este y en adelante, nombre las tablas secundarias</li></ul>Para el ejemplo<ul><li>0 productos</li><li>1 color</li><li>2 clase</li></ul><p>Donde color tendra los campos colori, color1 y clase tendrá los campos clasei, clase1. La tabla principal tendra los campos productosi, productos1, productos2
** RecordNewTest ** //As Integer //
^ Nombre ^ Tipo ^
| cnx | Connection |
| strTbl | String |
| stxIns | String[][] |

 Inserta un registro nuevo en la base de datos.
** RecordNewRefTest ** //As Integer //
^ Nombre ^ Tipo ^
| cnx | Connection |
| stxTbl | String[] |
| stxIns | String[][] |

 Inserta un registro nuevo en la base de datos.
==== MDesk.module ====
** FileChooser ** //As String[] //
^ Nombre ^ Tipo ^
| Opt.strInputPath | String |
| Opt.strFilter | String |

Selecciona la ruta completa de un archivo, con el nombre y las extensiones. Como opcional se puede pasar un directorio que es a donde se dirigira el filechooser cuando se abra. También como opcional se pued epasar un filtro de tipos de archivos separados por :, por ejemolo "txt:csv"
** DirChooser ** //As String  //
^ Nombre ^ Tipo ^
| Opt.stInputPath | String |

Selecciona la ruta de un directorio mediante una caja de dialogo.
==== MUtility.module ====
** DirParent ** //As String  //
^ Nombre ^ Tipo ^
| strPath | String |

Devuelve el directorio padre de otro que se pasa como parámetro.
** Documenta ** //As String //
^ Nombre ^ Tipo ^
| strPath | String |

Devuelve un html con las funciones de un módulo y todos los datos de estas, comoparametro de entrada requiere el directorio raiz a partir del cual buscar los módulos.
** Dokuwiki ** //As String //
^ Nombre ^ Tipo ^
| strPath | String |

Devuelve un wiki con las funciones de un módulo y todos los datos de estas, comoparametro de entrada requiere el directorio raiz a partir del cual buscar los módulos.
** FilesNew ** //As String[] //
^ Nombre ^ Tipo ^
| strDirectory | String |
| Opt.stxFilesOpt | String[] |
| Opt.strFilterOpt | String |

 Devuelve una lista de archivos de un directorio que se pasa como parametro. Opcionalmente se puede pasar como parametro una lista de archivos existentes los cuales seran omitidos de la lista de salida si es que son encontrados y un filtro de extensiones de archivo de l estilo mp3:ods:txt
** FilesExist ** //As String[] //
^ Nombre ^ Tipo ^
| strDirectory | String |
| Opt.stxFilesOpt | String[] |
| Opt.strFilterOpt | String |

 Devuelve una lista de archivos de un directorio que coinciden con los de la lista que se le pasa como parametro, es decir verifica que existen. Opcionalmente se le puede pasar un parametro de filtro de extensiones para acotar la busqueda.
** FilesNone ** //As String[] //
^ Nombre ^ Tipo ^
| strDirectory | String |
| Opt.stxFilesOpt | String[] |
| Opt.strFilterOpt | String |

 Devuelve una lista de archivos que no existen en el directorio, es necesario parar una lista de archivos para contrastar.
** FilesList ** //As String[] //
^ Nombre ^ Tipo ^
| strPath | String |

 Devuelve una lista de archivos.
** FileNospace ** //As String //
^ Nombre ^ Tipo ^
| stxParam | String[] |
| Opt.strDelim | String |
| Opt.strExt | String |

Devuelve un texto, nombre de arcivo concatenando todos los fragmentos que se le pase y pone todo en minusculas quita los caracteres fuera del rango 97-122 de ascci.
** FileVersion ** //As String //
^ Nombre ^ Tipo ^
| strInputPath | String |

Devuelve un texto con la versión del archivo que se le pasa como ruta. Usa el comando file de la terminal.
** FileLoad ** //As String[] //
^ Nombre ^ Tipo ^
| strPath | String |

 Devuelve una matriz de texto con los valores listados en un archivo de texto desl cual se pasa su ruta como parametro.
** FileTemplate ** //As String[] //
^ Nombre ^ Tipo ^
| strFileSeed | String |
| strFileProduct | String |
| stxTag | String[] |
| stxDat | String[] |

 Tomando un archivo template reemplaza las etiquetas por valores. Retorna una matriz con una lista de archivos, primero el producto y luego el pdf, en cas que alguno de estos no exista en la posicion de la matriz hara una cadena vacia.
** FileReplace ** //As Boolean //
^ Nombre ^ Tipo ^
| strFileName | String |
| strSearch | String |
| strReplace | String |

 Busca una cadena de texto en un archivo de entrada y la reemplaza por otra y luego pone todo en un archivo de salida. Archivos en modo input
** GetForeignKey ** //As Integer //
^ Nombre ^ Tipo ^
| strValue | String |
| conRef | Connection |
| strTable | String |
| strFieldKey | String |
| strFieldName | String |

 Devuelve la clave del registro referenciado en otra tabla
** Chek4SQL ** //As String //
^ Nombre ^ Tipo ^
| strInput | String |

Devuelve un texto apto para consulatas SQL, quita los saltos del línea y los caracteres no compatibles con sentencias SQL.
** ArrangePath ** //As String //
^ Nombre ^ Tipo ^
| strPathRaw | String |

Devuelve una ruta sin los saltos del línea ni caracteres problemáticos
** CRC32 ** //As String //
^ Nombre ^ Tipo ^
| stInputPath | String |
| Opt.strCase | String |

 Obtencion del crc32 de un archivo del que se pasa como parametro la ruta completa, como parametro opcional strCase puede ser U o L que parara todo a Ucase o Lcase.
** ExifPages ** //As Integer //
^ Nombre ^ Tipo ^
| strPath | String |

 Devuelve la cantidad de páginas del archivo si no tiene el tag entonces se devuelve 1. Para la extraccion de esta informacion se usa ExifTool.
** ExifRaw ** //As String[] //
^ Nombre ^ Tipo ^
| strPath | String |

 Devuelve una matriz con los metadatos extraídos por el programa de la terminal ExifTool.
** Timestamp ** //As String //
^ Nombre ^ Tipo ^
| datTime | Date |

 Retorna una cadena de texto con el tiempo en formato "yyyymmddhhnnss".
** TypeVar ** //As String //
^ Nombre ^ Tipo ^
| intType | Integer |

 Función que devuelve el tipo de variable como una palabra. Como parametro de entrada requiere un numero entero.
** Capital ** //As String //
^ Nombre ^ Tipo ^
| strInput | String |

Devuelve un texto con la primera letra en mayusculas y todas las siguientes en minúsculas.
** OnlyChar ** //As String //
^ Nombre ^ Tipo ^
| strInput | String |

Devuelve un texto con sus caracteres.
** MouseButton ** //As String //
^ Nombre ^ Tipo ^
| intKey | Integer |

 Funcion que retorna el nombre en ingés del boton del ratón que se ha presionado.
** ArrayInclude ** //As String[] //
^ Nombre ^ Tipo ^
| stxList | String[] |
| strFind | String |

Quita de la lista los textos que no tengan la cadena de texto pasada como parametro
** ArrayExclude ** //As String[] //
^ Nombre ^ Tipo ^
| stxList | String[] |
| strFind | String |

Quita de la lista los textos que tengan la cadena de texto pasada como parametro
** FileInfo ** //As String[] //
^ Nombre ^ Tipo ^
| strFilePath | String |

Devuelve una matriz con datos del archivo que se le pasa como ruta.
** ConvertPath ** //As String //
^ Nombre ^ Tipo ^
| strInput | String |

 Descodifica los caracteres hexadecimales en las URI's recorriendo la cadena dada Params: strInput la URintPos a descodificar Return: la URintPos descodificada
** NamingCon ** //As String[] //

 Devuelve una lista de nombres de controles y su abreviación de tres caracteres.
** HMStoSeconds ** //As Integer //
^ Nombre ^ Tipo ^
| strTime | String |

 Devuelve el tiempo en segundos de una cadena que se le pase con el formato HH:MM:SS HORAS:MINUTOS:SEGUNDOS.
** SecondsToHMS ** //As Integer[] //
^ Nombre ^ Tipo ^
| intTime | Integer |

 Devuelve el tiempo en una matriz donde: 0-Y 1-M 2-D 3-H 4-N 5-S y como parametro de entrada requiere el tiempo en segundos
** MkConfXml ** //As Integer //
^ Nombre ^ Tipo ^
| strXmlPath | String |

 Creacion de archivo de configuracion inicial xml.
** ListDeldup ** //As String[] //
^ Nombre ^ Tipo ^
| stxInput | String[] |

 Elimina elementos duplicados de una lista, requiere una String[] y devuelve una String[].
** WhereRun ** //As Integer //

Indica si el programa se esta ejecutando desde el IDE o desde un ejecutable solo utilizando código de gambas.
** ScanFolder ** //As String[] //
^ Nombre ^ Tipo ^
| strDir | String |
| Opt.strExt | String |

 Escanea una carpeta que se pasa como parametro en busca de archivos se puede filtrar con una lista de extensiones separadas por dos puntos ":".
==== MValidator.module ====
** VEmail ** //As String //
^ Nombre ^ Tipo ^
| strAddress | String |

 Validación de una direccion de correo electrónico
** ArrangeParagraph ** //As String //
^ Nombre ^ Tipo ^
| strInText | String |


** OnlyTextParenthesis ** //As String //
^ Nombre ^ Tipo ^
| strInput | String |

 Validación de solo texto, espacio, punto y coma entre parentesis.
** OnlyLeters ** //As String //
^ Nombre ^ Tipo ^
| strInput | String |

 Validación de palabras.
** CaptionCheck ** //As String //
^ Nombre ^ Tipo ^
| strInput | String |

 Validación del texto de un control en KDE el texto de los botones por ejemplo tiene un simbolo & delante del texto.
** NoSymbols ** //As String //
^ Nombre ^ Tipo ^
| strInput | String |

 Solo letras y números, y las letras sin acentos.
** OnlyNumbers ** //As String //
^ Nombre ^ Tipo ^
| strInput | String |

Devuelve un texto solo con numeros.
** OnlyCyrilic ** //As String //
^ Nombre ^ Tipo ^
| strInput | String |

 Validación de palabras.
** OnlyText ** //As String //
^ Nombre ^ Tipo ^
| strInput | String |

 Validación de solo texto, Numeros NO, Doble espacio NO, Espacio Al principio y/o al final NO.
** OnlyTextCyrilic ** //As String //
^ Nombre ^ Tipo ^
| strInput | String |

 Validación de solo texto, Numeros NO, Doble espacio NO, Espacio Al principio y/o al final NO.
** VDNISpain ** //As Boolean //
^ Nombre ^ Tipo ^
| strDNI | String |

 Validación de un dni español
** VRUTChile ** //As Boolean //
^ Nombre ^ Tipo ^
| strRutIn | String |
| strDigRut | String |


==== MWeb.module ====
==== Msys.module ====
** Resume ** //As String //


** Distro ** //As String 'devuelve la distribución instalada xmi //


** DistroShort ** //As String //


** ArqSO ** //As String 'devuelve la Arquitecura del Sistema Operativo //


** ArqMicro ** //As String 'devuelve la Arquitecura del Procesador //


** MicroType ** //As String 'devuelve el tipo de Procesador //


** Ram ** //As String 'devuelve cantidad de Ram en MB tambien con free -m //


** ComputerName ** //As String 'devuelve el nombre del pc //


** CurrentUser ** //As String[] 'devuelve el usuario activo //


** GetSystemUsers ** //As String[] //

Devuelve el una lista de usuarios del sistema Linux.
** AllUsers ** //As String 'Devuelve los usuarios que hemos creado //


** WGroup ** //As String 'devuelve el Grupo de trabajo del pc //


** SysFile ** //As String 'devuelve el sistema de ficheros //
^ Nombre ^ Tipo ^
| ruta | String |


** Vgambas ** //As String 'devuelve la versión de gambas intalada en el pc //


** ProjInfo ** //As String[] //
^ Nombre ^ Tipo ^
| Opt.strPath | String |

Devuelve una matriz con la información del projecto alojada en el archivo ".project" si no se le pasa el camino del archivo .project del que se desea extraer la información la funcion devolvera los datos del proyecto local. Luego, el orden de cada item es el siguiente:<ol start="0"><li>Title</li><li>Description</li><li>Authors</li><li>Vendor</li><li>Version</li><li>Component</li><li>Language</li><li>Startup</li><li>Icon</li></ol>
** Ls ** //As String 'devuelve un listado del directorio pasado en ruta //
^ Nombre ^ Tipo ^
| Ruta | String |


** AddressIP ** //As String 'devuelve las Ips configuradas en el equipo //


** LastNIP ** //As String 'devuelve el último digito de la Ip //


** Hdserial ** //As String 'devuelve el número de serie del disco duro para utilizarlo como Pk en la BDD //


** UUIDswap ** //As String //


** LastUpgrade ** //As String 'devuelve la Fecha de la ultima vez que se actualizo el sistema //


** PkgStat ** //As Boolean //
^ Nombre ^ Tipo ^
| strPkg | String |

Devuelve el estado respecto a la instalacion de un paquete. Requiere como parametro de entrada el nombre exacto del paquete.
** XDGFolder ** //As String[] //

 Devuelve una matriz de texto con las rutas de las carpetas de musica, imagenes, documentos etc. del directorio /home/user
** PkgDep ** //As String[] //
^ Nombre ^ Tipo ^
| stxPackages | String[] |

 Verifica si los paqutes que se le pasan como parametros en una matriz, estan instalados en el sistema, si alguno o todos estan pendientes de instalar este modulo propondra instalarlos y abrira la terminal de comandos para que ingreses la clave de administrador.
** PkgInstall ** //As String[] //
^ Nombre ^ Tipo ^
| stxPackagesInstall | String[] |

 Instala los paqutes que se le pasan como parametros en una matriz de texto.