**Robotic Enterprise Framework** es una plantilla de proyecto basada en **Máquinas de estados**. Está creada para adaptar todas las mejores prácticas relacionadas con el registro, el manejo de excepciones, la inicialización de aplicaciones y otros a escenarios de trabajo complejos.

La plantilla contiene varios contenedores de Estado prefabricados para la inicialización de aplicaciones, la recuperación de datos de entrada, su tratamiento y el cierre de la transacción. Todos estos Estados están conectados a través de múltiples Transiciones que cubren casi cualquier necesidad en un escenario de automatización estándar. También hay múltiples **flujos de trabajo invocados**, cada uno de los cuales gestiona aspectos concretos del proyecto.


![](https://drive.google.com/file/d/1z-k-lXiamOHkXJs6EzH2X9TDjFXhgK0b/view?usp=sharing)
![ReFramewokr.png](/.attachments/ReFramewokr-18fd0729-f13b-4f0b-9bab-16e830cda780.png )


La plantilla está disponible tanto para proyectos **VB** como **C#**. Además, es compatible con Carpetas modernas en Orchestrator.

Las dependencias predeterminadas de un proyecto de **Robotic Enterprise Framework** son: **UiPath.Excel.Activities, UiPath.System.Activities y UiPath.UIAutomation.Activities**.

Para comprender mejor cómo podemos usar REFramework, vamos a repasar el siguiente escenario:

>Hay una lista de contactos y sus direcciones de correo electrónico en una hoja de cálculo. Es necesario enviar un correo electrónico a cada uno de ellos con un mensaje personalizado basado en una plantilla. 

1. Initialization
El bot leerá los datos de la hoja de cálculo y leerá la plantilla de correo electrónico desde un archivo de texto plano.
2. Get Data
El bot obtendrá un registro de la hoja de cálculo que contiene el nbombre y el correo electrónico de un contacto.
3. Process Data
El bot insertará el nombre y el correo electrónico del contacto en la plantilla de correo electrónico para crear un mensaje personalizado.
Después de eso, el bot enviará el correo electrónico usando este mensaje.
4. End Process
Una vez procesados todos los registros dentro de la hoja de cálculo, el bot finaliza la ejecución. Dado que los correos electrónicos pueden ser enviados directamente por el bot, no hay necesidad de cerrar ninguna aplicación de correo electrónico

Viendolo desde un modo ***diagrama de flujo***:

![Flow.png](/.attachments/Flow-e4741fea-13b7-4ff9-80c1-c07ef1144342.png =700x)

#Caracteristicas del Framework
##Configuración
En muchos procesos, es común tener ciertas configuraciones y valores de configuración que se leen durante la fase de inicialización. Entre los ejemplos de configuración se incluyen las direcciones URL para acceder a aplicaciones web, nombres de cola de Orchestrator y mensajes de registro predeterminados.

REFramework realiza un seguimiento de estos datos leyéndolos desde un archivo de configuración (Config.xlsx) y almacenándolos en un objeto Diccionario (config.) que se comparte entre los diferentes estados. Esto ofrece una manera fácil de mantener los proyectos cambiando los valores en el archivo de configuración en lugar de modificar los flujos de trabajo directamente.


##Notificación constante del estado de ejecución

Una de las caracterizticas de REFramework, es que te permite mantenerte informado (a un nivel técnico) el estado de ejecución de tu bot, esto habilitando los correos por defecto que envía el REFramewor, adjuntando un pequeño log:
 - Al iniciar su ejecución
![Starts.png](/.attachments/Starts-17d8a6f0-9e39-4067-9f09-6fa15f6220eb.png =300x)
 - Al encontrar algun error de sistema/negocio
![Error.png](/.attachments/Error-3a11730f-0229-4e27-9b19-8a0b006d3893.png =300x)
 - Al finalizar su ejecución
![Notification Mail.png](/.attachments/Notification%20Mail-c58d47e0-303f-42e5-b9a1-b9271e4ea6c2.png =300x)




##Registro
Otra característica eficaz de REFramework es el mecanismo de registro integrado. La mayoría de los flujos de trabajo que componen el marco usan actividades "Log Message" que generan detalles de lo que está sucediendo en cada paso de la ejecución.

Esto se puede utilizar no solo para encontrar problemas y ayudar en el proceso de depuración, sino también para crear visualizaciones e informes sobre la ejecución del proceso (por ejemplo, cuántas facturas se procesan cada día, cuántos errores se producen y cuáles son las principales causas de los errores) y sobre el propio proceso (por ejemplo, cuál es el valor agregado de todos los informes procesados en un mes).


##Excepción empresarial y de aplicación

Durante la ejecución de la mayoría de los procesos, puede haber situaciones que no forman parte del flujo de ejecución normal y que necesitan ser abordadas para lograr una automatización más robusta.

Por ejemplo, considere un proceso que utiliza algunas aplicaciones web, pero en un momento determinado el explorador web se bloquea. Si una actividad (por ejemplo, Clic) intenta interactuar con una aplicación inmovilizada, probablemente producirá un error y devolverá una excepción. REFramework se diseñó para habilitar la recuperación de excepciones al intentar procesar la transacción de nuevo (es decir, reintentar) o al omitir esa transacción.

 Si la causa del problema se puede solucionar reiniciando las aplicaciones, el marco lo hace automáticamente e intenta procesar de nuevo la misma transacción. Estas excepciones se denominan excepciones de aplicación.

Si el problema está relacionado con los datos en sí o con un requisito empresarial subyacente (por ejemplo, no procesar facturas con un valor superior a un importe determinado), esa transacción se omite y el marco pasa a la siguiente transacción. Estas excepciones se denominan excepciones de reglas empresariales.