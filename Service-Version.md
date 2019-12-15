El modelo `ServiceVersion almacena las versiones del software encontrado a través de escaneos de protocolos, agregando a demás la fecha en la cual éstas fueron lanzadas.

```go
// Service Version Timelines
type ServiceVersion struct {
	ServiceID string    `sql:",pk,notnull,type:varchar(255)"`
	Version   string    `sql:",pk,notnull,type:varchar(255)"`
	Date      time.Time `sql:",pk,notnull"`
	Comments  string
}
```