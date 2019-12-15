El modelo `Service` almacena los nombres de software que el sistema está detectando, asignándole a cada uno un identificador único.

```go
}

// Service Info
type Service struct {
	ID       string `sql:",pk,notnull,type:varchar(255)"`
	Vendor   string `sql:",pk,notnull,type:varchar(255)"`
	Name     string `sql:",pk,notnull,type:varchar(255)"`
	Comments string
}
```