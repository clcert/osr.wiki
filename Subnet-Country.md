El modelo `SubnetCountry` almacena la ubicación geográica de una subred en un momento determinado, según alguna fuente que entrega esta información.

```go
// SubnetASN represents the association between a subnet and a Country.
type SubnetCountry struct {
	TaskID           int `sql:",pk,type:bigint"`          // Number of the importer session
	Task             *Task                                // Task struct
	SourceID         DataSourceID `sql:",pk,type:bigint"` // A listed source for the data.
	Source           *Source                              // Source pointer
	Subnet           *net.IPNet `sql:",pk"`               // Subnet associated to this entry
	CountryGeonameId int        `sql:",pk,type:integer"`  // Geoname Number associated to this Subnet
	Country          *Country                             // Country struct
}
```