
```go
package main

import (
	"github.com/smtp-http/filemonitor_macmini/notify"
	"github.com/smtp-http/filemonitor_macmini/config"
	"fmt"
)


 func test(w http.ResponseWriter,r *http.Request){
 	body, _ := ioutil.ReadAll(r.Body)
    defer r.Body.Close()
    body_str := string(body)
    fmt.Println(body_str)
 }

func main() {

	server := GetHttpServerInstance()
	server.AddHandleFunc("/hello",test)
	server.StartServer(8100)

}

```