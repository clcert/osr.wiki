Los **Procesos de Importación** están encargados de ingresar al sistema OSR los datos de reportes de escaneos y malware de fuentes internas y externas. 

Para ello, cada proceso de importación debe estar consciente del formato general en que estos datos está estructurado, de forma de crear una estructura basada en algún modelo existente en el sistema para su posterior importación a la base de datos. 

El proceso de importación debe cumplir las siguientes características:

* **Idempotencia**: La ejecución de un proceso de importación sobre la misma entrada más de una vez debiese de tener el mismo efecto que su ejecución una sola vez de forma correcta. De esta forma, es posible reejecutar el proceso en caso de caídas sin preocuparse de corrupción en los datos o información duplicada
* **Resistencia a datos mal formados**: El proceso debe reconocer cuándo los datos recibidos no corresponden a lo esperado, ignorando la fila de datos o el archivo recibido en vez de detener su ejecución.
* **Resistencia a desconexiones e interrupciones inesperadas**: En caso de problemas de conectividad o energía eléctrica, los procesos de importación deben estar programados para guardar la mayor cantidad de información posible.

Las categorías de procesos de importación definidas en estos momentos son las siguientes:

     * **[Alexa](https://github.com/clcert/osr/wiki/Alexa)**: Importa rankings de dominios de Alexa.
     * **[Censys](https://github.com/clcert/osr/wiki/Censys)**: Importa escaneos de protocolos de la fuente Censys.
     * **[CIDR Report](https://github.com/clcert/osr/wiki/CIDR-Report)**: Importa datos de Sistemas Autónomos desde la página [CIDR Report](https://www.cidr-report.org/as2.0/).
     * **[CLCERT](https://github.com/clcert/osr/wiki/CLCERT)**: Importa datos recopilados por el CLCERT (Escaneo de puertos, protocolos, darknet).
     * **[Maxmind](https://github.com/clcert/osr/wiki/Maxmind)**: Importa datos de ASN-Subred y ASN-País de Maxmind.
     * **[NIC Chile](https://github.com/clcert/osr/wiki/NIC-Chile)**: Importa datos de dominios de la página de NIC Chile.
     * **[Reportes Malware Fuente \#1](https://github.com/clcert/osr/wiki/Reportes-Malware-Fuente-#1)**: Importa datos de malware de la fuente reservada \#1.
     * **[Reportes Malware Fuente \#2](https://github.com/clcert/osr/wiki/Reportes-Malware-Fuente-#2)**: Importa datos de malware de la fuente reservada \#2.