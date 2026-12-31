<div align="center">
  <p>
    <img src="https://static.put.io/images/putio-boncuk.png" width="72" alt="put.io Boncuk">
  </p>

  <h1>go-putio</h1>

  <p>
    Go client for the <a href="https://devs.put.io/api">put.io API v2</a>
  </p>

  <p>
    Package <code>putio</code> · <a href="https://pkg.go.dev/github.com/putdotio/go-putio">Go documentation</a>
  </p>

  <p>
    <a href="https://github.com/putdotio/go-putio/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/putdotio/go-putio/ci.yml?branch=main&style=flat&label=ci&colorA=000000&colorB=000000" alt="CI"></a>
    <a href="https://github.com/putdotio/go-putio/releases/latest"><img src="https://img.shields.io/github/v/release/putdotio/go-putio?style=flat&label=release&colorA=000000&colorB=000000" alt="Latest release"></a>
    <a href="https://github.com/putdotio/go-putio/blob/main/LICENSE"><img src="https://img.shields.io/github/license/putdotio/go-putio?style=flat&colorA=000000&colorB=000000" alt="License: MIT"></a>
  </p>
</div>

## Install

```sh
go get github.com/putdotio/go-putio@latest
go get golang.org/x/oauth2@latest
```

## Usage

```go
package main

import (
        "fmt"
        "log"
        "context"

        "golang.org/x/oauth2"
        "github.com/putdotio/go-putio"
)

func main() {
    oauthToken := "<YOUR-TOKEN-HERE>"
    tokenSource := oauth2.StaticTokenSource(&oauth2.Token{AccessToken: oauthToken})
    oauthClient := oauth2.NewClient(context.TODO(), tokenSource)

    client := putio.NewClient(oauthClient)

    const rootDir = 0
    root, err := client.Files.Get(context.TODO(), rootDir)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(root.Name)
}
```
