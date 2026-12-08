# Result

accepted: the responder chose an offered group. refused: the responder answered but chose none. no_reply: the responder did not reply. error: the set was not resolved, because of an unusable or unexpected reply or because the packet cap or the scan deadline was reached first; for IKEv2 ML-KEM as the key exchange, also when the responder chose a classical group although ML-KEM was offered first.

## Example Usage

```go
import (
	"github.com/censys/censys-sdk-go/models/components"
)

value := components.ResultUnknown

// Open enum: custom values can be created with a direct type cast
custom := components.Result("custom_value")
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `ResultUnknown`  |                  |
| `ResultAccepted` | accepted         |
| `ResultRefused`  | refused          |
| `ResultNoReply`  | no_reply         |
| `ResultError`    | error            |