
## ASNs
[CIDR Report](https://www.cidr-report.org/as2.0/) es una organización que monitorea las tablas de ruta usadas por nodos principales de la Internet de forma periódica. Así mismo, posee una [lista HTML](https://www.cidr-report.org/as2.0/autnums.html) con todos los ASN registrados.

El proceso `import/cidr-report-asns` interpreta el HTML de esta lista utilizando la librería [goquery](https://github.com/PuerkitoBio/goquery), extrayendo número y nombre de todos los Sistemas Autónomos listados, creando instancias de tipo [ASN](https://github.com/clcert/osr/wiki/ASN).