[Censys](https://censys.io) es una empresa de escaneo y monitoreo de Internet, fundada por los creadores de [ZMap](https://zmap.io).

## Escaneo de Protocolos (no incluidos por CLCERT)

Esta rutina toma los datos de puertos escaneados directamente de la base de datos BigQuery de Censys, y los agrega como escaneo de puertos al sistema OSR (modelo [PortScan](https://github.com/clcert/osr/wiki/Port-Scan)).

### Parámetros

* **src_ip**: IP para definir como campo `src_ip` de la entrada `PortScan`. Por defecto se asignó el valor de la IP de la página web de Censys, dado que esta organización no comparte datos de IPs usadas.
* **since**: Fecha en formato `YYYYMMDD` desde la cual (inclusive) se importarán los escaneos.
* **until**: Fecha en formato `YYYYMMDD` hasta la cual (inclusive) se importarán los escaneos.

## Escaneo de Protocolos (similares a CLCERT)

Esta rutina procesa datos de protocolos escaneados, como certificados y banners, y los ingresa tanto a la tabla `PortScan` como [Certificate](https://github.com/clcert/osr/wiki/Certificate).

### Parámetros

* **src_ip**: IP para definir como campo `src_ip` de la entrada `PortScan`. Por defecto se asignó el valor de la IP de la página web de Censys, dado que esta organización no comparte datos de IPs usadas.
* **since**: Fecha en formato `YYYYMMDD` desde la cual (inclusive) se importarán los escaneos.
* **until**: Fecha en formato `YYYYMMDD` hasta la cual (inclusive) se importarán los escaneos.


