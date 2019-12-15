El modelo `DNS_RR` guarda los resultados de escaneos de RRs DNS realizados.

Actualmente, almacena únicamente los siguientes tipos de escaneo:

```go
type RRType int

// The RRs scanned at the time are A, MX, NS y CNAME.
const (
	NORR  RRType = iota // Undefined RR
	A                   // A RR
	MX                  // MX RR
	NS                  // NS RR
	CNAME               // CNAME RR
)
```

```go

// Result of a DNS scan of a domain.
type DnsRR struct {
	TaskID          int                                       // Number of the task set
	Task            *Task                                     // Task structure
	SourceID        DataSourceID `sql:",type:bigint"`                  // A listed source for the data.
	Source          *Source                                   // Source pointer
	Date            time.Time `sql:",notnull,default:now()"`  // Date of the scan
	Domain          *Domain                                   // DomainDomainCategory (Actually, FQDN) scanned
	DomainSubdomain string `sql:",notnull,type:varchar(255)"` //Subdomain(s) of the domain scanned
	DomainName      string `sql:",notnull,type:varchar(255)"` //name of the domain scanned
	DomainTLD       string `sql:",notnull,type:varchar(255)"` // TLD of the domain scanned
	ScanType        RRType `sql:",notnull,default:0"`         // Scan type of the result. See the const for more details.
	DerivedType     RRType `sql:",notnull,default:0"`         // When ahother RR requires to make a specific scan (like the IPs pointed by the domain as value of MX scan), its type appears here.
	Index           int    `sql:",notnull,default:0"`
	IPValue         net.IP                                    // Address value in A RRs
	ValueSubdomain  string `sql:",notnull,type:varchar(255)"` // Subdomain value in MX, NS and CNAME RRs
	ValueName       string `sql:",notnull,type:varchar(255)"` // name value in MX, NS and CNAME RRs
	ValueTLD        string `sql:",notnull,type:varchar(255)"` // TLD value in MX, NS and CNAME RRs
	Priority        int    `sql:",notnull,default:0"`         // Priority value in MX RRs.
	Accessible      bool   `sql:",notnull"`                   // Accessibility value in A RRs.
	Valid           bool   `sql:",notnull"`                   // Determines if a value is well written or in a valid range of values.
}
```