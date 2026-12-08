# Kind

key_exchange: the groups were offered as the key exchange transform. hybrid_key_exchange: ML-KEM offered as an additional key exchange alongside a classical group (hybrid, RFC 9370). IKEv2 only.

## Example Usage

```go
import (
	"github.com/censys/censys-sdk-go/models/components"
)

value := components.KindUnknown

// Open enum: custom values can be created with a direct type cast
custom := components.Kind("custom_value")
```


## Values

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `KindUnknown`           |                         |
| `KindKeyExchange`       | key_exchange            |
| `KindHybridKeyExchange` | hybrid_key_exchange     |