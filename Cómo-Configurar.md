Actualmente, OSR está configurado para usar solamente una base de datos de tipo [PostgreSQL](https://postgresql.org). La creación de tablas e ingreso de datos se realiza utilizando la librería [go-pg](https://github.com/go-pg/pg).

# Inicializar el Archivo de Configuración

`osr initdb`

# Inicializar tablas en base de datos

Para inicializar las tablas en la base de datos, se ejecuta el comando `osr models createdb`. Esto creará las bases de datos declaradas en los modelos y los índices correspondientes.