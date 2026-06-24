# CFASuite HR SDK

Go client for the CFASuite HR API.

## Install

```sh
go get github.com/phillip-england/cfasuite-hr-sdk@latest
```

For a tagged release:

```sh
go get github.com/phillip-england/cfasuite-hr-sdk@v0.1.0
```

## Usage

```go
package main

import (
	"context"
	"fmt"
	"log"

	hrsdk "github.com/phillip-england/cfasuite-hr-sdk"
)

func main() {
	client, err := hrsdk.NewClientFromEnv()
	if err != nil {
		log.Fatal(err)
	}

	locations, err := client.Locations(context.Background())
	if err != nil {
		log.Fatal(err)
	}

	for _, location := range locations {
		fmt.Printf("%s: %s\n", location.Number, location.Name)
	}
}
```

Set these environment variables before using `NewClientFromEnv`:

```sh
export CFASUITE_HR_BASE_URL="https://example.com"
export CFASUITE_HR_API_KEY="your-api-key"
```

You can also construct a client directly:

```go
client, err := hrsdk.NewClient("https://example.com", "your-api-key")
```

## API

The root package exposes:

- `NewClient(baseURL, apiKey string) (*Client, error)`
- `NewClientFromEnv() (*Client, error)`
- `(*Client).Locations(ctx context.Context) ([]Location, error)`
- `(*Client).Employees(ctx context.Context, storeNumber string) ([]Employee, error)`
- `(*Client).Employee(ctx context.Context, storeNumber, employeeNumber string) (Employee, error)`

## Release

From the repository root:

```sh
go test ./...
git tag v0.1.0
git push origin main --tags
```
