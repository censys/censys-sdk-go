# SoftwareAttributeSource

## Example Usage

```go
import (
	"github.com/censys/censys-sdk-go/models/components"
)

value := components.SoftwareAttributeSourceUnknown

// Open enum: custom values can be created with a direct type cast
custom := components.SoftwareAttributeSource("custom_value")
```


## Values

| Name                                       | Value                                      |
| ------------------------------------------ | ------------------------------------------ |
| `SoftwareAttributeSourceUnknown`           |                                            |
| `SoftwareAttributeSourceCensys`            | censys                                     |
| `SoftwareAttributeSourceRecog`             | recog                                      |
| `SoftwareAttributeSourceWappalyzer`        | wappalyzer                                 |
| `SoftwareAttributeSourceThirdParty`        | third_party                                |
| `SoftwareAttributeSourceHTMLMetaExtractor` | html_meta_extractor                        |