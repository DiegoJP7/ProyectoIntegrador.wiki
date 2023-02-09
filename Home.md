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

# Limpieza 
## Columna Cast

Analizaremos la columna cast y le haremos una limpieza, la columna Cast contiene datos de los actores que han actuado en una película, están dentro de un formato String, sin embargo, hay un problema notable, el problema es que no tenemos un-notable que nos ayude a separar el nombre de los actores, por lo cual simplemente tendremos una fila con todos los actores, pero sin un del imitador que nos ayude a distinguir la cantidad de actores debido a qué al no tener un.-estamos hablando de una sola línea de texto

<img width="1552" alt="image" src="https://user-images.githubusercontent.com/93013179/217841806-e43224a0-9bc2-47c2-ae05-e23234a4a564.png">

## Solución

Para poder solucionar el problema de la columna Cast deberemos trabajar con un servicio externo, ese servicio se llama Meaning Cloud, el cual nos ayudará con el proceso de detección de los miembros de Cast para clasificarlos de mejor manera, ese servicio es gratuito en parte, nos brinda una API Key la cual usaremos en nuestro IDE para poder solucionar el problema de una mejor manera, cabe recalcar que este servicio funciona por número de solicitudes, es decir, qué le tendremos que enviar cierto número de solicitudes limitadas, y el tiempo de respuesta también es menor, por lo cual analizar las 4803 filas nos llevará bastante tiempo, por lo cual hay que analizar de manera correcta nuestro código, ya que si presenta algún error solo se mostrará después de haber mandado la solicitudes de texto al servicio externo, sin embargo, podemos solucionar ese problema haciendo un take
Eso también nos limita a trabajar con la columna Cast, podemos sacar gráficos sin embargo, este proceso puede ser muy tardado y cada ejecución gastaría nuestros intentos limitados, por lo que también se ha ingeniado una manera de trabajar con Cast sin usar ese servicio externo

Debemos importar el siguiente código a nuestro proyecto, el cual nos ayudará a conectarnos con el servicio externo que hemos estado utilizando para poder purificar la columna Cast, este de aquí funcionará con nuestra llave proporcionada por el servicio una vez nos registremos, recordado que tenemos intentos limitados y una velocidad reducida al ser una versión gratuita
```scala
 def actorsNames(dataRaw: String): Option[String] = {
    val response: Response = requests
      .post("http://api.meaningcloud.com/topics-2.0",
        data = Map("key" -> "4c3a20ef3efdfbf831ed7c77088f5e58",
          "lang" -> "en",
          "txt" -> dataRaw,
          "tt" -> "e"),
        headers = Map("content-type" -> "application/x-www-form-urlencoded"))
    Thread.sleep(500)
    if(response.statusCode == 200) {
      Option(response.text)
    } else
      Option.empty
  }
```
<img width="531" alt="image" src="https://user-images.githubusercontent.com/93013179/217842014-a1f0620c-63e5-4076-910e-480e84022bea.png">

# Columna Director y Cast
La columna director y Cast tienen un problema debido a una codificación, la cual debe ser incluida para solucionar este problema, el problema consiste en que algunos nombres de directores y miembros de casas están en un formato de visualización diferente, el cual hace que se representen con valores y caracteres extraños, este tipo de caracteres son conocidos como unicode, para solucionar este problema no se debe recurrir a un servicio externo, como ya lo hemos hecho con CAST, ya que podemos trabajarlo sin problemas dentro de el lenguaje de programación con un código que nos ayudará con este problema

"\u00c9ric Tessier"

### Solución
![image](https://user-images.githubusercontent.com/93013179/217842440-10cc4a99-cea7-447b-b296-a0d0a96c13e2.png)
.map(StringContext.processEscapes): La función map se utiliza para transformar cada elemento en la colección. En este caso, se utiliza el método processEscapes de la clase StringContext para procesar caracteres de escape en cada elemento.
.distinct: La función distinct se utiliza para quitar los valores duplicados en la colección resultante.
.sorted: La función sorted se utiliza para ordenar los valores en la colección en orden alfabético.

## Columna Crew
Crew tiene un problema con el tipo de formato que está dentro de sus filas, este formato es de tipo Jason, por lo cual el problema relacionado con Crew son las comillas simples y las Comillas, dobles que puede haber dentro del bloque de Jasons que se encuentra en esta columna, esto es un problema al momento de procesar información de Crew, ya que el IDE puede tomar mal los datos y producir errores en su salida, este problema hace que no podamos procesar los datos de crew tanto para sacar analíticas de sus datos Como para poblar una base de datos, la solución más directa sería reemplazar todos estos casos por algo más compatible y que el lenguaje de programación no tenga problemas en detectar, esto quiere decir que vamos a estar reemplazando los problemas que tenga el Jason con el uso de comillas

Solución
```scala
val pattern: Regex = "(\\s\"(.*?)\",)".r
  val pattern2: Regex = "([a-z]\\s\"(.*?)\"\\s*[A-Z])".r
  val pattern3: Regex = "(:\\s'\"(.*?)',)".r

  val patternsTR = List(
    (pattern2, "\"", "-u0022"),
    (pattern, "'", "-u0027"),
    (pattern3, "\"", "-u0022")
  )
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
```

val patternsTR = List((pattern2, "\"", "-u0022"), (pattern, "'", "-u0027"), (pattern3, "\"", "-u0022")) define una lista de tuplas que contienen cada una de las expresiones regulares, el carácter a buscar y el carácter de reemplazo correspondiente.
La función funcion toma como entrada una cadena de texto original y la lista de tuplas definida anteriormente.
Dentro de la función, se utiliza un bucle for para iterar sobre cada una de las tuplas en la lista patternsTR.
Dentro de este bucle for, se utiliza otro bucle for para buscar todas las ocurrencias del patrón en la cadena de texto original.
Para cada ocurrencia encontrada, se reemplaza el patrón por el carácter de reemplazo correspondiente.
Al final del bucle, la cadena de texto original se actualiza con los reemplazos realizados.
La función devuelve la cadena de texto resultante después de realizar todos los reemplazos.

# Trabajo con Base de datos 

## Conexión con Base de Datos

Ya que estamos trabajando en conjunto con la base de datos, debemos enviar información a la misma a través de sentencias, pero en primer lugar, debemos establecer la conexión con la base de datos a través de nuestro lenguaje de programación, para realizar eso no hay nada que podamos hacer de forma nativa, sin embargo, podemos utilizar librerías que nos ayuden a conectar nuestra base de datos con nuestro programa

![image](https://user-images.githubusercontent.com/93013179/217843130-860b8a61-c061-4329-8472-b540a9f5acf8.png)
Buscaremos la siguiente librería para poder conectar nuestra base de datos a nuestro IDE, además de eso utilizaremos la siguiente sentencia para conectarnos a la base de datos que nosotros hayamos creado previamente, esto debe ser una base de datos creada en el programa MySQL

Debemos colocar nuestra clave específicamente donde está la palabra clave, además de cambiar la ubicación de la base de datos, en el caso de que se vaya a trabajar por cuenta propia, debido a que esta base de datos está localizada, de forma local dentro de una computadora, por la cual, sin la misma será imposible acceder a esta base de datos de forma remota

# Creación de Tablas Base de Datos
Para insertar datos en nuestra base de datos, primeramente debemos crear tablas, las cuales almacenarán estas mismas, por lo cual tenemos dos opciones a considerar, la primera es crear las tablas desde nuestro administrador de base de datos o lo podremos hacer mediante sentencias dentro de nuestro lenguaje de programación, cualquiera de las dos opciones son válidas, en mi preferencia yo he elegido por crear las tablas directamente desde mi administrador de base de datos, sin embargo, también se puede hacer desde nuestro lenguaje de programación, y no es tan difícil como pareciera\
![image](https://user-images.githubusercontent.com/93013179/217843262-4e371283-3b45-4f65-8484-3af2c660d4cf.png)

Para la creación de la tabla, simplemente debemos colocar las instancias con los valores correspondientes a los que van a tener las tablas, habrá que identificar de manera correcta el tipo de dato que se va a insertar en cada columna, utilizamos la sentencia Drop table porque cada vez que queramos ingresar nueva información debemos eliminar y volver a crear la tabla para vaciar sus datos y que así no tenga problemas de duplicación

![image](https://user-images.githubusercontent.com/93013179/217843307-0b5cc673-e873-4d11-b690-a36d4e3904b2.png)

Esto sería la manera de insertar y crear una tabla en nuestro lenguaje de programación que hemos venido trabajando, esto obviamente con ayuda de librerías, que ya las hemos venido repasando y una sentencia es extra

# Insertar Datos Base de Datos
Para comenzar a insertar los datos en nuestra tabla ya creada, debemos tener en cuenta que hemos desarrollado varias opciones para hacerlo según nos convenga, hay tres opciones para insertar los datos

### Inserción por lenguaje de programación
Esta opción, básicamente lo que nos permite hacer es insertar los datos directamente del CSV en el que trabajamos a nuestra base de datos a través de algunas sentencias hechas en nuestro lenguaje de programación, eso quiere decir que nosotros solo necesitamos configurar de manera correcta los datos que vayan a ingresar y ejecutar el programa
![image](https://user-images.githubusercontent.com/93013179/217843454-a4fbc4dd-93a7-4267-80a1-db226b24c57f.png)

![image](https://user-images.githubusercontent.com/93013179/217843485-59210b12-74de-4471-9083-8698ea5e5c0a.png)

Después de esto tendremos nuestro código a la izquierda, el cual nos ayudará a procesar la información de nuestro CSV para insertarlo directamente en las tablas, en este caso, le estamos mandando las filas y columnas, a las cuales van a pertenecer cada posición en la dispersión de datos, por lo cual, nuestra creación de base de datos debe ser idéntica a lo que le vamos a mandar, en cambio, en el lado de arriba tenemos nuestra sentencia SQL Insert Into la cual nos ayudará a ingresar los datos dentro de nuestras tablas en nuestra base de datos previamente creadas, esto tiene que ser idéntico al nombre que tenemos en las columnas creadas en nuestra base de datos, debido a que si no coincide el nombre de la columna con el nombre que estamos poniendo en nuestro código, saldrá un error diciendo que no encuentra tal tabla dentro de nuestra base de datos

### Inserción por Script Generado
Esta opción genera un script. SQL, el cual tiene la sentencias para crear e insertar todos los datos que le hayamos proporcionado para nuestra base de datos, la ventaja de esto es que podemos tener nuestra sentencia guardada en un documento gracias a el código que vamos a ver a continuación, el cual nos ayuda a crear un archivo que contenga la sentencias SQL, las cuales ejecutaremos en nuestro programa de base de datos y necesidad de introducirlos por lenguaje de programación como el anterior caso

![image](https://user-images.githubusercontent.com/93013179/217843605-40dd0a0d-cd5c-4258-be9b-b09047eaaf41.png)
![image](https://user-images.githubusercontent.com/93013179/217843633-e3e3e1d4-23a5-496e-8045-e4be2c2a92cf.png)

### Inserción por CVS
La selección por CSV se hace directamente en el programa de base de datos, a través de una herramienta nativa, lo que nosotros haremos es generar el CSV limpio y con las columnas que queramos insertar en nuestra base de datos, este método es muy práctico, ya que genera el CSV, el cual, al ser importado a la base de datos se hará de una manera más sencilla y práctica, teniendo más opciones de importación y eligiendo otras configuraciones, que no podríamos hacerlo por medio de los scripts y la inserción directa por el lenguaje de programación

![image](https://user-images.githubusercontent.com/93013179/217843763-c5bae909-3d76-48f0-990e-b2c1d9d7b4f2.png)
Para realizar el CSV primero que nada deberemos elegir la columna o las columnas que queramos utilizar para nuestro nuevo CSV, dependiendo de las columnas que vayamos a utilizar, debemos tomar en cuenta los problemas de limpieza que nos han dado anteriormente si es que existen, debemos tomar en cuenta también su tipo de dato y más variables, en mi caso yo quiero un CSV que tenga cuatro columnas y para cada una, dependiendo de las necesidades, he puesto su sentencia adecuada

![image](https://user-images.githubusercontent.com/93013179/217843916-1809cce3-513c-4810-9253-e58c981190ed.png)

Utilizaremos este código para guardar nuestro CSV con las tablas que queramos, de esta manera lo podremos importar sin ningún problema en nuestra base de datos

# Resultados 
Insert Into y Script

# Insert CSV

![image](https://user-images.githubusercontent.com/93013179/217844096-68160f60-b484-4458-ace4-b9544028670a.png)

![image](https://user-images.githubusercontent.com/93013179/217844125-1ff52757-96a9-4817-9a48-10c53aa33beb.png)

![image](https://user-images.githubusercontent.com/93013179/217844156-eabc4bff-9df6-4a14-9c54-a7f4f73cb1f3.png)
