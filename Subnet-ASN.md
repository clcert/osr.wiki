El modelo `SubnetASN` define la asociación entre una subred y el Sistema Autónomo que la controla.

```go
// SubnetASN represents the association between a subnet and an ASN.
type SubnetASN struct {
	TaskID   int `sql:",pk,type:bigint"`                  // Task session Number
	Task     *Task                                        // Task session
	SourceID DataSourceID `sql:",pk,notnull,type:bigint"` // A listed source for the data.
	Source   *Source                                      // Source pointer
	Subnet   *net.IPNet `sql:",pk"`                       // Subnet associated to this entry
	AsnID    int        `sql:",pk,type:bigint"`           // Number of the ASN associated to the subnet
	ASN      *ASN                                         // ASN struct
}
```