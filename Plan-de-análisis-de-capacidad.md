## Objetivo
Evaluar la capacidad máxima, rendimiento y escalabilidad del sistema de backend REST + procesamiento asíncrono desarrollado para la aplicación de la Drone Racing. Se busca determinar la cantidad de usuarios concurrentes que puede soportar el sistema, su capacidad de respuesta bajo cargas crecientes, su resistencia a situaciones de estrés y su capacidad para escalar ante un aumento en la demanda.

## Objetivos específicos
* Diseñar escenarios de prueba para medir la capacidad máxima del sistema.
* Evaluar la capacidad máxima del sistema para manejar un número específico de usuarios concurrentes.
* Determinar la respuesta del sistema bajo distintos niveles de carga, desde niveles normales hasta niveles esperados en momentos de alta demanda.
* Evaluar la capacidad de recuperación del sistema frente a situaciones de estrés, como picos repentinos de carga.
* Probar la capacidad de escalabilidad del sistema para responder a un crecimiento futuro en la demanda de servicios.

## Descripción general
Se simularán distintos escenarios de carga que reflejen situaciones reales de uso de la plataforma Drone Racing, como el registro de nuevos usuarios, la carga y edición de videos, y la votación pública de videos. Estos escenarios se diseñarán para probar la capacidad de respuesta del sistema bajo diferentes niveles de demanda.

## Tipos de pruebas a realizar
Se listan las pruebas de rendimiento que se van a ejecutar:

* Pruebas de capacidad
* Pruebas de carga
* Pruebas de estrés
* Pruebas de escalabilidad
* Pruebas de picos de estrés

## Criterios de aceptación
* Tiempo de respuesta promedio no debe exceder los 3 segundos bajo carga normal.
* El sistema debe ser capaz de manejar al menos 1000 usuarios concurrentes sin degradación significativa del rendimiento.
* El sistema debe recuperarse y mantener una disponibilidad del 95% durante picos de estrés.
* La escalabilidad del sistema debe permitir un aumento lineal en la capacidad con el agregado de recursos adicionales.

## Datos de prueba

Para ejecutar la prueba de capacidad, se necesitan varios datos para configurar y realizar la prueba de manera efectiva. Aquí los datos necesarios:

* Cuentas de usuario de prueba: Se requieren cuentas de usuario simuladas o de prueba que representen diferentes roles de usuario dentro del sistema. Estas cuentas pueden incluir credenciales de inicio de sesión y permisos de acceso asociados.

* Datos de entrada y carga: Se necesitan datos de entrada simulados que reflejen el comportamiento típico de los usuarios en el sistema. Estos datos pueden estar asociados a componentes específicos del sistema, como formularios web, servicios API o interfaces de usuario.

* Configuraciones del entorno de prueba: Es necesario tener información sobre la configuración del entorno de prueba, que incluye detalles como la infraestructura de la nube utilizada, la configuración de red, la configuración de seguridad y cualquier otra configuración relevante que afecte el comportamiento del sistema durante las pruebas.

* Parámetros de prueba: Se requieren parámetros de prueba específicos para definir los escenarios de prueba, como el número de usuarios virtuales, la intensidad de la carga de trabajo, la duración de la prueba y cualquier otro parámetro de configuración relevante.

* Datos de la aplicación: Se necesitan datos de la aplicación, como configuraciones de aplicación, archivos de configuración, archivos de registro y cualquier otra información relevante para configurar correctamente la aplicación para las pruebas de capacidad.

* Herramientas de monitoreo y seguimiento: Es importante contar con herramientas de monitoreo y seguimiento para recopilar datos en tiempo real sobre el rendimiento del sistema durante las pruebas. Estos datos pueden incluir métricas como el tiempo de respuesta del servidor, la utilización de recursos, la tasa de errores y otros indicadores clave de rendimiento.

## Iteraciones
Se realizarán al menos 5 iteraciones de cada escenario de prueba para garantizar la fiabilidad de los resultados.

## Configuración del sistema
* Arquitectura: Microservicios con contenedores Docker.
* Infraestructura: Instancias con 2 vCPU, 2 GiB RAM y 20 GiB de almacenamiento (Escalable hasta 3 instancias).
* Software: Ubuntu Server, Python, Flask, Celery, Redis, PostgreSQL.
* Sistemas externos: No se requieren sistemas externos.

## Herramientas para la prueba
* Apache JMeter (versión 5.6.3): Una herramienta de carga y rendimiento de código abierto que puede simular diferentes tipos de carga de usuarios y medir el rendimiento del servidor.
* Locust (versión 1.5.3): Una herramienta de pruebas de carga de código abierto que permite escribir escenarios de prueba en Python y simular el comportamiento de usuarios para medir el rendimiento del sistema.

## Métricas

### Medición:
* Tiempo de respuesta del servidor: El tiempo que tarda el servidor en responder a una solicitud.
* Utilización de recursos: Porcentaje de recursos de CPU, memoria y almacenamiento utilizados.
* Ancho de banda: La cantidad de datos transferidos entre el cliente y el servidor por unidad de tiempo.
### Métricas:
* Tiempo de respuesta: Tiempo mínimo, máximo y promedio de respuesta del servidor.
* Tasa de errores: Número de solicitudes fallidas o errores del servidor por unidad de tiempo.
* Escalabilidad: Capacidad del sistema para manejar un aumento en la carga de trabajo sin degradación significativa del rendimiento.
* Disponibilidad: Porcentaje de tiempo en el que el sistema está disponible y operativo.
* Elasticidad: Tiempo necesario para escalar recursos en respuesta a cambios en la carga de trabajo.
### Riesgos y Limitaciones:
* Complejidad del entorno de prueba: La replicación exacta del entorno de producción puede ser difícil, lo que puede afectar la precisión de las pruebas.
* Costo: Las pruebas de capacidad a gran escala pueden requerir recursos significativos en términos de infraestructura y tiempo, lo que puede ser costoso.
* Escenario de carga realista: Es crucial diseñar escenarios de carga que reflejen de manera precisa el comportamiento esperado del sistema en producción.
* Variabilidad del tráfico: El tráfico real puede variar en términos de intensidad y patrón, lo que puede afectar la validez de las pruebas.
Al considerar estas mediciones, métricas y riesgos, puedes diseñar un plan de pruebas de capacidad más efectivo y comprender mejor el rendimiento y la capacidad del desarrollo en la nube.

## Pruebas con Jmeter

En la ejecución de las pruebas realizadas con Jmeter se ejecutaron varias pruebas de estrés para validar el funcionamiento de la aplicación en condiciones de alta demanda.
Se realizaron diferentes configuraciones y pruebas para validar cual era la configuración utilizada para utilizar la máxima capacidad de carga obteniendo un funcionamiento optimo de la aplicación. Finalmente se utilizó la configuración de las instancias en Google Cloud run con las siguientes características:

### API
* 4GB RAM - 4 Nucleos
* Escalamiento con un mínimo de 15 y con hasta 25 instancias VM
* Cloud SQL para la base de datos
* Health Checkpoint

### Worker
* 2GB RAM 2 Nucleos
* Cloud SQL para la base de datos
* Health Checkpoint

Se corrieron 2 escenarios o pruebas diferentes, el **primer escenario** para evaluar el desempeño de la aplicación al enviar una gran cantidad de request de tipo GET para listar las tareas ya ejecutadas, teniendo la configuración de JMeter como se muestra en la siguiente imagen:

![image](https://github.com/asmeneses/DroneRacing/assets/142367201/4b0172c1-199e-4b78-b01e-461292524524)
![image](https://github.com/asmeneses/DroneRacing/assets/142367201/bb4922ef-623b-4b66-9692-9667d72a6ccb)

Se utilizaron 1000 solicitudes para enviar en un lapso de 100 segundos, ya que al aumentar el numero de solicitudes no se alcanzaban a procesar y la mayoría o en muchas ocasiones todas las solicitudes fallaban debido a la sobrecarga de las instancias y empezaba a encolar las solicitudes hasta sobrecargarse y fallar, al aumentas la escalabilidad hasta 25 VM pudimos llegar a soportar esta cantidad de request ya que al tener un mínimo de 1 VM y máximo de 5, estas fallaban con menos de 300 request en el mismo tiempo de prueba.

* La siguiente es una vista de árbol de los resultados obtenidos durante la ejecución de la prueba:

![image](https://github.com/asmeneses/DroneRacing/assets/142367201/4de59d35-486a-4b4a-a54c-8ec65112d351)

* La siguiente imagen nos muestra en la tabla generada por JMeter el reporte con los principales datos recolectados de la ejecución:

![image](https://github.com/asmeneses/DroneRacing/assets/142367201/3652ccec-dd50-4539-b2c5-26d3815f8f43)

Donde se evidencia que en promedio el tiempo que se demoro cada request fue de 422ms, y el porcentaje de solicitudes completadas con éxito fue del 99,7% lo cual es un muy buen valor y esto fue gracias también a la escalabilidad que se estipulo en las instancias creadas de Google Cloud Run lo que permitieron mejorar la disponibilidad y por ende el desempeño de la aplicación ante este escenario de carga alta.
Es posible que se necesiten optimizaciones dentro de la aplicación para mejorar el rendimiento del sistema bajo prueba y ahorrar un poco en el tema de procesamiento para que necesite menos recursos para su ejecución.

[JMeter Video Test](https://uniandes-my.sharepoint.com/:v:/g/personal/a_menesess_uniandes_edu_co/Ec7k69G0xB9MiO0-ryLrG-UBov-6JzFdLayXVu6bDPZTGA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=JSo1nH)

el **segundo escenario** para evaluar el desempeño de la aplicación al enviar una cantidad de request de tipo POST para subir nuevas tareas para la conversión de videos, teniendo la configuración de JMeter como se muestra en la siguiente imagen:

![image](https://github.com/asmeneses/DroneRacing/assets/142367201/2d6a2353-c13a-426e-8ebb-51aa24ece819)
![image](https://github.com/asmeneses/DroneRacing/assets/142367201/ff4c5662-bfd6-48fe-a8d8-69c972e581ca)

Se utilizaron 50 solicitudes para enviar en un lapso de 5 segundos, ya que al aumentar el numero de solicitudes no se alcanzaban a procesar y la mayoría o en muchas ocasiones todas las solicitudes fallaban debido a la sobrecarga de las instancias y empezaba a encolar las solicitudes hasta sobrecargarse y fallar, esta tarea demandaba muchos mas recursos por el proceso que realiza de subir el video al bucket y luego convertirlo al formato esperado, también se aumento la escalabilidad hasta 25 VM con lo cuál pudimos llegar a soportar esta cantidad de request en ese lapso de tiempo.

* La siguiente es una vista de árbol de los resultados obtenidos durante la ejecución de la prueba:

![image](https://github.com/asmeneses/DroneRacing/assets/142367201/d06e38db-3f84-4735-9448-9d4d0fac44d9)

* La siguiente imagen nos muestra en la tabla generada por JMeter el reporte con los principales datos recolectados de la ejecución:

![image](https://github.com/asmeneses/DroneRacing/assets/142367201/b956d2b0-dc13-45c9-a842-62e6a0196015)

Donde se evidencia que en promedio el tiempo que se demoro cada request fue de 14.3s, y el porcentaje de solicitudes completadas con éxito fue del 100% en este caso, lo cual es un valor ideal y esto fue gracias también a la escalabilidad que se establecio en las instancias creadas lo que permitio mejorar la disponibilidad y por ende el desempeño de la aplicación ante este escenario de carga alta.
Para mejorar el tema de tiempos de respuesta es posible que se necesiten optimizaciones dentro de la aplicación en cuanto a la configuración y componentes utilizados.

## Conclusiones

* Del primer escenario, los resultados son positivos en general, pero hay áreas específicas, como las solicitudes lentas y los errores obetenidos, que requieren atención para asegurar un rendimiento óptimo y consistente.
* Del segundo escenario, aunque no hay errores en las solicitudes, los tiempos de respuesta son bastante altos, lo que indica la necesidad de optimización tanto en el manejo de datos como en la capacidad de las instancias para mejorar la experiencia del usuario y la eficiencia de la aplicación.
* En ambos casos, aunque hay aspectos positivos en los resultados de las pruebas, hay áreas críticas que requieren atención para mejorar el rendimiento y la confiabilidad del sistema. Abordar los tiempos de respuesta elevados y resolver los errores garantizará una mejor experiencia para los usuarios y una mayor eficiencia en el procesamiento de las solicitudes. La optimización continua y el monitoreo proactivo son esenciales para mantener y mejorar el rendimiento del sistema a lo largo del tiempo.