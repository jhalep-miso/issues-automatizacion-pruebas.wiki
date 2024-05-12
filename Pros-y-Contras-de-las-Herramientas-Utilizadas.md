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
