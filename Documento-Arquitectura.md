[Presentación PPT](https://uniandes-my.sharepoint.com/:p:/g/personal/ja_riverar12_uniandes_edu_co/Ectebn16joNCsT-4wZw-qGcBuDRdVbw2G1dQhYQVqcQpEw?e=Tp3y5B)

# 1. Contexto

El propósito del proyecto es desarrollar una aplicación web escalable que involucre el uso de servidores web y procesos en batch, enfocada en el backend REST y el procesamiento asíncrono. La aplicación se desarrollará utilizando tecnologías como Python y Flask, y se utilizarán herramientas como Celery para el procesamiento asíncrono de tareas.

Se quiere es crear una plataforma web para la International FPV Drone Racing League (IDRL), que permita a los pilotos aficionados de drones exhibir sus videos de carreras FPV y a los espectadores votar por sus videos favoritos. Esta plataforma servirá como un portal centralizado para la selección de los 24 mejores pilotos de cada país participante en el FPV Enthusiast Tour - IDRL, una serie de eventos diseñados para promover el deporte de las carreras de drones FPV en América Latina.

# 2. Requerimientos

| Id   | Nombre                                            | Resumen |
|------|---------------------------------------------------|---------|
| HU01 | Registro de usuarios | Como piloto usuario de la aplicación, quiero poder registrarme a la aplicación para poder tener acceso a los servicios que presta. Al hacer el registro dado que el sistema opera normalmente, quiero que mi registro sea confirmado, esto debe suceder el 100% de las veces. |
| HU02 | Inicio de sesión usuarios​ | Como piloto usuario de la aplicación, quiero poder iniciar sesión en la aplicación para poder realizar las actividades que requiera dentro de la plataforma. Al iniciar sesión, dado que el sistema opera normalmente, quiero que la sesión este cargada en menos de 2 segundos. |
| HU03 | Presentación de videos | Como piloto usuario de la aplicación, quiero poder cargar mis videos de las carreras de drones en la plataforma para poder tenerlo en la plataforma y que sea visible para las personas que votan. Al iniciar subir un video, dado que el sistema opera normalmente, quiero que el video se suba en máximo 20 segundos a la plataforma.​ |
| HU04 | Ajuste de videos | Como usuario de la aplicación, quiero que cada video que suba sea recortado a una duración máxima de 20 segundos y tener una relación de aspecto de 16:9 y que al inicio y al finalizar salga el logo de International FPV Drone Racing League (IDRL). Al modificarse el video. dado que el sistema opera normalmente, quiero que este quede completamente modificado en menos de 30 segundos. |
| HU05 | Votación pública​ | Como usuario visitante, quiero poder votar por mis video favoritos en la aplicación para darle mi voto a los videos que sean de mi preferencia. Al votar por un video, dado que el sistema opera normalmente, quiero que mi voto se vea reflejado en menos de 2 segundos. |
| HU06 | Tabla de posiciones | Como usuario, quiero poder ver la tabla de posiciones de los videos más votados, esto para saber que videos tienes más apoyo y podrían ser premiados. Al haber cambios en la tabla de posiciones, dado que el sistema opera normalmente, quiero que esta se actualice y se refleje el cambio en menos de 0.5 segundos.​ |

# 4. Visión de Arquitectura

## Diagrama Funcional
![image](https://github.com/asmeneses/DroneRacing/assets/142367201/fcd52020-0090-40fe-b670-ea11fd370eef)

## Diagrama de despliegue
![image](https://github.com/asmeneses/DroneRacing/assets/142367201/461d6ebd-3603-418c-88f8-3a9e5d4c0cce)

## Diagrama de Contexto
![image](https://github.com/asmeneses/DroneRacing/assets/142367201/09506952-b733-42fc-bd9d-93afdd932cc4)

## Diagrama de información
![image](https://github.com/asmeneses/DroneRacing/assets/142367201/297a19fc-85e8-4b45-9985-615c70bc8cb9)

