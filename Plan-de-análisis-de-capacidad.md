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
Dados necesarios para ejecutar la prueba. Ejemplo: Cuentas de usuario, datos de entrada (asociados a un componente específico) y bases de datos de prueba.

## Iteraciones
Recordemos que una prueba es un experimento, y para garantizar que los resultados de un experimento son confiables debemos iterar (repetir) el escenario de pruebas varias veces antes de aceptar los resultados del experimento y obtener las conclusiones. Mientras más iteraciones del escenario de pruebas son realizadas, más confianza se puede tener en los resultados. Los escenarios de pruebas se repiten normalmente de 5 a 10 veces con el propósito de garantizar confiabilidad de los datos recolectados y poder identificar los datos atípicos. Para un análisis rápido que brinde una visión muy general del sistema se sugiere un mínimo de 3 iteraciones.

Nota: Si usa datos reales, recuerde anonimizar la información para garantizar la protección de datos personales.

## Configuración del sistema
Información técnica asociada con:

La descripción de la arquitectura del sistema (a nivel de aplicación y a nivel de infraestructura).
Detalles específicos de la infraestructura (Ejemplo: CPU, Memoria, Almacenamiento).
Detalles específicos del software (Ejemplo: Sistema Operativo, versiones del software de soporte).
Sistemas de terceros o externos requeridos (Ejemplo: la conexión con un sistema de correo electrónico en la nube).
Nota: Recuerde que se utiliza un ambiente de prueba separado del ambiente de producción, pero este debe reflejar las características del sistema real para que el plan de pruebas brinde información acertada y relevante.

## Herramientas para la prueba
Software (es importante especificar la versión para entender las limitaciones del mismo) que se utiliza para crear los escenarios de prueba, la ejecución, el seguimiento y la generación de reportes. Ejemplo: AB, JMeter, entre otras.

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