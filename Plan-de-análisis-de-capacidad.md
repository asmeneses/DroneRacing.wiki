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
Se listan las pruebas de rendimiento que se van a ejecutar con un su respectivo objetivo. Como lo son:

Pruebas de capacidad: Determina el número de usuarios o de transacciones concurrentes que soporta un componente o un sistema.
Pruebas de carga: Determinar la capacidad de un sistema o de un componente para responder a niveles crecientes de carga, realizas y esperados.
Pruebas de estrés: Determinar la capacidad de un sistema ante una carga máxima (que está más allá de los límites previstos). No solo evalúa la disponibilidad en procesamiento, sino la de otros componentes, como la red.
Prueba de escalabilidad: Pruebas centradas en la capacidad de un sistema o de un componente para responder a requerimientos futuros (normalmente asociados al crecimiento del servicio).
Prueba de picos de estrés: Determina si un sistema o un componente responde a un pico de carga repentino y retorna exitosamente a su estado estable cuando el pico pasa.
Prueba de concurrencia: Se centran en evaluar el impacto de la concurrencia en una operación o componente específico del sistema, ejemplo: el impacto sobre el componente de autenticación.
Criterios de aceptación. Deben establecerse los criterios de aceptación para todas las medidas pertinentes y relacionarlo con los objetivos generales de la prueba, los SLA's y los valores de la línea base.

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
Identificar las mediciones y métricas que son relevantes para alcanzar los objetivos de la prueba. Ejemplo:

Medición: Respuestas HTTP por segundo.
Métricas: Respuestas por segundo, tiempo mínimo, tiempo máximo, tiempo promedio, respuesta por códigos HTTP.
Riesgos. Destacar que no se va a medir en el plan de pruebas o qué limitaciones se tienen para considerarlas como parte del análisis.