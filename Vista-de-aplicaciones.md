<h2>Nomenclatura</h2>
<p align="JUSTIFY">En la vista de aplicaciones se presentan las aplicaciones que dan cubrimiento a los procesos de la Universidad de los Alpes y las principales integraciones entre las soluciones, sin entrar en el detalle de estas integraciones, las cuales se pueden ver en la vista de integración</p>

<p align="JUSTIFY">- En color azul se encuentra las aplicaciones SAP con sus módulos</p>

<p align="JUSTIFY">- En color rojo se encuentran las soluciones No SAP que dan cubrimiento a los procesos misionales y de apoyo a la Universidad de los Alpes.</p>

<p align="JUSTIFY">- En color blanco están representados los sitios Web, que, aunque son más de 500, estos fueron agrupados de acuerdo a las temáticas de su contenido.</p>

<p align="JUSTIFY">- En color gris están las soluciones que pertenecen a entidades externas a la Universidad de los Alpes con las cuales existe algún intercambio de información.</p>

<p align="JUSTIFY">- Las líneas continuas representan las integraciones ya construidas que utilizan los sistemas de la Universidad.</p>

<p align="JUSTIFY">- Las líneas punteadas representan integraciones manuales mediante la carga de un archivo.</p>

<p align="JUSTIFY">Adicionalmente en la tabla siguiente se puede ver una breve descripción de cada una de las aplicaciones:</p>
<div align="center">
    <img src="https://www.lucidchart.com/publicSegments/view/79f34b6b-dfec-4e87-8669-13eb91cb19bd/image.png" width="200px" height="200px">
</div>

<h2>Vista de aplicaciones</h2>
<img src="https://www.lucidchart.com/publicSegments/view/92cc15db-07ea-4f07-be64-d4fad098f897/image.png">
<p>Aquí va la descripción</p>

<h2>Especificación</h2>
<p>Los sistemas que dan cubrimiento de los procesos de la Universidad de los Alpes son los siguientes:</p>
<table>
    <tr>
        <td>Aplicación o Módulo</td>
        <td>Descripción</td>
    </tr>
    <tr>
        <td>SAP Enterprise Central Component</td>
        <td>Solución comercial de Planificación de recursos empresariales desarrollada en ABAP la cual esta compuesta por diferentes módulos para dar cubrimiento a los diferentes procesos empresariales.</td>
    </tr>
    <tr>
        <td>SAP Finanzas (FI)</td>
        <td>Módulo de SAP ECC en el cual se realizan los procesos financieros. Con este módulo la Universidad de los Alpes se contabiliza y crean reportes financieros.<br/> La Integración con Bancos manual.</td>
    </tr>
    <tr>
        <td>SAP Travel Management (FI -TV)</td>
        <td>Módulo de SAP ECC en el cual se administra la Gestión de Viajes</td>
    </tr>
    <tr>
        <td>SAP Financial Contract Accounts Payable and Receivable (FICA)</td>
        <td>Módulo de SAP ECC que se utiliza para tener control de las cuentas por cobrar el cual aplica para algunas verticales de industria cuando se manejan altos volúmenes de clientes con diferentes tipos de cuentas por pagar. SAP consulta en Disciple el valor a pagar de acuerdo a las materias y cursos inscritos. Los estudiantes consultan el valor del pago de la matricula.</td>
    </tr>
    <tr>
        <td>SAP Funds Management (FM)</td>
        <td>Módulo de SAP ECC para el control presupuestal utilizando centros gestores.</td>
    </tr>
    <tr>
        <td>SAP Asset Management (AM)</td>
        <td>Módulo utilizado para la administración de los activos fijos de la Universidad de los Alpes. Se hacen proceso de activos de altas, bajas y amortizaciones entre otros.</td>
    </tr>
    <tr>
        <td>SAP Controlling (CO)</td>
        <td>Módulo de SAP ECC utilizado para el control y administración de los costos e ingresos haciendo uso principalmente de los Centros de Costos, Centros de Beneficio y Ordenes Internas.</td>
    </tr>
    <tr>
        <td>SAP Material Management (MM)</td>
        <td>Modulo de SAP ECC para la administración de compras, inventarios, materiales y servicios.</td>
    </tr>
    <tr>
        <td>SAP Sales and Distribution (SD)</td>
        <td>Módulo de SAP ECC para los procesos de Ventas y entregas (despachos) y la administración de clientes</td>
    </tr>
    <tr>
        <td>SAP Project System (PS)</td>
        <td>Modulo de SAP ECC para la planeación, ejecución y control de los proyectos.</td>
    </tr>
    <tr>
        <td>SAP Human Capital Management (HCM)</td>
        <td>Módulo de SAP ECC para la administración de los Recursos Humanos que contempla procesos de reclutamiento, selección, contratación entre otros</td>
    </tr>
    <tr>
        <td>SAP Mantenimiento de Planta(PM)</td>
        <td>Modulo de SAP ECC para la planeación, ejecución y control de los mantenimientos de los equipos.</td>
    </tr>
    <tr>
        <td>SAP Contratos</td>
        <td>Modulo de SAP para la creación y administración de contratos</td>
    </tr>
    <tr>
        <td>SAP Business Warehouse (BW)</td>
        <td>Solución de SAP para tener cubos de información de diferentes sistemas</td>
    </tr>
    <tr>
        <td>SAP Business Object (BO)</td>
        <td>Solución de SAP para la creación de reportes de Inteligencia de negocios.</td>
    </tr>
    <tr>
        <td>SAP Process Orchestation PI/PO</td>
        <td>Bus de Integración de SAP para centralizar y administrar el intercambio de información.</td>
    </tr>
    <tr>
        <td>Disciple</td>
        <td>Solución de SmartAcademy LLC desarrollado sobre Oracle Forms. Se hace la administración académica: materias a cursar, matriculas, información de estudiantes, profesores y cursos. Se carga la información de los candidatos admitidos. Inscripción de las materias a cursar por parte de los estudiantes Inscripción de los horarios de los estudiantes. Cuando se realiza el pago Disciple hace una consulta a SAP y actualiza el status de los estudiantes. El sistema tiene muchas personalizaciones lo cual genera dificultades para su actualización.</td>
    </tr>
    <tr>
        <td>Sistema Course Quality</td>
        <td>Realización de encuestas de evaluación. Sistema desarrollado en Ruby On Rails sobre una base de datos MySQL Extrae de Disicple a través de servicios web la información de: estudiantes, profesores y cursos.</td>
    </tr>
    <tr>
        <td>Sistema de Admisiones</td>
        <td>Sistema que da soporte al proceso de admisiones desarrollado de PHP con base de datos Oracle. Formulario de inscripciones a cursos. Pago en línea de los cursos. Se cargan los resultados de los exámenes de admisión a partir de un Excel. Revisión y selección de los candidatos.</td>
    </tr>
    <tr>
        <td>Sistema Títulos</td>
        <td>Informacion de Grados y Certificaciones desarrollado en PHP sobre una base de datos Oracle.</td>
    </tr>
    <tr>
        <td>Sistema Sócrates</td>
        <td>Información de Profesores desarrollado de JEE5/Glassfish y base de datos Oracle.</td>
    </tr>
    <tr>
        <td>Sistema Moodle</td>
        <td>Soporte electrónico de cursos. Publicación de Material</td>
    </tr>
    <tr>
        <td>Sistema Alejandría</td>
        <td>Sistema comercial para la administración de Bibliotecas. Desarrollado en JEE</td>
    </tr>
    <tr>
        <td>Sistema Mastín</td>
        <td>Sistema para administra el control de acceso físico a la universidad. Sistemas desarrollados en PHP con base de datos MySQL, trabaja sobre P2000 Cada campus de la universidad tiene una instalación diferente de Mastín.</td>
    </tr>
    <tr>
        <td>Ms Directorio Activo</td>
        <td>Información de autenticación de usuarios de la universidad.</td>
    </tr>
    <tr>
        <td>MS Exchange</td>
        <td>Correo en la nube de Microsoft</td>
    </tr>
    <tr>
        <td>Sistema SalesForce</td>
        <td>CRM en la nube, se utiliza para administrar las relaciones con egresados, empresas y donantes y envió de correos masivos. Envió de correos a todos los inscritos (admitidos y no admitidos)</td>
    </tr>
    <tr>
        <td>Sitio Web oficial de la Universidad de los Alpes.</td>
        <td>Publicación de los candidatos admitidos.</td>
    </tr>
    <tr>
        <td>Sitio Web Oficial de la Universidad</td>
        <td>Información general de la Universidad, se actualiza con noticias.</td>
    </tr>
    <tr>
        <td>Sitios Web eventos</td>
        <td>Publicación de eventos: Charlas, congresos y conciertos entre otros gratis.</td>
    </tr>
    <tr>
        <td>Sitios Web especializados</td>
        <td>Publicación de eventos que requieren pago.</td>
    </tr>
    <tr>
        <td>Sitios Web Facultades</td>
        <td>Sitios Web de las diferentes facultades.</td>
    </tr>
    <tr>
        <td>Sitios Web Grupos de Investigación</td>
        <td>Sitios Web de los grupos de investigación.</td>
    </tr>
    <tr>
        <td>Sitios Web proyectos</td>
        <td>Sitios Web de los proyectos.</td>
    </tr>
    <tr>
        <td>Sitios Web profesores</td>
        <td>Sitios Web profesores</td>
    </tr>
    <tr>
        <td>Sitios Web cursos</td>
        <td>Sitios Web cursos</td>
    </tr>
    <tr>
        <td>Sitios Web seminarios</td>
        <td>Sitios Web seminarios</td>
    </tr>
</table>