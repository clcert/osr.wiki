El modelo `SubnetContact` define la asociación entre una subred y el contacto técnico encargado de ella.

```go
type SubnetContact struct {
	ContactID string `sql:",pk,type:varchar(32)"` // Contact ID
	Contact   Contact
	Subnet    net.IPNet `sql:",pk"`
}
```