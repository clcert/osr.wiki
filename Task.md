El modelo `Task` guarda una lista de la información de las tareas ejecutadas por el sistema, con un identificador incremental, su fecha de inicio, su fecha de término y estado.

Los estados definidos por el sistema son:

```go
// This constants represent the current status of
// the task session.
const (
	PROCESSING TaskStatus = iota // The task is being processed
	SUCCESS                      // The task finished and it was successful
	FAIL                         // The task finished, but it failed.
)
```

La estructura que almacena esta información es la siguiente:

```go
// The struct represents an task session
type Task struct {
	ID        int                         // The unique Number of the task session
	StartDate time.Time                   // Task Session start date
	EndDate   time.Time                   // Task Session end date
	Status    TaskStatus `sql:",notnull"` // Task session status
}

```
