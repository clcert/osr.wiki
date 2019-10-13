Para inicializar el OSR, luego de haber clonado el código, se necesita crear un **archivo de configuración** en alguna de las siguientes carpetas:

* `/etc/osr`
* `/home/<usuario>/.osr/`
* `[directorio-actual]/`

El archivo de configuración debe llamarse *config*, pero puede estar en cualquier formato aceptado por [Viper](https://github.com/spf13/viper). En el repositorio hay un archivo de configuración de ejemplo, denominado `config.sample.yml`.


# Archivo de Configuración

El archivo de configuración de OSR posee actualmente las siguientes propiedades:

* **databases**: Diccionario con las bases de datos asociadas al sistema. Actualmente se encuentra funcional solamente el tipo `postgres`.
  * **postgres**: Configuración de la base de datos Postgres del sistema.
    * **server**: Dirección del servidor de la base de datos
    * **port**: Puerto usado por la base de datos.
    * **dbname**: Nombre de la base de datos usada
    * **dbwriter**: Credenciales usadas para escribir en la base de datos. Posee campos username y password.
    * **dbreader**: Credenciales usadas para leer de la base de datos. Útiles si se quiere limitar que un proceso escriba por accidente en una de ellas. Posee campos username y password.
* **folders**: Carpetas usadas por el sistema.
  * **home**: Carpeta raíz donde el sistema guardará todas sus configuraciones y archivos.
  * **keys**: Carpeta dentro de `home` en que se guardarán las llaves usadas para conexiones remotas.
  * **logs**: Carpeta dentro de `home` donde se guardan los logs del sistema.
  * **logs**: Carpeta dentro de `home` donde se guardan los logs del sistema.
  * **logs**: Carpeta dentro de `home` donde se guardan los logs del sistema.