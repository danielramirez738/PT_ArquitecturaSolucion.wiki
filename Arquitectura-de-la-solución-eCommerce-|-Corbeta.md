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

* Incrementar la cohesión y reducir el acoplamiento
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


## Descripción del diagrama - Criterios de Arquitectura de la solución




