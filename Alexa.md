[Alexa Internet](https://alexa.com) es una empresa de análisis de tráfico de internet, parte de [Amazon](https://amazon.com).

## Rutina de Rankings

`osr task import/alexa-rankings [-p tld:cl,ar,bo]`

Esta empresa entrega de forma semanal un ranking del millón de dominios más visitados. El cual se puede descargar desde [este enlace]('http://s3.amazonaws.com/alexa-static/top-1m.csv.zip).

La metodología de obtención de estos dominios es a través de estadísticas de uso de personas que tienen la extensión de navegador de Alexa instalada en sus computadores.

Esta rutina recibe el ZIP en el cual se sube el ranking Alexa, el cual descomprime en busca del archivo `top-1m.csv`, el cual está compuesto por filas con 2 valores: lugar en el ranking y dominio. Los dominios se suben al modelo [Domain](https://github.com/clcert/osr/wiki/Domain).

### Parámetros de Rutina

* **tlds**: Lista separada por comas con TLDs a importar. Si está vacía, se importan solo los `.cl`.

