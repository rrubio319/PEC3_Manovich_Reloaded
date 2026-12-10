# PEC3: Visionando el futuro con las gafas de Manovich 

### Recurso de aprendizaje de Cultura Digital 


Autor: Rubén Rubio Bolívar


Fecha: 18-12-2026

![Cultura Digital](https://miro.medium.com/max/1400/0*9PyyNvrO2PcD3KuU.png) 



## 1. Introducción


Me gustaría comenzar este ensayo situando en el centro de todo la idea de *"el ordenador como metamedio"* (Manovich, 2013). Este concepto explica cómo un solo equipo consigue simular medios y herramientas físicas previas (lo que conocemos como **remediación**) y crea un entorno donde conviven los medios viejos y nuevos. Pero no solo se limita a juntarlos como si fuese una comunidad de vecinos donde cada medio vive aislado sin relacionarse con los demás —eso sería simple **multimedia**—. El metamedio logra una **hibridación** real de los medios haciendo que sus lenguajes se crucen y den lugar a una nueva "especie".
Para analizar estos nuevos medios sin quedarnos en la superficie, aplicaremos lo que podemos situar en un tercer nivel de análisis del software cultural, **la remezclabilidad profunda** (Manovich, 2013). En esta fase, no nos quedaremos con la suma de distintos contenidos como puede ser pegar un texto y una imagen a su lado. Aquí, por el contrario, se mezclan las técnicas de edición, métodos de trabajo y las estructuras de datos de cada medio en el mismo software, generando nuevas formas de representar la realidad y de cómo interactuamos con ella.




## Re-descubriendo la hibridación: Caso 1 *ISP-XR* 

En este caso veremos una herramienta de planificación quirúrgica avanzada desarrollada por la empresa Rayo-Seco System en colaboración con el Hospital Universitario La Paz. Esta parte de la imagen médica (DICOM) de un paciente específico y, mediante la segmentación de esta, reconstruye la anatomía en 3D y la hace visible en las gafas de realidad aumentada (Meta Quest 3). Esta recreación será superpuesta sobre el paciente real en el quirófano mediante marcadores como pueden ser códigos QR situados estratégicamente en su cuerpo. Si analizamos este planteamiento, podemos comprobar cómo la radiología digital, el vídeo en tiempo real de las gafas, los modelos 3D generados por el ordenador y la interfaz gestual con la que manejamos todos estos medios confluyen para crear esta hibridación.

Como señala el autor, los híbridos más potentes son los que combinan dos estrategias a la vez (Manovich, 2013): la creación de una **nueva representación híbrida**, como son los modelos anatómicos en tres dimensiones superpuestos al cuerpo real, y las **nuevas maneras de interaccionar**, donde el cirujano puede moverse alrededor del paciente y manipular el visionado de las capas anatómicas mediante gestos naturales conservando en todo momento la referencia espacial gracias al anclaje del modelo por marcadores físicos.

Me gustaría aclarar que esta tecnología no es simplemente archivos multimedia reproduciéndose de forma aislada como podría ser el simple visionado de un TAC en pantalla. Esta solución representa fielmente la **remezclabilidad profunda** en la que el motor 3D entremezcla en la misma escena la captura óptica de las gafas con la malla poligonal generada por el ordenador y la interfaz gráfica de control. Además, el sistema incorpora técnicas que integran herramientas de otros medios como la regulación de la opacidad de los modelos o el uso de planos de corte en tiempo real sobre la imagen 3D.

En definitiva, si atendemos a la fórmula de Manovich (*medio = algoritmos + estructura de datos*, 2013), la aplicación de ISP-XR sustituye los soportes físicos tradicionales por estructuras de datos volumétricas (DICOM) y modelos 3D. Por su parte, los algoritmos serían las herramientas que modifican la transparencia del modelo y generan los planos de corte en la imagen. 
Los algoritmos utilizados por la compañía pueden clasificarse por **técnicas específicas del medio**, que son exclusivamente diseñadas para una estructura de datos concreta como podría ser la segmentación volumétrica automática que solo funcionaría con un tipo de dato como el DICOM, o las **técnicas independientes del medio** que son algoritmos "universales" que funcionan igual de bien en todo tipo de archivos, aunque internamente cada algoritmo sea distinto para cada estructura de datos, como podría ser la opción de *zoom*, *rotar* u *opacidad* que se utiliza en el caso que estoy detallando (Manovich, 2013).

## Re-descubriendo la hibridación: Caso 2 *Pulse Room* (Rafael Lozano-Hemmer)

La exposición que comentaré en estas líneas es un gran ejemplo de **hibridación**. El autor propone que el visitante participe mediante un sensor conectado a cientos de bombillas incandescentes instaladas a lo largo de toda la sala. Este sensor mide el ritmo cardiaco mediante un **electrocardiógrafo** y lo traduce al instante en el parpadeo de la bombilla más cercana y, a su vez, también emite un pulso sonoro de baja frecuencia. Cuando el visitante suelta el sensor, la bombilla asociada a su pulso cardíaco se pasa a la siguiente bombilla, desplazando toda la secuencia hacia atrás consiguiendo almacenar hasta 300 latidos al unísono. En esta instalación, la instrumentación biométrica, la iluminación arquitectónica, el arte sonoro y la visualización espacial del dato generan un cruce de medios que representa un claro ejemplo de hibridación que combina una **doble estrategia**(Manovich, 2013).
En primer lugar introduce una **nueva representación híbrida** utilizando una señal biológica invisible como es el pulso cardíaco y lo materializa en una señal lumínica en el entorno arquitectónico. En segundo lugar, genera una **nueva forma de interacción** al utilizar el propio cuerpo del espectador como dispositivo de entrada que altera la obra, desechando periféricos como el ratón o las pantallas.

Podemos comprobar cómo esta obra no es solo un simple espectáculo de luces y sonidos pregrabados(**multimedia**), sino una compleja instalación que, mediante un software gobierna la señal biométrica del espectador y la convierte en una corriente eléctrica que alimenta a la instalación lumínica y genera pulsos sonoros. Frente al objeto artístico fijo y cerrado, la sala funciona como un sistema vivo en constante transformación en el que importan las relaciones dinámicas entre los elementos más que un formato estático.

Diseccionando la anatomía del software definida por Manovich donde especifica que "**medio = algoritmos + estructura de datos**", la instalación sustituye el soporte físico por un array de valores numéricos que registran las señales biométricas de los participantes. Para este cometido, Rafael Lozano utiliza "**técnicas específicas del medio**" como es la captura de la señal biométrica mediante un sensor de contacto que pasa a modular mediante dimmer de control la red de bombillas incandescentes. Como "**técnicas independientes del medio**" comprobamos que la conversión de la señal fisiológica se utiliza para el mapeo numérico hacia la intensidad lumínica y la frecuencia sonora.


### Referencias y Bibliografía

* Manovich, Lev. (2013). **El Software toma el mando**. Barcelona: Editorial UOC. 


----

Licencia: Material Creative Commons desarrollado bajo licencia CC BY-SA 4.0. Imágenes CC BY [Tubik studio](https://blog.tubikstudio.com/how-to-create-original-flat-illustrations-designers-tips/) 
