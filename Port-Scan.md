El modelo `PortScan` almacena los resultados de escaneo de puertos y protocolos sobre una IP en un momento determinado.  Además, almacena datos de software corriendo y su versión, en caso de poder determinarla.

```go
// PortScan represents an open protocol port on a machine with an specific IP in a specific time.
type PortScan struct {
	TaskID         int          `sql:",type:bigint"` // Protocol of the importer session
	Task           *Task        // Task structure
	SourceID       DataSourceID `sql:",pk,notnull,type:bigint"` // A listed source for the data.
	Source         *Source      // Source pointer
	Date           time.Time    `sql:",pk,notnull"`     // Date of the scan
	ScanIP         net.IP       `sql:",pk"`             // IP address used to scan the server
	IP             net.IP       `sql:",pk"`             // Address
	PortNumber     uint16       `sql:",pk,type:bigint"` // Protocol number scanned
	Protocol       PortProtocol `sql:",pk,type:smallint,notnull"`
	Port           *Port
	ServiceActive  bool `sql:",notnull,default:false"`
	ServiceName    string
	ServiceVersion string
	ServiceExtra   string
}
```

