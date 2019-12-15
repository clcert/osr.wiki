El modelo `Country` representa la lista de países registrada, asociando sus nombres en español con el código ISO 3166 de cada país y el código asignado por [GeoNames](https://geonames.org).

```go
// Country represents a country in the world.
type Country struct {
	Alpha2    string `sql:",unique,type:varchar(2)"` // 2 letter representation of the country
	Name      string `sql:",type:varchar(255)"`      // name of the country in spanish
	GeonameId int    `sql:",pk,type:integer"`        // Geoname Number of the country, as noted by Geolite database.
	Subnets   *[]SubnetCountry                       // List of asns associated to the country.
}
```