El modelo ASN representa un sistema autónomo. Su estructura está definida como sigue:

```go
type ASN struct {
	ID            int    `sql:",notnull"`                   // Official assigned Number for the ASN
	Name          string `sql:",notnull,type:varchar(255)"` // Official name of the ASN 
	CountryAlpha2 string `sql:"type:varchar(2)"`            // 2 letter code of the ASN Country
	Subnets       *[]SubnetASN                              // List of asns associated to the ASN
}
```

