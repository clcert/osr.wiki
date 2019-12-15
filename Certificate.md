El modelo `Certificate` agrupa los resultados de escaneos de certificados de escaneos sobre protocolos seguros. 

Este modelo define un conjunto de estados asignados a los certificados escaneados, los cuales definen errores comunes en su validación:

```go
type CertStatus int
const (
	CertUnknownError CertStatus = iota
	CertValid\
	CertExpired
	CertSelfSigned
	CertUnparseable
	CertEmptyChain
	CertUnknownAuthority
	CertNotAuthorizedToSign
)
```

La definición de la estructura `certificate` es la siguiente:

```go
// PortScan represents an open protocol port on a machine with an specific IP in a specific time.
type Certificate struct {
	TaskID             int                     `sql:",notnull,type:bigint"` // Protocol of the importer session
	Task               *Task                   // Task structure
	SourceID           DataSourceID            `sql:",pk,notnull,type:bigint"` // A listed source for the data.
	Source             *Source                 // Source pointer
	Date               time.Time               `sql:",pk,notnull"`     // Date of the scan
	ScanIP             net.IP                  `sql:",pk"`             // IP address used to scan the server
	IP                 net.IP                  `sql:",pk"`             // Address
	PortNumber         uint16                  `sql:",pk,type:bigint"` // Protocol number scanned
	Port               *Port                   // Port object
	Status             CertStatus              `sql:",notnull"`
	KeySize            int                     `sql:",notnull"` // Key Size
	ExpirationDate     time.Time               `sql:",notnull"` // Expiration Date
	OrganizationName   string                  `sql:",notnull"` // Organization Name
	OrganizationURL    string                  `sql:",notnull"` // Organization URL
	Authority          string                  `sql:",notnull"` // Certificate Authority
	SignatureAlgorithm x509.SignatureAlgorithm `sql:",notnull"` // Signature Algorithm
	TLSProtocol        TLSProto                `sql:",notnull"` // TLS Protocol
}
```