<h1>Modelos de estructuras de datos estáticos</h1>
A continuación, se presenta la estructura de información resaltando los conceptos y atributos nuevos que se requieren para satisfacer los motivadores de cambio de La Universidad de los Alpes. Para facilitar el entendimiento, se organizan las entidades y relaciones en vistas por proceso de negocio.
<h2>Nomenclatura</h2>
En el documento, se utiliza la notación gráfica UML para construir un diagrama de estructuras estático. En la siguiente imagen se presenta la nomenclatura de los elementos y relaciones utilizados.
<img src="https://www.lucidchart.com/publicSegments/view/58407219-5720-4bf9-b93a-4c11d814b78e/image.png">
<h2>Gestión académica</h2>
Las entidades para la gestión académica están centradas en el objeto <b>Programa</b>, del cual la Universidad de los Alpes tiene 23 instancias.
<img src="https://www.lucidchart.com/publicSegments/view/6287aaa7-ddf3-40b9-88f3-e2023cdd0189/image.png">
<h3>Business Analytics</h3>
Los servicios de <i>inteligencia de negocio</i> y <i>analytics</i> requieren detalles sobre las matrículas que no se habían contemplado en la arquitectura de información inicial, para resolver algunas de las preguntas se incluyen los siguientes atributos y conceptos:
<ul>
<li>Se quiere conocer cuántos estudiantes tienen <b>Apoyo Financiero</b> y cuál es el tipo más utilizado. También, el impacto que tiene cada tipo de Apoyo Financiero sobre las matrículas.</li>
<li>Para poder ofrecer apoyo financiero de forma proactiva en el momento preciso, cuando un estudiante no ha realizado el pago y se acerca la fecha límite.</li>
<li>Se espera identificar cuáles <b>Descuento</b>s se aplican a las matrículas y qué valor representan a la universidad.</li>
<li>Se incluye el atributo devolución para identificar cuántas matrículas se cancelan y son restituidas.</li>
<li>Uno de los reportes con mayor impacto es la comparación entre el costo de materias inscritas y el pago realizado por el estudiante, el objetivo es que las áreas encargadas oportunamente realicen la gestión necesaria para que ambos valores sean iguales.</li>
</ul>
<h3>Retention and Student Success</h3>
Una de las principales preocupaciones de la Universidad de los Alpes es graduar exitosamente a sus estudiantes, entonces se estableción una estrategia de crear un sistema de <b>Consejeria</b> para apoyar los estudiantes en riesgo y se requiere dar seguimiento a la siguiente información que no se había tenido en cuenta:
<ul>
<li>Nivel de cumplimiento al currículo</li>
<li>Nivel de absentismo, calculado desde la asistencia a los cursos inscrito en sus matrículas.</li>
<li>Hallazgos de pares</li>
<li>Si tiene problemas financieros, responsabilidades familiares o condiciones médicas.</li>
</ul>
<h3>MOOCs (Massive Open Online Courses)</h3>
Teniendo en cuenta que los estudiantes de los cursos masivos pueden homologar los créditos en algún programa de la universidad se incluyen los MOOCs entre los currículos.
<h2>Investigación y proyectos</h2>
Las actividades de investigación y proyectos están dirigidas por la entidad <b>Profesor</b>, quienes son responsables de realizar estas actividades en la Universidad de los Alpes. No hay cambios con las iniciativas valoradas por la universidad.
<img src="https://www.lucidchart.com/publicSegments/view/f7046e53-3a56-491b-9c25-d046d7ce9b6e/image.png">
<h2>Soporte de la universidad</h2>
La Universidad de los Alpes tiene otros procesos que debe realizar típicamente, a continuación una muestra significativa de la información involucrada. No hay cambios con las iniciativas valoradas por la universidad.
<img src="https://www.lucidchart.com/publicSegments/view/da9e685d-b663-4ee3-9df7-ec6e4c53f0b6/image.png">