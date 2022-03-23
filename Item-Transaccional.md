Antes de iniciar a ver las funcinalidad de este template, es importante aprender qué es un ***item transaccional*** (***Transaction Item / Trx Item***).

#¿Qué es una transacción?
Una transacción representa la cantidad mínima (atómica) de datos y los pasos necesarios para procesar los datos, para cumplir una sección de un proceso empresarial.

~~~
Un ejemplo típico sería un proceso que lee un único correo electrónico de un buzón de correo y extrae datos de él.
~~~



Llamamos a los datos atómicos porque, una vez procesados, la suposición es que ya no los necesitaremos en el futuro con el proceso empresarial. 

Teniendo en cuenta los pasos de un proceso empresarial y cómo se repiten, podemos dividir los procesos empresariales en tres categorías:

###- Lineal
Los pasos del proceso se realizan una sola vez y, si existe la necesidad de procesar datos diferentes, la automatización debe ejecutarse de nuevo. Por ejemplo, si volvemos al ejemplo de correo electrónico de la introducción de este capítulo y llega un nuevo correo electrónico, la automatización debe ejecutarse de nuevo para procesarlo. 

Los procesos lineales suelen ser simples y fáciles de implementar, pero no muy adecuados para situaciones que requieren repeticiones de pasos utilizando datos diferentes.

![lINEAL.png](/.attachments/lINEAL-51963c7a-1d46-412f-ac4c-cc42a9ba925e.png =180x)


###- Iterativo
Los pasos del proceso se realizan varias veces, pero cada vez se utilizan elementos de datos diferentes. Por ejemplo, en lugar de leer un solo correo electrónico en cada ejecución, la automatización puede recuperar varios correos electrónicos y recorrerlos en iteración realizando los mismos pasos. 

Este tipo de proceso se puede implementar con un bucle simple, pero tiene la desventaja de que, si se produce un problema al procesar un elemento, se interrumpe todo el proceso y los demás elementos permanecen sin procesar.

![iTERATIV.png](/.attachments/iTERATIV-d1bfbf0f-ad24-4e56-a6cc-db89ded7e2e8.png =200x)

###- Transaccional
De forma similar a los procesos iterativos, los pasos de los procesos transaccionales se repiten varias veces en diferentes elementos de datos. Sin embargo, la automatización está diseñada para que cada pieza repetible se procese de forma independiente.

Estas partes repetibles se denominan transacciones. Las transacciones son independientes entre sí porque no comparten ningún dato ni tienen ninguna orden en particular para procesar.

![tRANSACCIONAL.png](/.attachments/tRANSACCIONAL-01cb8968-601f-4a6d-8775-24947179ee27.png =500x)


Las tres categorías de procesos se pueden ver como etapas de madurez de un proyecto de automatización, comenzando con tareas lineales simples, que luego se repiten varias veces y finalmente evolucionan hasta convertirse en un enfoque transaccional.

Sin embargo, esta no es una regla absoluta para todos los casos y la categoría debe elegirse de acuerdo con las características del proceso (por ejemplo, datos que se procesan y frecuencia de las repeticiones) y otros requisitos pertinentes (por ejemplo, facilidad de uso y robustez).


#¿Cuáles son algunos escenarios empresariales en los que usaré el procesamiento de transacciones?

- Debe leer los datos de varias facturas que se encuentran en una carpeta e introducir esos datos en otro sistema. Cada factura se puede ver como una transacción, porque hay un proceso repetitivo para cada una de ellas (es decir,  extraer datos e introducirlos en otro lugar).
- Hay una lista de contactos y sus direcciones de correo electrónico en una hoja de cálculo y es necesario enviar un correo electrónico a cada uno de ellos junto con un mensaje personalizado. Los pasos de este proceso (es decir, obtener datos de la hoja de cálculo, crear mensajes personalizados y enviar correos electrónicos) son los mismos para cada contacto, por lo que cada fila de la hoja de cálculo se puede considerar una transacción.

- Cuando se busca un nuevo apartamento, se puede utilizar un robot para realizar una búsqueda de acuerdo con algunos criterios y, para cada resultado de la búsqueda, el robot extrae la información sobre la propiedad e inserta los datos en una hoja de cálculo. En este caso, la página de detalles de cada propiedad constituye una transacción.