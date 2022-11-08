# Descripción detallada de cada función


## Análisis de archivos en general

Para esta función es necesario contar con una llave API de [virus total](www.virustotal.com).

Una vez iniciada la función en el modo interactivo, se le pide al usuario que ingrese el nombre (si el archivo está en el mismo directorio de ejecución) o ruta del archivo.

En caso de utilizar el programa a través de parámetros, los archivos se tomarán automáticamente según corresponda.

Posteriormente se le pedirá al usuario que ingrese su llave API (en caso de que no lo haya hecho ya).

El resultado se arrojará en la salida correspondiente.


## Análisis de imágenes

Esta función permite extraer los metadatos que contenga una imagen.

Una vez iniciada la función en el modo interactivo, se le pide al usuario que ingrese el nombre (si la imagen está en el mismo directorio de ejecución) o ruta de la imagen.

En caso de utilizar el programa a través de parámetros, la imagen se tomará automáticamente según corresponda.

El resultado se arrojará en la salida correspondiente.


## Análisis de páginas web

Esta función realiza un escaneo de riesgo de links a través de virus total.

Para esta función es necesario contar con una llave API de [virus total](www.virustotal.com).

Una vez iniciada la función en el modo interactivo, se le pide al usuario que ingrese el link a escanear

En caso de utilizar el programa a través de parámetros, los links que se encuentren se tomarán automáticamente.

Es importante resaltar que los links deben contener al inicio http[s]:// para poder ser analizados, de lo contrario, el link se omitirá.

Posteriormente se le pedirá al usuario que ingrese su llave API (en caso de que no lo haya hecho ya).

El resultado se arrojará en en un archivo xlsx (excel) en la ruta del script.


## Análisis de PDFs

Esta herramienta permite extraer los metadatos de archivos PDF.

Una vez iniciada la función en el modo interactivo, se le pide al usuario que ingrese el nombre (si el archivo está en el mismo directorio de ejecución) o ruta del archivo.

En caso de utilizar el programa a través de parámetros, el archivo se tomará automáticamente según corresponda.

El resultado se arrojará en la salida correspondiente.

## Análisis de IPs

Esta función permite analizar IPs a través de nmap, dándonos como resultado cuáles son los puertos abiertos.

Una vez iniciada la función en el modo interactivo, se le pide al usuario que ingrese la IP y se validará su formato.

En caso de utilizar el programa a través de parámetros, la IP se tomará automáticamente según corresponda.

El resultado se arrojará en la salida correspondiente.


## Análisis de procesos

Función exclusiva para ejecuciones en windows y de forma interactiva.

Una vez seleccionada esta función, se redirigirá a un segundo menú de procesos, donde se le da a escoger de qué forma quiere administrar los procesos.

- Mostrar todos
- Buscar un proceso por nombre
- Iniciar un proceso
- Detener un proceso 

La salida de esta función es directamente en consola.