La categoría de procesos e importación `CLCERT` incluye todos los escaneos realizados internamente por la organización.

## Darknet CLCERT

Importa los headers de los paquetes TCP capturados por la `darknet`del CLCERT. Para ello, procesa secuencialmente un archivo `.pcap`, agrupa headers de paquetes muy similares y los guarda como una estructura de tipo [Darknet](https://github.com/clcert/osr/wiki/Darknet-Packet) utilizando la librería [gopacket](https://github.com/google/gopacket).|


### Parámetros

* **numWorkers**: Cantidad de threads para lanzar el procesamiento de headers.

## Importar RRs DNS

### Parámetros

* **OnlyIPASN**: Se salta la importación de datos nuevos, creando solamente una tabla intermedia con IPs y ASNs según última infomración de MaxMind.


## Categorías de Dominios

### Parámetros

## Escaneos de Puertos de ZMap 

### Parámetros

## Escaneos de Protocolos de _Grabber_

### Parámetros