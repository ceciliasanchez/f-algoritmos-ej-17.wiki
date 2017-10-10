# CREACIÓN DE DIAGRAMAS DE CLASE - UML


## HISTORIA

***

La UML se desarrollo gracias a la necesidad de estandarizar la manera de representar gráficamente un modelo que permita que los diseños gráficos creados sean compartidos de manera sencilla a distintos diseñadores.
Por lo tanto era necesario no sólo un lenguaje que transmita ideas a otros desarrolladores, sino que también sea utilizado como apoyo en los procesos de análisis de un problema.

La UML se comenzó a desarrollar en octubre de 1994 cuando James Rumbaugh se unió con Booch; fundador de la compañía Rational, ambos respetados investigadores del área de metodología del software. Luego de un tiempo se unió a ellos Ivar Jacobson.

Su objetivo común era unir dos métodos que habían desarrollado: el método Booch y el OMT.

En 1996 comenzaron a surgir las primeras versiones de UML para la comunidad de ingeniería del software. Simultáneamente una organización llamada Object Management Group (OMG, Grupo de Administración de Objetos) hizo una invitación para participar en la creación de un lenguaje común de modelado. Esta es una organización sin fines lucrativos que impulsan la estandarización de tecnologías orientada a objetos, que lanzan lineamentos y especificaciones como UML. Ya algunas organizaciones habían visto la necesidad de crear un lenguaje común de modelado (IBM, HP, Microsoft, Miracle, Rational Software). Estas compañías crearon UML partners como respuesta a la solicitud de OMG. Este consorcio desarrollo la versión 1.1 de UML la cual fue enviada a OMG y aceptada por la misma. OMG se hizo responsable del mantenimiento y revisión de UML de manera continua. La versión 2.0 creada en el 2005 marca la primera modificación importante de UML desde su estandarización de su versión 1.1 en 1997.


## ¿QUÉ ES UML?

***

UML es un lenguaje para realizar modelos y es independiente de los métodos de análisis y diseño. Existen diferencias importantes entre un método y un lenguaje de modelado. Un método es una manera explícita de estructurar el pensamiento y las acciones de cada individuo. Además, el método le dice al usuario qué hacer, cómo hacerlo, cuándo hacerlo y por qué hacerlo; mientras que el lenguaje de modelado carece de estas instrucciones. Los métodos contienen modelos y esos modelos son utilizados para describir algo y comunicar los resultados del uso del método.
Es un estándar OMG diseñado para visualizar, especificar, construir y documentar software orientado a objetos.
El modelado es muy importante en la creación de software para:

1. Comunicar la estructura de un sistema complejo.
2. Especificar el comportamiento deseado del sistema.
3. Comprender mejor lo que estamos construyendo.
4. Descubrir oportunidades de simplificación y reutilización

Un modelo proporciona los planos de un sistema y puede ser más o menos detallado en función de los elementos que sean importantes en cada momento.
Un lenguaje de modelado consiste de vistas, diagramas, elementos de modelo,los símbolos utilizados en los modelos y un conjunto de mecanismos generales o reglas que indican cómo utilizar los elementos. Las reglas son sintácticas, semánticas y pragmáticas.

Una característica fundamental de UML es su flexibilidad. UML es capaz de extenderse o mejorarse con nuevas características e independiente de cualquier proceso de A/DOO específico (Análisis y Diseño Orientado a Objetos).

## DIAGRAMAS DE CLASE

***


Los Diagramas de clase, capturan la estructura general de un sistema, mostrando cada una de sus clases, e interacciones entre ellas, como: herencias, asociaciones, entre otros.

* ### Clase

La Clase describe un grupo de objetos con estructuras y comportamientos similares.

    * Notación

Se representa con un cuadrado con 3 compartimentos. En el primer compartimento se indica su nombre, en el segundo los atributos (es decir su estructura) y el tercero los métodos (es decir su comportamiento).
UML nos permite especificar la visibilidad de cada uno de los atributos y métodos; como: públicos(+), protegidos(#) y privados(-).

* ### Asociación
Es la relación estructural entre las clases,que específica que los objetos de una clase están conectados con los objetos de otra clase.

    * Características
1. Es bidireccional
2. Se le asigna un nombre o nombres de rol.
3. Tiene multiplicidad en cada sentido








 

