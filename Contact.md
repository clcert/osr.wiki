El modelo `Contact` agrupa datos de contacto usados para notificar a los encargados de las subredes sobre lo resultados de los reportes realizados.

```go
type Contact struct {
	ID               string    `sql:",pk,type:varchar(32)"`       // Contact ID
	Name             string    `sql:",notnull,type:varchar(255)"` // Contact name
	Position         string    `sql:",notnull,type:varchar(255)"` // Contact position
	LandlinePhone    string    `sql:",type:varchar(11)"`          // Contact Landline Phone
	MobilePhone      string    `sql:",type:varchar(11)"`          // Contact Mobile Phone
	Email            string    `sql:",type:varchar(512)"`         // Contact Email
	OrganizationName string    `sql:",type:varchar(512)"`         // Contact Org. Name
	OrganizationURL  string    `sql:",type:varchar(512)"`         // Contact Org. URL
	Description      string    // Source Description              // Contact Description
	UpdatedAt        time.Time `sql:"default:now()"`
}
```