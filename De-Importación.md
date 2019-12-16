Los **Procesos de Importación** están encargados de ingresar al sistema OSR los datos de reportes de escaneos y malware de fuentes internas y externas. 

Para ello, cada proceso de importación debe estar consciente del formato general en que estos datos está estructurado, de forma de crear una estructura basada en algún modelo existente en el sistema para su posterior importación a la base de datos. 

El proceso de importación debe cumplir las siguientes características:

* **Idempotencia**: La ejecución de un proceso de importación sobre la misma entrada más de una vez debiese de tener el mismo efecto que su ejecución una sola vez de forma correcta. De esta forma, es posible reejecutar el proceso en caso de caídas sin preocuparse de corrupción en los datos o información duplicada
* **Resistencia a datos mal formados**: El proceso debe reconocer cuándo los datos recibidos no corresponden a lo esperado, ignorando la fila de datos o el archivo recibido en vez de detener su ejecución.
* **Resistencia a desconexiones e interrupciones inesperadas**: En caso de problemas de conectividad o energía eléctrica, los procesos de importación deben estar programados para guardar la mayor cantidad de información posible.