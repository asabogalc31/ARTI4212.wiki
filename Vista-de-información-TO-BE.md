# Modelos de estructuras de datos estáticos
A continuación, se presenta la estructura de información resaltando los conceptos y atributos nuevos que se requieren para satisfacer los motivadores de cambio de La Universidad de los Alpes. Para facilitar el entendimiento, se organizan las entidades y relaciones en vistas por proceso de negocio.
## Nomenclatura
En el documento, se utiliza la notación gráfica UML para construir un diagrama de estructuras estático. En la siguiente imagen se presenta la nomenclatura de los elementos y relaciones utilizados.

## Gestión académica
Las entidades para la gestión académica están centradas en el objeto **Programa**, del cual la Universidad de los Alpes tiene 23 instancias.
<img src="https://www.lucidchart.com/publicSegments/view/30b6e6aa-9963-4f2c-a647-6bf05919131f/image.png">
### Business Analytics
Los servicios de _inteligencia de negocio_ y _analytics_ requieren detalles sobre las matrículas que no se habían contemplado en la arquitectura de información inicial, para resolver algunas de las preguntas se incluyen los siguientes atributos y conceptos:
* Se quiere conocer cuántos estudiantes tienen **Apoyo Financiero** y cuál es el tipo más utilizado. También, el impacto que tiene cada tipo de Apoyo Financiero sobre las matrículas.
* Para poder ofrecer apoyo financiero de forma proactiva en el momento preciso, cuando un estudiante no ha realizado el pago y se acerca la fecha límite. 
* Se espera identificar cuáles **Descuento**s se aplican a las matrículas y qué valor representan a la universidad.
* Se incluye el atributo devolución para identificar cuántas matrículas se cancelan y son restituidas.
* Uno de los reportes con mayor impacto es la comparación entre el costo de materias inscritas y el pago realizado por el estudiante, el objetivo es que las áreas encargadas oportunamente realicen la gestión necesaria para que ambos valores sean iguales.
### Retention and Student Success
Una de las principales preocupaciones de la Universidad de los Alpes es graduar exitosamente a sus estudiantes, entonces se estableción una estrategia de crear un sistema de **Consejeria** para apoyar los estudiantes en riesgo y se requiere dar seguimiento a la siguiente información que no se había tenido en cuenta:
* Nivel de cumplimiento al currículo
* Nivel de absentismo, calculado desde la asistencia a los cursos inscrito en sus matrículas.
* Hallazgos de pares
* Si tiene problemas financieros, responsabilidades familiares o condiciones médicas.
### MOOCs (Massive Open Online Courses)
Teniendo en cuenta que los estudiantes de los cursos masivos pueden homologar los créditos en algún programa de la universidad se incluyen los MOOCs entre los currículos.
## Investigación y proyectos
Las actividades de investigación y proyectos están dirigidas por la entidad **Profesor**, quienes son responsables de realizar estas actividades en la Universidad de los Alpes.

## Soporte de la universidad
