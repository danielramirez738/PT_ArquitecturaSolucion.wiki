# Prueba técnica 

## Alcance funcional de la solución

La compañía requiere realizar ventas de productos al detal a través de internet y de una plataforma de eCommerce, teniendo la trazabilidad del proceso completo, desde la visualización y compra hasta la entrega de los productos al cliente. La compañía cuenta con diferentes unidades de negocio que operan de forma independiente y con modelos operativos diferentes, por lo tanto, se requiere que dicha plataforma sirva para todas las unidades de negocio.

## Consideración del contexto inicial

* Se asume que la estrategia es buscar y evolucionar el camino hacia la nube Para efecto de la ilustración la nube seleccionada será AWS Componentes existentes propuestos en la solución se asume que serán sensible a no continuar con evoluciones y posibles jubilaciones. Ejemplo: Comp Onpremise
* Se asume que no se presentan conceptos o restricciones legales o jurídicos adicionales a considerar 
* Contemplando las diferentes líneas de negocio, se asume una customización media por cada una, por este motivo se contemplan soluciones PaaS más adecuada para la solución. 
* Se asume que no se cuentan con tipo de restricciones de costos para la solución, sin embargo, la propuesta es sensible a proponer la mejor alternativa. 
* Los componentes en iniciativas de transformación como ERP y CRM en onprem, se asumen como monolíticos acoplados en procesos de transformación.
* El diseño de los diagramas atiende como sugerencia el diagrama de referencias de la prueba y notación UML

## Diagrama de contexto

![](https://github.com/danielramirez738/PT_ArquitecturaSolucion/blob/a6f97bde9f4770c822f9ed6522b4fdbb2b5819c6/DContexto.png)

_Diagrama que ilustra en términos generales la solución interacciones y actores principales – Procesos, sistemas y usuario_


## Estilos de arquitectura

* N capas
* Event Driven
* Microservicios
* REST

## Tácticas de Arquitectura

### Integración

* Encapsulamiento
* Adherencia a los estándares - REST
* Orquestación 

### Mantenibilidad

* Alta cohesión y bajo acoplamiento
* Segmentación de responsabilidades
* Segmentación por dominios

### Seguridad

* Autenticación y autorización
* Token control de acceso  
* Auditoria y monitoreo
* Mínimo privilegio
* Cifrado en reposo y transporte
* API Gateway

### Disponibilidad

* Balanceo de cargas
* Redundancia activa
* Asyncronismo 
* Publicador - Suscriptor

## Atributos de calidad
* Auditabilidad
* Disponibilidad
* Seguridad
* Mantenibilidad
* Interoperabilidad

## Otros atributos
* Escalabilidad: Contemplar un crecimiento de manera horizontal, es decir, desplegando nuevos nodos o instancias en caso que la concurrencia y la carga de trabajo se acerque y se mantenga en un 60%. Enfocado en un crecimiento a largo plazo.
* Elasticidad: Aumentar capacidades de componentes para asegurar el servicio. Dicho atributo se contempla para momentos de alta concurrencia, ej: promociones y días especiales black Friday.  En momento de disminuir los picos de concurrencia las capacidades decrecen a las establecidas inicialmente y se realiza el pago por lo usado.

## Arquitectura de solución

![](https://github.com/danielramirez738/PT_ArquitecturaSolucion/blob/c47911852e1633a9d845e610256c69194efa6e80/DcomponentesV2.png)

_Diagrama de componentes_


## Criterios de Arquitectura de la solución

La arquitectura de la solución se propone bajo diferentes criterios, tales como:

* Crear un entorno ecommerce que satisfaga todos los requerimientos funcionales de las diferentes líneas de negocio, buscando una solución flexible y que pueda evolucionar en el tiempo buscando el menor impacto técnico 
* Continuar el camino a la nube
* Disminuir el vendor lock-in 
* No evolucionar datacenter locales y buscar la jubilación de infraestructura

Se propone como capa de presentación la implementación de magento cloud, ecommerce multi tienda desplegados como plataforma en entorno nube de Aws, permitirá customizar según las diferentes líneas de negocio su presentación dentro de un mismo entorno.

Para mejora la experiencia de usuarios se propone la implementación de servicios entrega de contenido como CloudFront, permitirá persistir contenido como imágenes, videos, audios y demás para una respuesta más rápida al momento de consulta de productos en línea. El componente actualizará su contenido casi en tiempo real sin afectar la experiencia del usuario.
Los esquemas de autenticación y autorización de los usuarios se realizarán mediante directorio Activo.

Garantizando unos mejores tiempos de respuesta para transacciones en componentes onpremise, se propone la implementación de Direct Connect, como canal dedicado de comunicación entre entorno cloud-onprem.

Se propone un esquema de API, administrado bajo el componente de integración MuleSoft, dicho esquema contemplara APIs de dominio de negocio, que podrán ser evolutivas y usadas por las diferentes líneas de negocio.

Para esquemas de aliados, se contará de igual Manera con API Partner que podrán ser consumidas o invocadas desde un componente API Gateway, las APIs podrá ser usadas por los diferentes aliados bajo los esquemas b2b, b2c, c2b, c2c.

Pensando en la evolución de negocio y posibles reglas a futuro, se propone una capa de microservicios segmentados por dominios de negocio y relacionada con sus respectiva interface -API – los microservicios contarán con la lógica de negocio por dominio, podrán ser customizables mitigando altos impactos en el diseño de la solución y concentrados las lógicas en componentes con responsabilidades bien definidas.

Buscando consistencia de datos, se propone un esquema de bases de datos relacionados sobre RDS de AWS, las bases de datos transaccionales obedecen a cada uno de los microservicios propuestos, evitando afectaciones por datos compartidos y antipatrones de diseño de software.

Para estrategias de datos, análisis para la toma de decisiones, se proponen un datalake sobre S2 y log de auditoría y seguimiento, los datos será engestados casi en tiempo real, mitigando latencia en las BD relacionales. Adicional, se contemplará una capa de visualización en modalidad SaaS como powerBI, mediante conectores consumir los datos requeridos para la visualización del usuario de negocio.

Buscando mitigar perdidas de datos o peticiones, se propone la creación de un gestor de eventos - quien llevará los tipos de eventos relacionados a la trazabilidad de las compras, de esta manera tendrá un microservicio suscriptor encargado de leer posibles eventos de alto impacto que deba entregarle al microservicio responsable.

Tanto para entornos cloud como onprem se proponen componentes de borde – firewall – para protección y gestión de la red.

El protocolo propuesto para las diferentes peticiones es bajo HTTPS y Oauth2.0 - usuarios cotnraseña y token de expiración en el tiempo.

Para esquemas de monitoreo y auditabilidad, adicionales a los que los servicios nativos de nube cuentan, se propone un esquema de observabilidad con herramientas como Dynatrace, que permitirá conocer el end-to-end del comportamiento de la arquitectura.

El diseño de la arquitectura satisface los requerimientos funcionales y no funcionales considerados, dando Prioridad atributos como la disponibilidad, seguridad y mantenibilidad.

## Calculo de disponibilidad.

![](https://github.com/danielramirez738/PT_ArquitecturaSolucion/blob/main/DisponibilidadLineal.png)

_Bajo el requerimiento de contar con una disponibilidad igual o mayor al 99% se realiza un calculo de disponibilidad lineal partiendo de lo SLA por los componentes más relevantes en entorno cloud, dando como resultado que se cumple de manera satisfactoria la disponibilidad esperada._



## Dominio de integración

![](https://github.com/danielramirez738/PT_ArquitecturaSolucion/blob/main/DC_integracion.png)

- iPaaS Mulesoft: Herramienta para gestionar el ciclo de vida de las APIs, incluyendo su creación, implementación, seguridad, y análisis.

- IBM BUS: plataforma de integración empresarial que facilita la conexión y comunicación entre diferentes aplicaciones, sistemas y servicios, permitiendo tambien llevar el flujo de los datos transaccionales

- API gateway: Punto de entrada único para todos los clientes de las APIs. Su función principal es gestionar y orquestar el tráfico de las solicitudes API hacia los diferentes microservicios en el backend.

- Qeue: Servicio de mensajería o middleware, permite la comunicación y el intercambio de datos entre aplicaciones y sistemas de manera asíncrona mediante el uso de colas. Estos servicios son fundamentales en la arquitectura de microservicios y otros sistemas distribuidos.

## Dominio de seguridad e infraestructura

![](https://github.com/danielramirez738/PT_ArquitecturaSolucion/blob/main/DC_inf_seg.png)

- Firewall: Componente de borde de seguridad de red que monitorea y controla el tráfico de red entrante y saliente basado en reglas de seguridad preestablecidas. permite establecer una barrera entre una red interna confiable y segura y otra red externa, como Internet.

- Active Directory: Componente que proporciona una manera estructurada y centralizada de administrar y organizar recursos de red, como usuarios, así como políticas de seguridad y acceso a estos recursos.

- Direct connect: Permite establecer una conexión de red dedicada y privada entre los entornos cloud y onprem sin pasar por internet.

- EKS: Componente que facilita la ejecución de Kubernetes en AWS sin la necesidad de instalar, operar y mantener sus propio clúster de Kubernetes. EKS permite desplegar, gestionar y escalar aplicaciones basadas en contenedores permitiendo la orquestación de los mismos.

## Dominio de datos

![](https://github.com/danielramirez738/PT_ArquitecturaSolucion/blob/main/DC_data.png)

- RDS: Gestor de bases de datos relacionales con esalamiento vertical-horizontal 
- S3:  Almacenamiento de datos y objetos de gran capacidad con escalamiento casi ilimitado


