```markdown
# lorebrain

![license](https://img.shields.io/badge/license-MIT-blue)
![status](https://img.shields.io/badge/status-active-brightgreen)
![go version](https://img.shields.io/badge/go-%3E%3D1.21-00ADD8)
![build](https://img.shields.io/badge/build-passing-success)
![coverage](https://img.shields.io/badge/coverage-87%25-green)

> Local-first AI knowledge layer with vector embeddings and retrieval

## table of contents

- [install](#install)
- [usage](#usage)
- [api](#api)
- [contributing](#contributing)
- [license](#license)

## install

```bash
go get github.com/yourusername/lorebrain
```

or build from source:

```bash
git clone https://github.com/yourusername/lorebrain.git
cd lorebrain
go build -o lorebrain cmd/lorebrain/main.go
```

## usage

```go
package main

import (
    "context"
    "log"
    
    "github.com/yourusername/lorebrain"
)

func main() {
    // initialize local store
    store, err := lorebrain.New("./data")
    if err != nil {
        log.Fatal(err)
    }
    defer store.Close()
    
    ctx := context.Background()
    
    // add documents
    doc := lorebrain.Document{
        ID:      "doc1",
        Content: "Go is a statically typed compiled language.",
        Metadata: map[string]string{
            "source": "manual",
            "topic":  "programming",
        },
    }
    
    if err := store.Add(ctx, doc); err != nil {
        log.Fatal(err)
    }
    
    // search by semantic similarity
    results, err := store.Search(ctx, "tell me about Go programming", 5)
    if err != nil {
        log.Fatal(err)
    }
    
    for _, result := range results {
        log.Printf("Score: %.3f, Doc: %s\n", result.Score, result.ID)
    }
}
```

## api

### Core Types

**Document**
```go
type Document struct {
    ID       string
    Content  string
    Metadata map[string]string
    Vector   []float32  // optional, auto-generated if empty
}
```

**SearchResult**
```go
type SearchResult struct {
    ID       string
    Score    float32
    Document Document
}
```

### Store Methods

| Method | Description |
|--------|-------------|
| `New(path string) (*Store, error)` | Create or open a local store at path |
| `Add(ctx context.Context, doc Document) error` | Add document and compute embeddings |
| `AddBatch(ctx context.Context, docs []Document) error` | Bulk insert documents |
| `Search(ctx context.Context, query string, limit int) ([]SearchResult, error)` | Find similar documents |
| `SearchVector(ctx context.Context, vec []float32, limit int) ([]SearchResult, error)` | Search with pre-computed vector |
| `Delete(ctx context.Context, id string) error` | Remove document by ID |
| `Get(ctx context.Context, id string) (*Document, error)` | Fetch document by ID |
| `Close() error` | Close the store |

### Configuration

```go
type Config struct {
    EmbeddingModel string  // default: "all-MiniLM-L6-v2"
    VectorDim      int     // default: 384
    IndexType      string  // "hnsw" or "flat", default: "hnsw"
    StorePath      string  // directory for persistent storage
}

store, err := lorebrain.NewWithConfig(cfg)
```

### Filters

```go
// search with metadata filters
filter := lorebrain.Filter{
    "topic": "programming",
    "year":  "2024",
}

results, err := store.SearchWithFilter(ctx, "Go concurrency", 10, filter)
```

## contributing

prs welcome. open an issue first for big changes.

run tests:
```bash
go test ./... -v
```

run benchmarks:
```bash
go test -bench=. -benchmem
```

## license

MIT
```

<!-- small -->
