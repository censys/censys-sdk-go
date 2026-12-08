# TLSGroupProbeResult

accepted: the server chose an offered group. refused: the server answered but chose none. closed: the server closed the connection without a TLS reply. error: no usable answer (connect failure, timeout, unparseable reply).

## Example Usage

```go
import (
	"github.com/censys/censys-sdk-go/models/components"
)

value := components.TLSGroupProbeResultUnknown

// Open enum: custom values can be created with a direct type cast
custom := components.TLSGroupProbeResult("custom_value")
```


## Values

| Name                          | Value                         |
| ----------------------------- | ----------------------------- |
| `TLSGroupProbeResultUnknown`  |                               |
| `TLSGroupProbeResultAccepted` | accepted                      |
| `TLSGroupProbeResultRefused`  | refused                       |
| `TLSGroupProbeResultError`    | error                         |
| `TLSGroupProbeResultClosed`   | closed                        |