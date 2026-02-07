# Entrega-DataProject-LogicaConsultasSQL
# 📊 Proyecto SQL – Base de Datos Shakila

## 1️⃣ Introducción al proyecto

En este proyecto se trabaja con la base de datos **Shakila**, con el objetivo de practicar consultas SQL y mejorar la comprensión de cómo se relacionan distintas tablas dentro de una base de datos relacional. A lo largo del proyecto se resuelven varias consultas utilizando SQL y se analizan los resultados obtenidos para comprobar que tienen sentido.

---

## 2️⃣ Carga y exploración de la base de datos

El proyecto comienza importando la base de datos **Shakila** en DBeaver. Para ello, se creó una nueva base de datos en **PostgreSQL** y se importó el archivo SQL proporcionado.

Una vez importados los datos, se dedicó tiempo a explorar la base de datos antes de empezar con las consultas. Se revisaron las tablas disponibles, sus columnas y los tipos de datos. Además, se utilizó la opción **View Diagram** sobre el esquema *public* para visualizar gráficamente las relaciones entre las tablas, lo que ayudó a entender cómo se conectan entre sí y qué claves se utilizan.
Por ejemplo, se observó que la tabla film contiene la información principal de las películas, mientras que otras tablas como actor, category o inventory se relacionan con ella a través de tablas intermedias. También se analizó cómo los clientes y los alquileres están conectados mediante las tablas customer, rental y payment, lo que resulta clave para muchas de las consultas propuestas.
Esta fase de exploración fue importante para decidir qué tablas utilizar en cada consulta y qué tipo de JOIN aplicar en cada caso, asegurando que los resultados obtenidos fueran coherentes con lo que se pedía en el enunciado.
Esta exploración previa fue importante para saber qué tablas utilizar en cada consulta y cómo relacionarlas correctamente.

---

## 3️⃣ Preparación del entorno de trabajo

Después de analizar la estructura de la base de datos, se creó un nuevo **script SQL** en DBeaver para empezar a trabajar con las consultas.
Antes de ejecutar cualquier consulta, se comprobó que:

* El script estuviera asociado a la base de datos correcta (*Shakila*).
* El lenguaje del script fuera **PostgreSQL**.
* La conexión activa fuera la adecuada.

Esto evita errores y asegura que las consultas se ejecuten sobre la base de datos correcta.

---
## 4️⃣ Desarrollo de las consultas SQL

Las consultas solicitadas se resolvieron de forma individual y se guardaron todas en un único archivo SQL. Cada consulta está identificada con su número y el enunciado correspondiente como comentario.
Durante este proceso, no solo se comprobó que las consultas funcionaran, sino que también se revisaron los resultados obtenidos para asegurar que fueran coherentes con lo que se pedía en cada caso. En las consultas más complejas, se añadieron comentarios para facilitar la comprensión del código.

---

## 5️⃣ Análisis de resultados y conclusiones

Una vez ejecutadas las consultas, se analizaron los resultados para entender mejor la información que devuelve la base de datos. Este análisis permitió comprobar cómo se almacenan los datos, cómo se relacionan entre sí y qué tipo de información se puede extraer mediante SQL.
El proyecto ayuda a reforzar conceptos clave como el uso de filtros, agregaciones y relaciones entre tablas, así como la importancia de elegir correctamente los JOINs y validar siempre los resultados obtenidos.

---

## 📁 Estructura del repositorio

* README.md → Explicación del proyecto y del proceso seguido.
* entrega.sql → Archivo con todas las consultas SQL resueltas y comentadas.
* Esquema de la base de datos → Diagrama de la BBDD Shakila.

---


## ✒️ Autor

Proyecto realizado por Ferran López con fines académicos.


Muestra los nombres de todas las películas con una clasificación por edades de ‘Rʼ.
 Encuentra los nombres de los actores que tengan un “actor_idˮ entre 30 
y 40.
Obtén las películas cuyo idioma coincide con el idioma original.
Ordena las películas por duración de forma ascendente.
 Encuentra el nombre y apellido de los actores que tengan ‘Allenʼ en su 
apellido.
 Encuentra la cantidad total de películas en cada clasificación de la tabla 
“filmˮ y muestra la clasificación junto con el recuento.
 Encuentra el título de todas las películas que son ‘PG13ʼ o tienen una 
duración mayor a 3 horas en la tabla film.
 Encuentra la variabilidad de lo que costaría reemplazar las películas.
 Encuentra la mayor y menor duración de una película de nuestra BBDD.
 Encuentra lo que costó el antepenúltimo alquiler ordenado por día.
 Encuentra el título de las películas en la tabla “filmˮ que no sean ni ‘NC
17ʼ ni ‘Gʼ en cuanto a su clasificación.
 Encuentra el promedio de duración de las películas para cada 
clasificación de la tabla film y muestra la clasificación junto con el 
promedio de duración.
 Encuentra el título de todas las películas que tengan una duración mayor 
a 180 minutos.
 ¿Cuánto dinero ha generado en total la empresa?
Muestra los 10 clientes con mayor valor de id.
 Encuentra el nombre y apellido de los actores que aparecen en la 
película con título ‘Egg Igbyʼ.
1
DataProject: LógicaConsultasSQL
 Selecciona todos los nombres de las películas únicos.
 Encuentra el título de las películas que son comedias y tienen una 
duración mayor a 180 minutos en la tabla “filmˮ.
 Encuentra las categorías de películas que tienen un promedio de 
duración superior a 110 minutos y muestra el nombre de la categoría 
junto con el promedio de duración.
 ¿Cuál es la media de duración del alquiler de las películas?
Crea una columna con el nombre y apellidos de todos los actores y 
actrices.
Números de alquiler por día, ordenados por cantidad de alquiler de 
forma descendente.
 Encuentra las películas con una duración superior al promedio.
Averigua el número de alquileres registrados por mes.
 Encuentra el promedio, la desviación estándar y varianza del total 
pagado.
 ¿Qué películas se alquilan por encima del precio medio?
Muestra el id de los actores que hayan participado en más de 40 
películas.
Obtener todas las películas y, si están disponibles en el inventario, 
mostrar la cantidad disponible.
Obtener los actores y el número de películas en las que ha actuado.
Obtener todas las películas y mostrar los actores que han actuado en 
ellas, incluso si algunas películas no tienen actores asociados.
Obtener todos los actores y mostrar las películas en las que han 
actuado, incluso si algunos actores no han actuado en ninguna película.
Obtener todas las películas que tenemos y todos los registros de 
alquiler.
 Encuentra los 5 clientes que más dinero se hayan gastado con nosotros.
 Selecciona todos los actores cuyo primer nombre es 'Johnny'.
 Renombra la columna “first_nameˮ como Nombre y “last_nameˮ como 
Apellido.
2
DataProject: LógicaConsultasSQL
 Encuentra el ID del actor más bajo y más alto en la tabla actor.
Cuenta cuántos actores hay en la tabla “actorˮ.
 Selecciona todos los actores y ordénalos por apellido en orden 
ascendente.
 Selecciona las primeras 5 películas de la tabla “filmˮ.
Agrupa los actores por su nombre y cuenta cuántos actores tienen el 
mismo nombre. ¿Cuál es el nombre más repetido?
 Encuentra todos los alquileres y los nombres de los clientes que los 
realizaron.
Muestra todos los clientes y sus alquileres si existen, incluyendo 
aquellos que no tienen alquileres.
 Realiza un CROSS JOIN entre las tablas film y category. ¿Aporta valor 
esta consulta? ¿Por qué? Deja después de la consulta la contestación.
 Encuentra los actores que han participado en películas de la categoría 
'Action'.
 Encuentra todos los actores que no han participado en películas.
 Selecciona el nombre de los actores y la cantidad de películas en las 
que han participado.
Crea una vista llamada “actor_num_peliculasˮ que muestre los nombres 
de los actores y el número de películas en las que han participado.
Calcula el número total de alquileres realizados por cada cliente.
Calcula la duración total de las películas en la categoría 'Action'.
Crea una tabla temporal llamada “cliente_rentas_temporalˮ para 
almacenar el total de alquileres por cliente.
Crea una tabla temporal llamada “peliculas_alquiladasˮ que almacene las 
películas que han sido alquiladas al menos 10 veces.
 Encuentra el título de las películas que han sido alquiladas por el cliente 
con el nombre ‘Tammy Sandersʼ y que aún no se han devuelto. Ordena 
los resultados alfabéticamente por título de película.
 Encuentra los nombres de los actores que han actuado en al menos una 
película que pertenece a la categoría ‘Sci-Fiʼ. Ordena los resultados 
alfabéticamente por apellido.
3
DataProject: LógicaConsultasSQL
 Encuentra el nombre y apellido de los actores que han actuado en 
películas que se alquilaron después de que la película ‘Spartacus 
Cheaperʼ se alquilara por primera vez. Ordena los resultados 
alfabéticamente por apellido.
 Encuentra el nombre y apellido de los actores que no han actuado en 
ninguna película de la categoría ‘Musicʼ.
 Encuentra el título de todas las películas que fueron alquiladas por más 
de 8 días.
 Encuentra el título de todas las películas que son de la misma categoría 
que ‘Animationʼ.
 Encuentra los nombres de las películas que tienen la misma duración 
que la película con el título ‘Dancing Feverʼ. Ordena los resultados 
alfabéticamente por título de película.
 Encuentra los nombres de los clientes que han alquilado al menos 7 
películas distintas. Ordena los resultados alfabéticamente por apellido.
 Encuentra la cantidad total de películas alquiladas por categoría y 
muestra el nombre de la categoría junto con el recuento de alquileres.
 Encuentra el número de películas por categoría estrenadas en 2006.
Obtén todas las combinaciones posibles de trabajadores con las tiendas 
que tenemos.
 Encuentra la cantidad total de películas alquiladas por cada cliente y 
muestra el ID del cliente, su nombre y apellido junto con la cantidad de 
películas alquiladas.
4
DataProject: LógicaConsultasSQL
