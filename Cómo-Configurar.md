Actualmente, OSR está configurado para usar solamente una base de datos de tipo [PostgreSQL](https://postgresql.org). La creación de tablas e ingreso de datos se realiza utilizando la librería [go-pg](https://github.com/go-pg/pg).

# Inicializar el Archivo de Configuración

El [archivo de configuración](https://github.com/clcert/osr/wiki/Archivo-de-Configuraci%C3%B3n) guarda información sobre el funcionamiento del sistema. Este archivo debiese de estar en alguna de las siguientes rutas:

* `/etc/osr`
* `/home/<usuario>/.osr/`
* `[directorio-actual]/`

El archivo de configuración debe llamarse *config*, pero puede estar en cualquier formato aceptado por [Viper](https://github.com/spf13/viper).

Para inicializar el archivo de configuración, se debe usar `osr initdb`, comando que permite crear las bases de datos y los usuarios del sistema OSR. El comando pedirá interactivamente el ingreso de datos del usuario `root` de la base de datos Postgresql, para lo que creará dos tipos de usuarios:
* El usuario `osr_writer` es un usuario usado por los procesos de importación, el cual tiene permisos de lectura y escritura sobre todas las tablas del sistema.
* El usuario `osr_reader` es un usuario usado por los procesos que no requieren escribir en la base de datos (como `osr query`).

# Inicializar base de datos

Para inicializar la base de datos, se ejecuta el comando `osr models createdb`. Esto creará las bases de datos declaradas en los modelos y los índices correspondientes.

** Importante: Debido a un bug de implementación, los permisos a `osr_reader` sobre las tablas nuevas no son concedidos de manera automática, por lo que hay que concederlos a cada tabla luego de su creación.**

# Crear Tablas de Modelos

Tanto en el primer uso como cada vez que se cree un nuevo modelo, se tienen que inicializar las tablas y los indices de los modelos registrados. Esto se hace ejecutando el comando `osr models createdb`. En caso que las tablas ya existan, este comando no hace nada.