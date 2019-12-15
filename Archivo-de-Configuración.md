
El archivo de configuración de OSR posee actualmente las siguientes propiedades:

* **databases**: Diccionario con las bases de datos asociadas al sistema. Actualmente se encuentra funcional solamente el tipo `postgres`.
  * **postgres**: Configuración de la base de datos Postgres del sistema.
    * **server**: Dirección del servidor de la base de datos
    * **port**: Puerto usado por la base de datos.
    * **dbname**: Nombre de la base de datos usada
    * **writer**: Credenciales usadas para escribir en la base de datos. Posee campos username y password.
    * **reader**: Credenciales usadas para leer de la base de datos. Útiles si se quiere limitar que un proceso escriba por accidente en una de ellas. Posee campos username y password.
* **folders**: Carpetas usadas por el sistema.
  * **home**: Carpeta raíz donde el sistema guardará todas sus configuraciones y archivos.
  * **keys**: Carpeta dentro de `home` en que se guardarán las llaves usadas para conexiones remotas.
  * **logs**: Carpeta dentro de `home` donde se guardan los logs del sistema.
  * **queries**: Carpeta dentro de `home` donde se guardan las consultas de bases de datos recurrentes.
  * **scripts**: Carpeta dentro de `home` donde se guardan los scripts enviados a dispositivos remotos.
  * **tasks**: Carpeta dentro de `home` donde se guardan las definiciones de las tareas.
* **mailer**: Definiciones de configuración del sistema de notificaciones a través de correo electrónico
  * **credentials**: Credenciales SMTP usadas para enviar las notificaciones.
     * **email**: Correo usado como remitente.
     * **name**: Nombre usado como remitente.
     * **username**: Nombre de usuario para identificarse en servidor SMTP.
     * **password**: Contraseña de la cuenta SMTP.
     * **server**: FQDN usado como servidor.
     * **port**: Puerto usado en el servidor.
  * **notifylevel**: Nivel de notificación. Si es 0 se mandan mensajes por todo tipo de notificaciones.
* **models**: Configuraciones relacionadas con la creación y el uso de los modelos.
* **remote**: Lista que contiene configuraciones relacionadas con conexiones remotas a servidores. Cada elemento de la lista sigue esta estructura:
    * **address**: IP de la máquina remota.
    * **name**: Nombre que se usará en el sistema para referirse a esta máquina remota
    * **username**: Nombre de usuario con el cual se conectará a esta máquina.
* **mailer**: Corresponde a los datos necesarios para enviar y recibir correos electrónicos de notificación.
    * **Credentials**: Contiene las credenciales SMTP para el envío de los correos electrónicos.
        * **email**: Corresponde al E-mail declarado como remitente en el correo electrónico.
        * **name**: Corresponde al nombre declarado como remitente en el correo electrónico.
        * **password**: La contraseña usada por el usuario que envía el correo electrónico
        * **port**: Puerto usado por el servidor SMTP.
        * **server**: FQDN usado por el servidor SMTP.
        * **username**: Usuario usado por el servidor SMTP.
    * **emails**: Lista con los correos a los cuales se enviarán notificaciones.
* **models**: Corresponde a configuración específica para cada modelo registrado. Cada elemento en esta sección del archivo de configuración tiene como llave el nombre del modelo en minúsculas, y como valor una estructura con los siguientes campos:
    * ** BeforeCreate**: Corresponde a una lista de `queries` a ejecutar antes de la creación del modelo. Cada `query` de la lista tiene el mismo formato de los `queryConfig` vistos en los archivos de tareas, con los campos `path` y `whitelist`.
    * ** BeforeCreate**: Corresponde a una lista de `queries` a ejecutar después de la creación del modelo. Cada `query` de la lista tiene el mismo formato de los `queryConfig` vistos en los archivos de tareas, con los campos `path` y `whitelist`.