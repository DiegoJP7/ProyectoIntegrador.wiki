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

# Análisis de datos en columnas numéricas
## Estadísticas Básicas
## Presupuesto

```scala
println("Presupuesto")
  //
  val budget=data.flatMap(x=>x.get("budget"))
  val budgetName=data.map(x=>(x.get("budget"),x.get("original_title"))match {
    case (b,o)=>(b.get.toDouble,o.get)
  })
  val sumBug=budget.map(x=>x.toDouble).sum
```
### Presupuesto mas alto
```scala
println("Presupuesto mas alto:")
  println(budgetName.maxBy(_._1)._2+" // "+ budgetName.maxBy(_._1)._1+"\n")
```
### Promedio
```scala
  println(sumBug/budget.size+"\n")
```
### Presupuesto mas bajo
```scala
println(budgetName.minBy(_._1)._2.filter(x=>x != 0) +" // "+ budget.map(x=>x.toDouble).filter(x=>x != 0).min+"\n")
```



## ID
```scala
val id=data.flatMap(x=>x.get("id"))
  val idName=data.map(x=>(x.get("id"),x.get("original_title"))match {
    case (i,o)=>(i.get.toInt,o.get)
  })
  val sumID=id.map(x=>x.toDouble).sum
```

### ID mas alto
```scala
  println(idName.maxBy(_._1)._2+" // "+ idName.maxBy(_._1)._1+"\n")
```

### Promedio
```scala
  println(sumID/id.size+"\n")
```

### ID mas bajo
```scala
  println(idName.minBy(_._1)._2+" // "+ idName.minBy(_._1)._1+"\n")
```



## Popularidad
```scala
  val pupularity=data.flatMap(x=>x.get("popularity"))
  val popularityName=data.map(x=>(x.get("popularity"),x.get("original_title"))match {
    case (p,o)=>(p.get.toDouble,o.get)
  })
  val sumPop=pupularity.map(x=>x.toDouble).sum
```

### Popularidad mas alto
```scala
  println(popularityName.maxBy(_._1)._2 +" // "+ popularityName.maxBy(_._1)._1+"\n")
```

### Promedio
```scala
  println(sumPop/pupularity.size+"\n")
```

### Popularidad mas bajo
```scala
 println(popularityName.minBy(_._1)._2.filter(x=>x != 0) +" // "+ pupularity.map(x=>x.toDouble).filter(x=>x != 0).min+"\n")
```



## Titulo
```scala
//codigo aqui
```

### ...... mas alto
```scala
//codigo aqui
```

### Promedio
```scala
//codigo aqui
```

###..... mas bajo

```scala
//codigo aqui
```

# Diagramas Analíticos

## Datos Numéricos
#### Budget
![Budget](https://user-images.githubusercontent.com/93013179/216453271-2e6586b0-7d94-40b1-881c-393e7cf4ceb0.png)
#### Popularity
![Popularity](https://user-images.githubusercontent.com/93013179/216453275-fb0cfd08-81c7-4fbc-bb64-6881a7ad3e2c.png)
#### Revenue
![Revenue](https://user-images.githubusercontent.com/93013179/216453277-ccb3ef70-086e-4a73-bc26-00abbd86fa0c.png)
####
![Taller](https://user-images.githubusercontent.com/93013179/216453281-31dcc23d-3204-4258-a1f6-904567e3a91e.png)
#### Vote Count
![Vote-Count](https://user-images.githubusercontent.com/93013179/216453283-cc2cda96-c592-48ec-8235-42f22bb2d7fc.png)
#### Vote
![Vote](https://user-images.githubusercontent.com/93013179/216453286-c1c4b2de-137f-4c96-a8cc-a5aeaeb2ce07.png)
#### Directors
![Directors](https://user-images.githubusercontent.com/93013179/216453524-b1818832-14a4-4e0a-b7b8-bd461c09cb96.png)

## Datos No Numericos
#### Generos de Crew
![Gender2](https://user-images.githubusercontent.com/93013179/216453528-f0febce0-d628-4e6a-a43b-0e2054cf2c6e.png)
#### Generos de Películas
![Genres](https://user-images.githubusercontent.com/93013179/216453531-389e61c4-f914-44ac-be6f-a358c67d0513.png)
#### Status de las películas
![Status](https://user-images.githubusercontent.com/93013179/216453536-6c0d666c-15ac-41d2-83ee-93395a8c854c.png)
#### Top 5 Companias Productoras
![Top5Companias](https://user-images.githubusercontent.com/93013179/216453537-bcac4765-1ae2-4ac4-8875-ee8c5742d55c.png)
#### Top 5 Departamentos de Crew
![Top5Deparments](https://user-images.githubusercontent.com/93013179/216453542-b1926900-4d5c-4f41-b7f2-d342fdfdbce6.png)
#### Top 5 Lenguajes Hablados
![Top5LenguajesHablados](https://user-images.githubusercontent.com/93013179/216453544-b5f1db48-98ec-472a-b535-fbe0bf877bc7.png)
#### Top 5 PaisesProductores
![Top5PaisesP](https://user-images.githubusercontent.com/93013179/216453547-c6cc2856-4649-4756-872e-3b47443b1d6f.png)
#### Años de lanzamiento de películas
![Years](https://user-images.githubusercontent.com/93013179/216453551-6c54fde6-0fd9-414b-84b2-7460c6bb0cb2.png)
