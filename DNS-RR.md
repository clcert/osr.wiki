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