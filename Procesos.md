Los _procesos_ del sistema OSR corresponden a conjuntos de instrucciones que operan sobre una o más entradas de datos enviando nueva información por una o más salidas de ellos.

## Tipos de Procesos

El sistema OSR no distingue entre tipos de procesos en su implementación, pero para su facilidad de uso, éstos se agruparon en tres conjuntos:
 * **[Procesos de Importación](https://github.com/clcert/osr/wiki/De-Importaci%C3%B3n)**: Son los procesos que reciben de entrada fuentes de datos de escaneo y poseen como salida asignada una o más conexiones a bases de datos usada para almacenar la información de los escaneos.
* **[Procesos de Transformación](https://github.com/clcert/osr/wiki/De-Transformación)**: Son procesos que reciben de entrada datos de la misma base de datos, y poseen como salida otros modelos de la base de datos o archivos CSV.

## Estructura de un proceso

Los procesos como estructura están definidos en el archivo `osr/tasks/process.go` de la siguiente forma:

```go
type Process struct {
	Name            string               // Readable name for the importer command
	Command         string               // The name you write when you want to execute the command
	Description     string               // A description for the importer routine
	URL             string               // If exists, a URL related with the source of the data
	DefaultSourceID models.DataSourceID  // Provider ID. Allows to Providers model to get it or register it.
	Execute         func(*Context) error // An action to be executed when this command is called.
	NumSources      int                  // Number of allowed sources on this task. If negative, it's unlimited.
	NumSavers       int                  // Number of allowed savers on this task. If negative, it's unlimited.
}
```

Los campos de la estructura representan lo siguiente:
* `Name`: Nombre legible del proceso. Se usa en los logs.
* `Command`: Cadena de texto única usada para ejecutar el proceso al correr `osr task <command>`.
* `Description`: Descripción legible del proceso. Se usa en los logs.
* `URL`: Sitio web con más información sobre el proceso, sus datos, etc.
* `DefaultSourceID`: En caso que el archivo de configuración de la tarea no explicite la fuente del proceso, se usará este ID.
* `Execute`: Método que recibe un contexto que es el que se ejecuta al ejecutar el proceso.
* `NumSources` y `NumSavers`: Número requerido de entradas o salidas para el sistema.

## Registro de Procesos

Para registrar un proceso, es necesario crear una instancia de la estructura `Process` en `tasks/registered`. Esto se suele hacer creando un archivo en la carpeta de categoría correspondiente, y luego creando un archivo con el nombre del proveedor en caso de no existir. Finalmente, se agrega la siguiente línea al `init` de este archivo.

```go
	tasks.Registered.Register(
		&tasks.Process{
			Name:            "Process",
			Command:         "category/name",
			Description:     "Process Description",
			DefaultSourceID: models.CLCERT,
			Execute:         processPkg.Execute,
			NumSources:      1,
			NumSavers:       1,
		},
	)
```

En caso de haber creado un nuevo módulo (carpeta), se debe agregar como import forzado al archivo `tasks/registered/root.go`. Esta es la definición actual:

```go
import (
	_ "github.com/clcert/osr/tasks/registered/exporter"
	_ "github.com/clcert/osr/tasks/registered/importer"
	_ "github.com/clcert/osr/tasks/registered/transform"
)
```