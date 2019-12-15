El modelo `ReportEntry` almacena los resultados de los escaneos de malware realizados a una IP en un momento determinado.

Los resultados son actualmente categorizados en alguno de los siguientes tipos:

```go
// ReportTypeID represents the possible types of reports present in the system
type ReportTypeID int

const (
	UnknownReport ReportTypeID = iota
	BotReport
	BruteforceReport
	C2Report
	DarknetReport
	HoneypotReport
	DNSResolverReport
	PhishingReport
	ProxyReport
	SpamReport
)
```
La estructura usada por esta información es la siguiente: 

```go
// ReportEntry represents an entry of an IP report.
type ReportEntry struct {
	TaskID       int `sql:",type:bigint"`         // Number of the importer session
	Task         *Task                            // Task structure
	SourceID     DataSourceID `sql:",pk,notnull"` // A listed source for the data.
	Source       *Source                          // Source pointer
	ReportTypeID ReportTypeID `sql:",pk,notnull"` // Type of report
	ReportType   *ReportType                      // Type of report
	Date         time.Time `sql:",pk,notnull"`    // Date of the scan
	IP           net.IP    `sql:",pk,notnull"`    // Source Address (scanned device)
	Properties   map[string]string                // Report extra metadata
}
```