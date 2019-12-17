Cada función `Execute` de un proceso recibe una estructura de tipo *contexto*, la cual contiene información importante coin respecto a la instancia de ejecución del mismo.

Esta estructura está definida en `tasks/context.go` y posee los siguientes campos:

```go
type Context struct {
	Process *Process // A reference to the Process struct which called the Task Method.
	Index   int
	Task    *Task            // A reference to the task context.
	Sources []sources.Source // A list of sources with the data to import.
	Savers  []savers.Saver   // A list of savers used to store the processed data
	Params  utils.Params     // A list of args
	Log     *logs.OSRLog     // Log used in the process(es) execution
}
```

* **Process*: Referencia a la definición del proceso ejecutado.
* **Index**: Posición en la tarea de la instancia de proceso ejecutado.
* **Sources**: Lista de entradas definidas en esta instancia de ejecución del proceso.
* **Savers**: Lista de salidas definidas en esta instancia de ejecución del proceso.
* **Params**: Lista de parámetros definidos al ejecutar este proceso
* **Log**: Referencia al `log` asociado a este proceso. 