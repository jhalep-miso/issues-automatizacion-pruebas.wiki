Te ofrecemos una visión general de las herramientas que hemos empleado en nuestro proyecto: **Kraken** y **Playwright**. Explorarás los aspectos positivos y negativos de cada herramienta, lo que te ayudará a comprender mejor su idoneidad para diferentes contextos y requisitos de prueba.

## Kraken
Pros:
1. Permite probar interacciones entre diferentes plataformas y dispositivos, incluidas aplicaciones web y móviles. Esto nos permite a los desarrolladores garantizar el comportamiento correcto de aplicaciones multiplataforma y multi-dispositivo.
2. Tiene la capacidad de generar datos aleatorios con FakerJS que facilita la creación de escenarios de prueba más variados y exhaustivos, lo que puede mejorar la calidad de las pruebas.
3. La posibilidad de implementar Kraken 2.0 en la nube permite su integración en pipelines CI/CD lo que acelera el proceso de desarrollo y despliegue de aplicaciones.
4. Permite a los usuarios extraer capturas de la interfaz de usuario de las aplicaciones Android en cualquier momento durante la ejecución de las pruebas, lo que facilita la comprensión de la jerarquía de componentes de la interfaz de usuario.
5. Siendo una herramienta de código abierto, Kraken 2.0 está públicamente disponible en GitHub. Esto fomenta la colaboración y la mejora impulsada por la comunidad de la herramienta.

Contras:
1. Aunque Kraken 2.0 ofrece soporte para pruebas entre dispositivos Android y navegadores web, actualmente está limitado a dispositivos Android, lo que puede ser una restricción para proyectos que también requieren pruebas en dispositivos iOS.
2. Configurar y comenzar a usar Kraken 2.0 puede requerir un tiempo y esfuerzo significativos, especialmente para aquellos que no estamos familiarizados con NodeJS o las herramientas de prueba de automatización.
3. La dependencia de bibliotecas externas como FakerJS y Appium puede introducir riesgos potenciales de compatibilidad o estabilidad, especialmente si estas bibliotecas no se actualizan regularmente o se retiran del desarrollo activo.
4. Aunque se proporciona documentación y ejemplos para Kraken 2.0, puede haber áreas donde la documentación es insuficiente o poco clara.
5. La creación y ejecución de escenarios de prueba en Kraken 2.0 requiere conocimientos básicos de programación, generando una barrera para aquellos que no tienen experiencia en desarrollo de software o pruebas automatizadas.
6. A pesar de que solo se requieran pruebas en aplicaciones web, es necesario tener instalado el adb de Android.

## Playwright
Pros:
1. Ofrece soporte para varios navegadores web populares, incluyendo Chrome, Firefox, y Safari, permitiendo probar sus aplicaciones en diferentes entornos.
2. Tiene la capacidad de grabar acciones de usuario y reproducirlas posteriormente de manera gráfica siguiendo el paso a paso. Facilita la creación y depuración de pruebas automatizadas, permitiéndonos detectar y corregir problemas de manera más rápida.
3. Ofrece la capacidad de interceptar y simular solicitudes de red.
4. Busca prevenir test flaky haciendo uso de los locator que presenta el API. Apunta a que sea más desacoplado de la estructura del HTML y permite una localización semántica de como el usuario ve la página.

Contras:
1. Tiene una curva de aprendizaje inicial pronunciada debido a su amplia funcionalidad y complejidad.
2. Las pruebas automatizadas creadas con Playwright requieren una cantidad significativa de recursos de hardware, especialmente al ejecutar pruebas en paralelo o en entornos de CI/CD.

## Resemble.js
Pros:
1. Tiene una API intuitiva y sencilla de utilizar. En su forma más básica, solo se requiere pasar los paths a las 2 imágenes que se quieren comparar
2. Está totalmente desacoplada de cualquier API de automatización para pruebas. Como su única funcionalidad es la de comparar imágenes, se puede usar cualquier API de automatización para hacer VRT. El único requerimiento es que se generen las imágenes en los pasos de las pruebas que se quieran comparar para hacer el VRT

Contras:
1. Si se quiere hacer VRT con Resemble.js, es necesario hacer el reporte por cuenta propia, ya sea por medio de un programa/script personalizado, u otro programa/librería para hacer reportes, lo cual requiere un esfuerzo adicional
2. Como se menciona en [la documentación de Resemble.js](https://github.com/rsmbl/Resemble.js), la librería no está siendo activamente mantenida. El último commit a la fecha, fue hace un año (2023)

## BackstopJS
Pros:
1. La herramienta genera reportes detallados que muestran las diferencias visuales entre las versiones anteriores y actuales de la aplicación, con opciones que facilitan la identificación y corrección de problemas.
2. Permite la opción de únicamente comparar imágenes, se puede usar cualquier API de automatización para hacer VRT. El único requerimiento es que se generen las imágenes en los pasos de las pruebas que se quieran comparar para hacer el VRT.
3. Ofrece una amplia lista de opciones de configuración, lo que permite adaptar las pruebas a las necesidades específicas del proyecto.

Contras:
1. La curva de aprendizaje es un poco alta, puede requerir un tiempo de aprendizaje significativo, especialmente para quienes no están familiarizados con las pruebas de regresión visual.
2. Existe el riesgo de falsos positivos, donde _Backstop_ identifica incorrectamente un cambio visual como un problema cuando en realidad no lo es, lo que puede llevar a pérdidas de tiempo y la necesidad de una persona encargada de validar los resultados que arroja.


## Pros y Contras de utilizar RIPuppet
Pros:
1. Permite la ejecución de pruebas de reconocimiento utilizando distintos tipos de navegadores
2. Permite la detección de errores mediante el grafo generado
3. Al ejecutarse directamente en Node.js permite fácilmente la depuración para identificar errores que afectan la ejecución del script
4. Permite la generación de un reporte detallado de los estados explorados
5. A partir de la cantidad de nodos que se pueden generar a partir de una url definida, se puede establecer una estimación de las ramificaciones que contiene y brindar un insumo adicional para realizar estimaciones de esfuerzo
Contras:
1. Se encuentra desactualizado, la versión reciente de playwright recomienda el uso de locators para las interacciones con la página
2. Requiere revisión detallada para garantizar que la ejecución se lleve a cabo correctamente
3. Si bien permite la utilización de un archivo de configuración puede que siga siendo poco flexible para la exploración de páginas con características especiales
4. Puede tomar bastante tiempo en ejecutarse para niveles de profundidad grandes
5. Carece de una documentación que permita entender de primera mano su funcionamiento sin sumergirse demasiado en el código
6. Algunos de los errores detectados pueden ser falsas alarmas ya que pueden ser generados como consecuencia de la forma en la que el ripper interactúa con los elementos y que puede variar según el browser utilizado
7. La replicabilidad de los errores de forma manual para su verificación es compleja por no decir que en la mayoría de casos imposible, ya que requiere ciertas condiciones como configuración del browser, velocidad de ejecución, vistas de transición, visibilidad de elementos, entre otros que dificultan la reproducción de estos escenarios

## monkey-cypress
Pros
1. Es fácil de ejecutar y es rápido
2. Genera un video y un reporte, lo cuál facilita un poco el proceso de replicar o depurar el error manualmente
3. Al generar interacciones aleatorias, para un número suficientemente grande de eventos, el monkey puede generar una secuencia de eventos particular para lanzar un error que hubiera sido difícil generar manualmente por un humano

Contras
1. Muchos de los eventos del monkey simple son desperdiciados a una misma vista, o en transiciones cíclicas entre varias vistas, haciendo que la mayoría de las veces no haya una cobertura grande de toda la aplicación. Para solventar esto se debería tratar de lanzar los monkeys desde distintos URLs
2. Aunque el smart-monkey no se atasca tanto tiempo en vistas particulares y falla más rápido que el monkey simple (es decir, utilizando una menor cantidad de eventos), se observó que hay un sesgo hacia los errores que encuentra o hacia vistas particulares. Incluso para semillas distintas, la mayoría de las ejecuciones resultaban al final en la misma vista con los mismos errores (que para este caso particular de pruebas, no eran errores de la aplicación particular, sino que eran interacciones inválidas con un formulario)
3. Aunque la generación de reportes y videos hacen que la replicabilidad sea más fácil, es difícil hacer la reproducción manual del error ya que, en algunas ocasiones los reportes son muy largos y difíciles de leer. Como el monkey es más rápido que un humano y puede acceder a más elementos, es difícil que un humano los replique algunos de los errores que detecta.
4. Hubo algunas veces durante el ejercicio que para una misma semilla, se obtienen diferentes errores o resultados, de pronto debido a la naturaleza no determinística de las pruebas. Sin embargo esta situación no fue tan frecuente durante este ejercicio
