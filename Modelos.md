Los modelos son las estructuras con las cuales se trabaja en el sistema. Estos siguen la estructura definida por la librería [go-pg](https://github.com/go-pg/go-pg).

# Modelos Existentes

Los modelos existentes a la fecha son:

  * **[ASN](https://github.com/clcert/osr/wiki/ASN)**: Lista de _Sistemas Autónomos_ registrada en el OSR
  * **[Lista Negra](https://github.com/clcert/osr/wiki/Blacklist)**: Lista de subredes que no deben ser escaneadas por ningún motivo
  * **[Certificados](https://github.com/clcert/osr/wiki/Certificate)**: Almacenamiento de los certificados y sus metadatos recopilados en los escaneos de protocolos seguros.
  * **[Contactos](https://github.com/clcert/osr/wiki/Contact)**: Lista de contactos registrados en el sistema, con el objetivo de notificar en caso de encontrar algúna irregularidad en escaneos en las subredes administradas por ellos.
  * **[Países](https://github.com/clcert/osr/wiki/Country)**: Lista de países, junto con su ID según la tabla de [GeoNames](https://geonames.org)
  * **[Header de Darknet](https://github.com/clcert/osr/wiki/Darknet-Packet)**: Almacenamiento de los headers de Darknet escaneados.
  * **[RRs de DNS](https://github.com/clcert/osr/wiki/DNS-RR)**: Almacenamiento de los valores obtenidos por consultas DNS en el sistema.
  * **[Dominio](https://github.com/clcert/osr/wiki/Domain)**: Almacenamiento de dominios en el sistema.
  * **[Categoría de Dominio](https://github.com/clcert/osr/wiki/Domain-Category)**: Lista de categorías asignables a los dominios del sistema.
  * **[Ranking de Dominio](https://github.com/clcert/osr/wiki/Domain-Ranking)**: Lista de rankings de popularidad de dominios según alguna fuente externa.
  * **[Dominio a Categoría](https://github.com/clcert/osr/wiki/Domain-to-category)**: Tabla intermedia que conecta un dominio con una categoría.
  * **[Puerto](https://github.com/clcert/osr/wiki/Port)**: Lista de puertos y los protocolos asociados a ellos.
  * **[Escaneo de Puertos](https://github.com/clcert/osr/wiki/Port-Scan)**: Almacenamiento de los escaneos de puertos realizados.
  * **[Entrada de Reporte](https://github.com/clcert/osr/wiki/Report-Entry)**: Almacenamiento de datos de malware recibidos.
  * **[Tipo de Reporte](https://github.com/clcert/osr/wiki/Report-Type)**: Lista con los tipos de reporte de malware soportados.
  * **[Servicio](https://github.com/clcert/osr/wiki/Service)**: Lista de software monitoreado por el sistema
  * **[Versiones de Servicio](https://github.com/clcert/osr/wiki/Service-Version)**: Lista de versiones histórica para cada software monitoreado por el sistema.
  * **[Fuente](https://github.com/clcert/osr/wiki/Source)**: Lista de fuentes que proveen datos al sistema
  * **[ASN de Subred](https://github.com/clcert/osr/wiki/Subnet-ASN)**: Tabla que asocia una ASN a cada subred monitoreada.
  * **[Contacto para Subred](https://github.com/clcert/osr/wiki/Subnet-Contact)**: Tabla que asocia un contacto a cada subred monitoreada.
  * **[País de Subred](https://github.com/clcert/osr/wiki/Subnet-Country)**: Tabla que asocia un país a cada subred monitoreada.
  * **[Tarea](https://github.com/clcert/osr/wiki/Task)**: Tabla con todas las tareas ejecutadas por el sistema, su fecha de inicio, de término y estado.


# Agregar un nuevo modelo