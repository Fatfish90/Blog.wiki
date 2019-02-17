```
{
  "Name": "DemoXType",
  "CreationDate": "2019-2-17",
  "Commands": [
    {
      "Command": "csvRead",
      "Target": "websim.csv",
      "Value": ""
    },
    {
      "Command": "while",
      "Target": "\"${!csvReadStatus}\" == \"OK\"",
      "Value": ""
    },
    {
      "Command": "echo",
      "Target": "status = ${!csvReadStatus}, line = ${!csvReadLineNumber}",
      "Value": "#shownotification"
    },
    {
      "Command": "bringBrowserToForeground",
      "Target": "",
      "Value": ""
    },
    {
      "Command": "open",
      "Target": "https://www.worldquantvrc.com/simulate",
      "Value": ""
    },
    {
      "Command": "XMove",
      "Target": "xa0hg5_dpi_192.png",
      "Value": ""
    },
    {
      "Command": "XClick",
      "Target": "xa0hg5_dpi_192.png",
      "Value": ""
    },
    {
      "Command": "XType",
      "Target": "${!COL1}",
      "Value": ""
    },
    {
      "Command": "XMove",
      "Target": "n73Hpt_dpi_192.png",
      "Value": ""
    },
    {
      "Command": "XClick",
      "Target": "n73Hpt_dpi_192.png",
      "Value": ""
    },
    {
      "Command": "pause",
      "Target": "20000",
      "Value": ""
    },
    {
      "Command": "storeEval",
      "Target": "${!csvReadLineNumber}+1",
      "Value": "!csvReadLineNumber"
    },
    {
      "Command": "csvRead",
      "Target": "websim.csv",
      "Value": ""
    },
    {
      "Command": "endWhile",
      "Target": "",
      "Value": ""
    }
  ]
}
```


----


```go
package main
import (
	"fmt"
	"regexp"
)


func main() {
	// define the parameters
	factorX := []string{"close", "open"}
	factorY := []string{"low", "high"}
	factorT := []string{"5", "22"}

	// define the functions
	funcX := "ts_rank(factorX, factorT) * rank(factorY)"


	for _, x := range factorX {
		for _, y := range factorY {
			for _, t := range factorT {
				reg := regexp.MustCompile("factorX")
				result := reg.ReplaceAllString(funcX, x)
				reg = regexp.MustCompile("factorY")
                                result = reg.ReplaceAllString(result, y)
				reg = regexp.MustCompile("factorT")
                                result = reg.ReplaceAllString(result, t)
				fmt.Println(result)
			}
		}
	}
}
```