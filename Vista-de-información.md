# Modelos de estructuras de datos estáticos
A continuación, se presenta la estructura de información que necesita La Universidad de los Alpes para ejecutar sus procesos correctamente. Para facilitar el entendimiento, se organizan las entidades y relaciones en vistas por proceso de negocio.
## Nomenclatura
En el documento, se utiliza la notación gráfica UML para construir un diagrama de estructuras estático. En la siguiente imagen se presenta la nomenclatura de los elementos y relaciones utilizados.
<img src="https://www.lucidchart.com/publicSegments/view/b142c7d6-e53d-408d-a872-c01607429f7f/image.png">

## Gestión académica
Las entidades para la gestión académica están centradas en el objeto **Programa**, del cual la Universidad de los Alpes tiene 23 instancias.
<img src="https://www.lucidchart.com/publicSegments/view/e847e097-df31-4df9-a753-e92912aa4b14/image.png">
### Admisiones
El proceso de admisión está definido por la entidad **Candidato**, una persona que se presenta a la Universidad de los Alpes para ser parte de un programa:
* El candidato se presenta dentro de un periodo específico
* Según los resultados de su examen de admisión, se define si es aceptado.
### Matrículas
El proceso de matrículas se define con la entidad **Matricula**, cada estudiante tiene múltiples mátriculas según la cantidad de semestres que se vincule a la Universidad de los Alpes:
* El costo de la matrícula se calcula a partir de la cantidad de entidades **CursoPeriodo** relacionadas.
### Títulos
Cuando un estudiante solicita una verificación a través del Sistema Títulos, según el **Programa** en el que esté registrado tendrá una lista de requisitos diferente. Adicionalmente, el **Currículo** del programa que le aplique al estudiante definirá los cursos obligatorios y complementarios que debió cursar para poder obtener un título.
Una vez se confirme que el estudiante cumple con todos los requisitos se modifica el *status* de activo a candidato a grado.
## Investigación y proyectos
Las actividades de investigación y proyectos están dirigidas por la entidad **Profesor**, quienes son responsables de realizar estas actividades en la Universidad de los Alpes.
<img src="https://www.lucidchart.com/publicSegments/view/13dea2ff-770d-4051-a537-452a968234b0/image.png">
Se contemplan cuatro actividades principales
* Publicación de **Artículo**s: Los cuales son medidos por la universidad con el factor de impacto y las citaciones.
* Participación en **Evento**s como congresos, seminarios y talleres.
* Asesoría a estudiantes de **Tesis**
* **Proyecto**s: Hace refencia a las consultorías especializadas e investigación aplicada. Además, se debe identificar los que son financiados por Colciencias, dado que van a tener unos requisitos especiales.

## Soporte de la universidad
La Universidad de los Alpes tiene otros procesos que debe realizar tipicamente, a continuación una muestra significativa de la información involucrada.
<img src="https://www.lucidchart.com/publicSegments/view/da9e685d-b663-4ee3-9df7-ec6e4c53f0b6/image.png">
### Contratación
Dentro del proceso de contratación de **Empleado**s se tienen en cuenta dos flujos:
* La contratación del personal **Administrativo** la hace directamente la oficina de Talento Humano con la aprobación de la oficina Financiera
* Por otro lado, la contratación de **Profesores** es responsabilidad de cada **Programa** con necesidades, cuando se toma una decisión se informa a la oficina de Talento Humano
Adicionalmente, existe la contración de **Personal de Apoyo** que siempre es temporal y aplica solamente para **Estudiante**s. 
### Evaluaciones
Las decisiones de aumentos salariales y promoción dentro de los escalafones del personal administrativo está dado por la **Evaluación de desempeño**. 
### Biblioteca
El proceso de **Préstamo** de **Libro**s a estudiantes, profesores y administrativos depende de las reglas de negocio que ha establecido la Universidad de los Alpes.