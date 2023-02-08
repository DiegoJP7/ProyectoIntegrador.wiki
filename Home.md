#  Proyecto Integrador Entrega 1

### Integrantes

-Diego Jumbo Pardo

-Freddy Leon Arias


### Profesor del Proyecto Integrador

-Omar Alexander Ruiz Vivanco


### Profesor de Programación Funcional y Reactiva

- Jorge Afranio Lopez Vargas


### Profesor de Base de Datos

- Jorge Luis Landacay Jaramillo


 # Tabla de Datos


| **Nombre de Columna** |     **Tipo**     |                                    **Propositos**                                   |                                                                                                                       **Observaciones**                                                                                                                      |
|:---------------------:|:----------------:|:-----------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| budget                |    String -> Int   | Mostrar el presupuesto destinado a la creación y producción de las películas        | No todas las películas tienen presupuesto algunas están representadas por cero                                                                                                                                                                               |
| genres                |      String      | Mostrar el género o los géneros de las películas                                    | Los géneros no están separados por comas o puntos, sino que están separados por un espacio                                                                                                                                                                   |
| homepage              |      String -> URI      | Mostrar el URL destinado a la página de la película promocionad                     | Más de la mitad de las películas tienen un una página URL                                                                                                                                                                                                    |
| id                    |    String -> Int   | MOSTRAR EL ID CON EL CUAL SE PUEDE IDENTIFICAR CADA PELÍCULA                        | No hay observaciones notables                                                                                                                                                                                                                                |
| keywords              |      String      | Palabras clave de la película con la cual se la puede identificar en pocas palabras | No todas las películas contienen estas palabras clave, de igual manera, algunas de las palabras clave no están separadas por, sino por espacios                                                                                                              |
| original_language     |      String      | Lenguaje original, en el cual fue grabada y producida la película                   | No hay detalles notables aparte de que el inglés es el idioma más predominante                                                                                                                                                                               |
| original_title        |      String      | Título original por el cual es nombrado la película                                 | No hay detalles notables más qué es el título original suele cambiar del título dependiendo del idioma original                                                                                                                                              |
| overview              |      String      | Pequeña sinopsis con la cual se pretende dar a conocer la trama de la película      | No hay observaciones notables                                                                                                                                                                                                                                |
| popularity            | String -> Double | Popularidad con la cual fue recibida la película                                    | La popularidad parece estar siendo mal reconocida por el IDE y el programa Numbers, esto debido a que cuando se quiere acceder al mayor y al menor, los datos son erróneos con los que se puede visualizar                                                   |
| production_companies  |       JSON       | Compañías productoras, las cuales ayudaron a la creación de la película             | No hay nada notable más que la columna conteniendo un JSON con el nombre de las compañías productoras junto con su ID                                                                                                                                        |
| production_countries  |       JSON       | Países de producción en los cuales hicieron la película                             | Columna conteniendo un Jason el cual tiene el nombre del país en el cual se rodó la película junto con su acrónimo                                                                                                                                           |
| release_date          |   String -> Int  | Fecha de estreno, en la cual se lanzó la película el público                        | No hay observaciones notables                                                                                                                                                                                                                                |
| revenue               |   String -> Int  | Recaudación obtenida por cada película                                              | No hay observaciones notables más que películas las cuales tienen de recaudación cero por lo cual se da entender que no cobraron por la entrada o no quisieron revelar el monto                                                                              |
| runtime               | String -> Double | Duración de la película en minutos                                                  | La duración de la película parece ser reconocida erróneamente por el IDE, esto debido a que a simple vista puede parecer un Double no se puede transformar ya que lanza un error, sin embargo el IDE parece reconocer la cantidad sin problema como un doble |
| spoken_languages      |       JSON       | Lenguajes a los que la película sido adaptada                                       | Esta columna tiene un Jason el cual contiene los lenguajes en los qué has ido adaptada la película, sin embargo parece que estos datos se han visto corrompidos ya que algunos muestran errores de sintaxis                                                  |
| status                |      String      | Estado actual en la que se encuentra la película                                    | No hay observaciones notables                                                                                                                                                                                                                                |
| tagline               |      String      | Frase corta, con la cual se trata de identificar o asociar a la película            | No hay observaciones notables                                                                                                                                                                                                                                |
| title                 |      String      | Título de la película, no confundir con título original de la película              | El título de la película es diferente al título original, esto debido a por ejemplo si el título original de la película está escrito en chino en esta columna se ve una traducción al inglés del título original                                            |
| vote_average          | String -> Double | Promedio de votos o calificación que obtuvo la película                             | Hay películas en las cuales no tiene un promedio de votos, por lo cual evidentemente tampoco van a tener número de votos                                                                                                                                     |
| vote_count            |   String -> Int  | Número de votos, los cuales calificaron la película                                 | Muchas películas no tienen número de votos por lo cual no van a tener promedio, lo que da entender que estas películas no recibieron una calificación o no le hicieron pública                                                                               |
| cast                  |      String      | Casting de actores, los cuales participaron en la película                          | De igual manera el casting de actores parece no tener un separador más que un espacio, lo cual complica la tarea debido a que no sabemos el nombre completo de un actor                                                                                      |
| crew                  |       JSON       | Equipo de producción con el cual con toda la película                               | El equipo de producción no está presente en algunas de las películas, por lo que se da entender que no se pudo obtener información o que no se hizo público en el mismo                                                                                      |
| director              |      String      | Nombre del director o directores que dirigieron la película                         | Alguno de los nombres o el nombre completo de alguno de los directores parece estar corrompido o en una sintaxis ilegible por ejemplo: "\u00c9ric Tessier"                                                                                                   |

# Lectura del CSV

Para trabajar en nuestro proyecto, se nos ha asignado un archivo de tipo CSV, con el cual obtendremos los datos correspondientes para hacer las estadísticas y la población de la base de datos, sin embargo, debemos tomar en cuenta que en el lenguaje de programación que trabajamos, no tenemos un lector nativo para este tipo de archivos, por lo cual trabajaremos con una librería, la cual nos ayudará con la lectura del archivo, la librería es la siguiente

```scala
libraryDependencies += "com.github.tototoshi" %% "scala-csv" % "1.3.10"
```
Esta librería deberá ser incluida en el SBT de nuestro proyecto
Para trabajar con la librería, simplemente deberemos importar la misma con la siguiente línea de código
```scala
import com.github.tototoshi.csv.CSVReader 
```
Para poder leer el archivo dentro de nuestro IDE necesitaríamos una variable llamada reader, a la cual le asignaremos la lectura del archivo junto con la ruta del mismo, luego de eso deberemos cerrar la lectura del archivo
```scala
val reader = CSVReader.open(new File("/Users/diegojp/Downloads/movie_dataset 2.csv"))
val data: List[Map[String,String]]= {
  reader.allWithHeaders()
}
reader.close()
```
Recordemos que para poder trabajar de una manera correcta, el CSV debemos previamente haberlo visualizado para saber cómo trabajarlo y como tratar de solucionar los problemas que nos pueden causar, los cuales se pueden ver más adelante

# Análisis exploratorio
Para comprender, de mejor manera como trabajar de una manera correcta y efectiva los datos brindados por el archivo CSV, debemos hacer un análisis exploratorio, el cual nos ayudará a clasificar la información que tenemos para trabajarla de una mejor manera

Comenzamos por diferenciar las columnas del archivo y su tipo de dato general que contiene

Las columnas que nos podemos encontrar son las siguientes:
* columnas numéricas
* columnas tipo texto o no numéricas
* columnas tipo JSON

Luego de identificar el tipo de datos que contienen las columnas, empezaremos a trabajar con cada una de ellas

# Estadísticas Básicas
## Columnas numéricas
En este caso, para las columnas numéricas al encontrarnos con números que representan, en su mayoría de casos, valores con máximos y mínimos, podemos proceder a hacer operaciones con esto mismo, por lo cual debemos identificar las columnas numéricas que podamos utilizar para sacar su máximo, mínimo y promedio, hay algunas columnas en las cuales se pueden realizar estas operaciones pero hacerlas sería irrelevante, debido a que la información que tienen no nos sirve de mucho ya que tiene un contexto diferente, un ejemplo de este caso serían las columnas ID, las cuales simplemente cumplen con la función de almacenar un número identificativo para otras columnas, por lo cual no serviría de mucho sacar un máximo y un mínimo ya que no representa nada

Las siguientes columnas son con las que trabajaremos



En algunos casos, tendremos conflictos con algunas columnas, las cuales denominaremos columnas con casos especiales, eso quiere decir que estas columnas necesitan una solución específica para poderse trabajar debido a algún tipo de error que poseen

Por lo cual hemos diferenciado las columnas numéricas en dos, el primer caso será columnas, numéricas que no presentan problemas y el segundo caso serán columnas numéricas que presentan problemas

En primer lugar, empezaremos a trabajar con las columnas numéricas, que no presentan problemas debido a que es más fácil trabajar con esas columnas, ya que el método de trabajo con el cual podemos extraer el máximo, mínimo y promedio es el mismo para todas las columnas de este tipo de caso

Las columnas son las siguientes:
*budget
*popularity
*revenue
*vote_average
*runtime
*vote_count


Comenzaremos, encontrando el valor máximo de estas columnas, como hemos comentado anteriormente, este tipo de columnas se trabajan de igual manera para obtener sus datos, por lo cual todas mantendrán el mismo código, teniendo excepciones, como por ejemplo, si nos encontramos un tipo de dato entero, el cual deberá ser convertido a un tipo de dato decimal

Para obtener el valor máximo, simplemente debemos utilizar maxBy sin embargo, debemos considerar algo antes de explicar esto y es que debemos asignar una variable que contenga los datos de toda la columna para poder hacer operaciones con esto mismo, en mi caso, mi variable contiene dos tipos de datos de diferentes columnas, como son budget y original title, esto, debido a que yo quiero saber el valor máximo junto con el título original, al cual pertenece este valor, cabe recalcar que esto de aquí es meramente estético y no es necesario trabajar con original Title si no se requiere de esta manera


Para eso deberemos crear una variable con el nombre que se relacione a la columna que vayamos a trabajar junto con esto debemos asignar un mapeo que nos ayude obtener las columnas y si se desea trabajar con el título original, podríamos hacer un Match case que nos ayude a lo mismo
```scala
val budgetName = data.map(x => (x.get("budget"), x.get("original_title")) match {
  case (b, o) => (b.get.toDouble, o.get)
})
```

Si no se quiere trabajar con título original o alguna otra columna, simplemente aplicamos el siguiente código
```scala
val budget = data.flatMap(x => x.get("budget"))
```
Luego de hacer esto, podremos trabajar para obtener las estadísticas

### Valor máximo
Para obtener el valor máximo, simplemente deberemos trabajar con la función MaxBy la cual nos pedirán la posición de la tabla con la que queremos encontrar los valores máximos
```scala
 budgetName.maxBy(_._1)._1
```

### Valor mínimo
Para obtener el valor mínimo, simplemente debemos utilizar la función minBy Y hacemos la misma operación que haríamos con valor máximo, sin embargo, aquí habrá un cambio, esto debido a que muchas de estas tablas trabajan con valores que están en cero, los cuales afectarán al resultado esperado, por lo cual se puede trabajar de estas maneras

### Valor minimo contando 0
```scala
val minW0=budgetName.minBy(_._1)
```
### Valor minimo sin 0
```scala
val minBud=budgetName.filter(x => x ._1 != 0.0).minBy(_._1)
```
### Presupuesto
Para sacar el promedio de las tablas, simplemente debemos hacer dos cosas, la primera es sumar los valores de la columna y lo segundo es obtener el tamaño de esa columna, juntando estos dos datos y dividiéndolos, podremos obtener el promedio de la columna, sin embargo, consideremos que hay datos que contienen cero, el cual afecta al promedio por lo cual se deben hacer dos promedios, uno incluyendo el cero y el otro sin incluir el cero, la diferencia más notable es que en el promedio incluyendo el cero el tamaño será más grande a diferencia de no incluir el cero, la suma no se ve afectada por estos ceros, debido a que la suma de ceros no afecta el resultado

### Promedio Contando 0
```scala
  val sumBug0 = budget.map(x => x.toDouble).sum
  val promBug0=sumBug0 / budget.size
```
### Promedio sin 0
```scala
  val sumBug = budget.map(x=>x.toDouble).filter(x=>x != 0.0).sum
  val promBug=sumBug / budget.map(x => x.toDouble).count(x => x != 0.0)
```

Luego de aplicar el código para obtener el valor máximo, mínimo y promedio nos podemos dar cuenta que hay varias tablas en las que se puede aplicar el mismo código, simplemente cambiando el Get por la columna en la cual se desea trabajar

## Columnas que presentan problemas y la solución al problema
En este caso, la única columna que presentó problemas fuera de runtime, esto, debido al siguiente problema, recordemos que todos los datos del CSV deben ser convertidos a los datos que sean, esto debido a que el documento CSV es leído completamente como si fuera de tipo String, por lo cual nosotros debemos convertir los debidos datos de String a tipo de dato, decimal o entero, en el caso de esta columna al momento de convertir de tipo Strings a decimal ocurre un error esto es debido a que cuando se trata de transformar, hay filas las cuales no tienen ningún dato, o sea que están vacías por lo cual se tratan como si fueran enteras y no se convierten lo cual trae problemas ya que el convertir y realizar las operaciones. Ocurre un error llamado EmptyString, para solucionar este problema, simplemente debemos filtrar la columna, diciéndole que solo nos de los datos que contengan un “.”, esto para que no nos de datos vacíos o diferentes al formato en el que estamos transformando, de esta manera, esta columna habrá sido arreglada de su problema y se podrá trabajar correctamente con la misma, el código de la solución es el siguiente

```scala
val runtime = data.flatMap(x => x.get("runtime")).filter(_.contains(".")).map(x=>x.toDouble)
```
Después de esto podemos trabajar tranquilamente con el mismo código que hemos estado utilizando para obtener los valores en las columnas anteriores

## Datos de tipo texto o no numéricos
Para trabajar con este tipo de datos, debemos comprender lo siguiente, al no tener números con la escuela, realizar estadísticas, debemos agrupar los datos de tipo texto, qué quiere decir esto, que debemos agrupar los datos que tenemos por los que más se repiten o menos se repiten, con esto, conseguiremos tener nuevas estadísticas que nos ayudarán a visualizar y comparar datos entre las columnas de estos tipos

Las columnas de tipo texto son las siguientes
  *genres
  *original_language
  *status
  *director
  *Cast
El código que podemos aplicar a todas las columnas de tipo texto convencionales anteriormente es el siguiente
```scala
val genero = data.flatMap(x => x.get("genres"))
   .filter(_.nonEmpty)
   .flatMap(x=>x.split(" ").toList)
   .groupBy{
     case x=>x
   }.map{
   case x=>(x._1,x._2.size)
 }.toList.sortBy(_._2)
```
1. La función flatMap(x => x.get("genres")) extrae los valores de "genres" 
2. La función filter(_.nonEmpty) filtra los elementos vacíos en la lista resultante.
3. La función flatMap(x => x.split(" ").toList) divide los valores en la lista en subcadenas separadas por espacios y las combina en una sola lista.
4. La función groupBy agrupa los elementos de la lista por valor.
5. La función map toma el resultado de la función groupBy y crea una lista de parejas (texto, conteo), donde “texto” es un elemento único en la lista y "conteo" es el número de veces que aparece en la lista.
6. La función toList convierte el resultado de la función map en una lista.
7. Finalmente, la función sortBy(_._2) ordena la lista por el conteo de cada elemento en orden decreciente.

Si se quiere saber si hay datos vacíos o sin valores en estas columnas numéricas, simplemente se debe aplicar el siguiente código
```scala
val genresCount = {
    val genero = data.flatMap(x => x.get("genres")).flatMap(x => x.split(" ").toList)
    genero.groupBy {
      case genero => genero
    }.map {
      case genero => (genero._1, genero._2.size)
    }
  }
```
1. La función flatMap(x => x.get("genres")) extrae los valores de la propiedad "genres" de cada objeto en la lista "data" y los combina en una sola lista.
2. La función flatMap(x => x.split(" ").toList) divide los valores en la lista en subcadenas separadas por espacios y las combina en una sola lista.
3. La función groupBy agrupa los elementos de la lista por valor.
4. La función map toma el resultado de la función groupBy y crea una lista de tuplas (género, conteo), donde "género" es un elemento único en la lista y "conteo" es el número de veces que aparece en la lista.
En este código, "genero._1" se refiere al primer elemento de la tupla (género), mientras que "genero._2.size" se refiere al tamaño de la lista de valores asociados con ese género

## Datos de tipo texto dentro de un JSON
En algunas columnas de este CSV se pueden encontrar columnas que tienen datos con un formato de tipo Jason, recordemos que nosotros trabajamos con un lenguaje de programación diferente a Jason, por lo cual debemos aplicar alguna estrategia para poder trabajar este tipo de datos dentro de nuestro propio lenguaje de programación, sin problemas

La solución a considerar aquí es la siguiente, se deberá utilizar una librería que nos ayude con la implementación de los datos tipo Jason para trabajarlos, como si fueran datos normales y hacer su debido análisis, como lo hemos venido haciendo hasta el momento, para trabajarlo simplemente debemos trabajar con la siguiente librería
```scala
libraryDependencies += "com.typesafe.play" %% "play-json" % "2.9.3"

import play.api.libs.json._
```
Es una librería, nos ayudará con las columnas que tengan datos de tipo Jason, obteniendo la información de cada una de las columnas y transformándolas para que podamos utilizarlas sin ningún problema

Las columnas que tienen tipo de dato, Jason son pocas, pero debemos considerar que este tipo de dato está especialmente diseñado para almacenar volúmenes de información, por lo cual, cada fila de esta columna tiene mucha información, la cual podemos extraer gracias a esta librería, por lo cual debemos analizar qué es lo que contienen las columnas y las filas tipo JSON

Para trabajar con la información dentro de los Jason, simplemente se puede utilizar el siguiente código
```scala
val spoken_languages = data.flatMap(x => x.get("spoken_languages")).map(Json.parse).flatMap(_ \\ "name")
```
1. La función flatMap(x => x.get("spoken_languages")) extrae los valores de la propiedad "spoken_languages" de cada objeto en la lista "data" y los combina en una sola lista.
2. La función map(Json.parse) parse los valores de la lista a formato JSON.
3. La función flatMap(_ \ "name") extrae los valores de la propiedad "name" en cada objeto JSON en la lista.
En resumen, este código extrae los nombres de los lenguajes hablados en cada objeto en la lista "data" y los combina en una sola lista.

Sin embargo, para trabajar estadísticamente estos datos se debe hacer lo siguiente adaptando el código a continuación
```scala
val spokenGroupBy=spoken_languages.groupBy{
  case x => x
}.map {
  case x => (x._1, x._2.size)
}.toList.sortBy(_._2).reverse
```
Este código define una variable llamada "spokenGroupBy", que cuenta la frecuencia de cada lenguaje hablado en la lista "spoken_languages".
1. La función groupBy agrupa los elementos de la lista "spoken_languages" por valor.
2. La función map toma el resultado de la función groupBy y crea una lista de tuplas (lenguaje, conteo), donde "lenguaje" es un elemento único en la lista y "conteo" es el número de veces que aparece en la lista.
3. La función toList convierte la representación de agrupación en una lista.
4. La función sortBy ordena la lista en función del segundo elemento de cada tupla (conteo).
5. La función reverse invierte el orden de la lista, para que la tupla con el conteo más alto aparezca en primer lugar.
En resumen, este código cuenta la frecuencia de cada lenguaje hablado en la lista "spoken_languages" y los ordena en una lista de tuplas (lenguaje, conteo) en orden descendente.

Podemos trabajar de esa misma manera para conseguir datos mayores y menores, también podemos adjuntar más datos a una tabla para complementar la información

Sin embargo, este tipo de dato Jason tiene un problema con la columna, escribo la cual se ve afectada por las comillas simples y dobles que se llevan manejando en la misma, la cual llega a dar problemas debido a qué nos puede dar varios errores en nuestra salida, y a su vez esas " pueden interferir cuando hagamos la implementación en base de datos

La solución que hemos implementado es que a través de una función que nos permita acceder a Crew, vamos a reemplazar las comillas que se van presentando en casos particulares, para así tener una salida conforme y no tener problemas en la implementación de base de datos

El código que nos ayuda a solucionar nuestro problema es el siguiente
```scala
def funcion(original: String, patternsTR: List[(Regex, String, String)]) = {

  var txtOr = original
  for (p <- patternsTR) {
    for (m <- p._1.findAllIn(txtOr)) {
      val textOriginal = m
      val replacementText = m.replace(p._2, p._3)
      txtOr = txtOr.replace(textOriginal, replacementText)
    }
  }
  txtOr
}

val pattern: Regex = "(\\s\"(.*?)\",)".r
val pattern2: Regex = "([a-z]\\s\"(.*?)\"\\s*[A-Z])".r
val pattern3: Regex = "(:\\s'\"(.*?)',)".r

val patternsTR = List(
  (pattern2, "\"", "-u0022"),
  (pattern, "'", "-u0027"),
  (pattern3, "\"", "-u0022")
)

val crew = data
  .map(row => row("crew"))
  .map(funcion(_, patternsTR))
  .map(text => text.replace("'", "\""))
  .map(text => text.replace("-u0027", "'"))
  .map(text => text.replace("-u0022", "\\\""))
  .map(text => Try(Json.parse(text)))
```
1. Recorre la lista de patrones regulares y para cada uno, busca en el texto original todas las ocurrencias del patrón.
2. Para cada ocurrencia del patrón, se reemplaza una parte del texto original con un nuevo texto.
3. El texto resultante se guarda en la variable "txtOr".
Después de definir la función "funcion", se definen tres patrones regulares (pattern, pattern2, pattern3) y una lista de patrones llamada "patternsTR".
Luego, se aplica la función "funcion" a los datos de la columna "crew" en una tabla de datos.
La salida de la función se procesa para reemplazar valores específicos en el texto.
Finalmente, se convierte el texto resultante en un objeto JSON válido mediante la función Json.parse.

Luego de esto podremos trabajar sin problema alguno con los diferentes valores dentro del crew 

# Aplicación de gráficos
Luego de haber analizado, realizar operaciones básicas y demás, dentro de las columnas anteriores, llega el turno de aplicar gráficos para obtener una comparación más detallada de los mismos, por lo cual necesitaremos aplicar otra librería eso debido a qué nuestro lenguaje de programación no contienen activamente nada que nos ayude generar gráficos estadísticos con los datos que nos proporciona el CSV
La librería que utilizaremos es la siguiente
```scala
libraryDependencies += "io.github.cibotech" %% "evilplot" % "0.8.1"
```
Podemos aplicar gráficos a casi todo nuestro código que tenga estadísticas, las cuales hemos hecho anteriormente, sin embargo, debemos aplicar los gráficos para que sean comparativos y nos muestran información redundante

En este caso, se pueden aplicar diagramas de barras a las columnas de todos los casos, comenzaremos con las columnas de tipo numérico

## Gráficos en columnas de tipo numérico

Para aplicar el gráfico a las columnas de tipo numérico, debemos crear dos nuevas variables, la primera debe tener el código implementado para obtener el valor máximo y mínimo que implementaremos en el diagrama

Ejemplo de la implementación de lo antes mencionado es lo siguiente

Código para obtener valores máximos para la gráfica
```scala
val budgetTopMax= data.map(x => (x.get("budget"), x.get("original_title")) match {
  case (b, o) => (b.get.toDouble, o.get)
}).sortBy(_._1).reverse.take(5)
Este código es el mismo que hemos trabajado para obtener los valores en Budget sin embargo, agregamos unas nuevas sentencias que serán explicadas a continuación
```
1. Se aplica el método sortBy en el resultado de la transformación anterior, utilizando el primer elemento de la tupla (el presupuesto) como criterio de ordenación.
2. Se invoca el método reverse y se toma los 5 primeros elementos con take(5). Esto devuelve una lista con los 5 títulos originales y presupuestos más altos.

Para obtener el valor mínimo, simplemente quitaremos el método reverse
```scala
val budgetTopMin= data.map(x => (x.get("budget"), x.get("original_title")) match {
  case (b, o) => (b.get.toDouble, o.get)
}).distinctBy(_._1).sortBy(_._1).take(5)
```
En la columna de tipo de dato numérico, la generación de diagramas es similar, simplemente se puede cambiar ciertos datos y conservar el mismo código para generar un diagrama para todo
```scala
BarChart(revenueMax.map(_._1))
  .title("Las 5 Peliculas con mas recaudacion")
  .xAxis(revenueMax.map(_._2))
  .yAxis()
  .ybounds(1000000000)
  .frame()
  .yLabel("Valores")
  .render()
  .write(new File("/Users/diegojp/Desktop/diagms/Revenue/RevenueTopMax.png")
  )
```
```scala
BarChart(revenueMin.map(_._1))
  .title("Las 5 Peliculas con menos recaudacion")
  .xAxis(revenueMin.map(_._2))
  .yAxis()
  .ybounds(1)
  .frame()
  .yLabel("Valores")
  .render()
  .write(new File("/Users/diegojp/Desktop/diagms/Revenue/RevenueTopMin.png")
  )
```
Los gráficos generados son los siguientes
# Datos Numéricos
## Budget

![BudgetTopMax](https://user-images.githubusercontent.com/93013179/217515409-26142f37-9c8d-4046-bf74-818fbf80dbbd.png)
![BudgetTopMin](https://user-images.githubusercontent.com/93013179/217515503-6b0d3edf-b653-4b15-acf5-9993b5c4d191.png)

## Popularity

![PopularityTopMax](https://user-images.githubusercontent.com/93013179/217515665-c63213cd-1797-4b0a-948c-965c6d0f3da7.png)
![PopularityTopMin](https://user-images.githubusercontent.com/93013179/217515672-40bce78a-fbdf-411b-8d58-0735301bed6f.png)


## Revenue

![RevenueTopMax](https://user-images.githubusercontent.com/93013179/217515768-8b0bc05f-a55b-4962-a884-054c936f76eb.png)
![RevenueTopMin](https://user-images.githubusercontent.com/93013179/217515775-e702ab9b-333d-410f-9c88-9693c1dadab5.png)

## Vote
![VoteTopMax](https://user-images.githubusercontent.com/93013179/217515964-02fb3306-c3cf-4628-97a8-602c1eb57d55.png)
![VoteTopMin](https://user-images.githubusercontent.com/93013179/217515982-45f4a04f-8caa-4070-bfd6-eb75b806fc5d.png)

## RunTime

![RuntimeMax](https://user-images.githubusercontent.com/93013179/217516056-e3c739ea-65c4-489b-84a1-77a8dbcede1f.png)
![RuntimeMin](https://user-images.githubusercontent.com/93013179/217516062-36636029-5bd5-4f6e-9c6c-8a051aa85e85.png)

## Vote Count
![Vote-CountMax](https://user-images.githubusercontent.com/93013179/217516188-e960878e-99e5-461e-90f1-d0650879b091.png)
![Vote-CountMin](https://user-images.githubusercontent.com/93013179/217516194-14ae7dc6-c15b-43f8-81c9-6fe785b30aa6.png)


# Datos No Numéricos

## Genres

![Genres](https://user-images.githubusercontent.com/93013179/217516853-faae5a90-baf1-497a-aa22-9335168f549a.png)

## Original Language
![OriginalLanguage](https://user-images.githubusercontent.com/93013179/217519271-c8d1b164-0d5e-4d5b-8eb4-fc59a6c470b6.png)

## Status
![Status](https://user-images.githubusercontent.com/93013179/217519497-fa2c1548-ac37-4054-b570-184ea48edd0b.png)

## Director

![TopDirectorsMax](https://user-images.githubusercontent.com/93013179/217519598-b599ddae-08af-4d89-b467-18cbae531fbc.png)
![TopDirectorsMin](https://user-images.githubusercontent.com/93013179/217519603-365d7234-c0df-4709-8f02-db4fd5c0b7f7.png)

# Datos No Numéricos JSON

## spoken_languages
![Top5LenguajesHablados](https://user-images.githubusercontent.com/93013179/217520129-35b8ef34-b85d-4fa2-b574-9e9c12a94782.png)
![Top5LenguajesMenosHablados](https://user-images.githubusercontent.com/93013179/217520135-b0c3b367-c718-4302-aa98-47df6f0d08fe.png)


## Production_companies
![Top5Companias](https://user-images.githubusercontent.com/93013179/217520808-46292ece-99f1-4846-94da-af9ab9334483.png)
![Top5CompaniasMin](https://user-images.githubusercontent.com/93013179/217520816-9126e3eb-9f0e-4c63-916d-3c011885394a.png)


## Production_countries
![Top5PaisesP](https://user-images.githubusercontent.com/93013179/217521479-eb8d39ef-bafa-49be-ae48-f083a29c04c1.png)
![Top5PaisesPmin](https://user-images.githubusercontent.com/93013179/217521481-b010781a-1fcd-4326-ad07-474657031bd3.png)


## Department
![Top5Deparments](https://user-images.githubusercontent.com/93013179/217522515-d53c67fe-9adc-40e9-8473-c2f1e120cc30.png)
![Top5Deparmentsmin](https://user-images.githubusercontent.com/93013179/217522525-281416cb-223f-4d40-89a8-0cd3cdfb126d.png)



## Gender Crew
![Gender2](https://user-images.githubusercontent.com/93013179/217522567-b01d0254-ee09-429d-bde0-0746db6d36e2.png)
