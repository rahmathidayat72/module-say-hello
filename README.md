# module-say-hello

![Go](https://img.shields.io/badge/Go-1.20-00ADD8?style=flat-square&logo=go&logoColor=white)
![Release](https://img.shields.io/badge/release-v1.0.8-blue?style=flat-square)

A small learning project on creating, versioning, and publishing a Go module that other projects can install with `go get`.

## Installation

```bash
go get github.com/rahmathidayat72/module-say-hello@v1.0.8
```

## Usage

```go
package main

import (
    "fmt"

    gosayhello "github.com/rahmathidayat72/module-say-hello"
)

func main() {
    fmt.Println(gosayhello.SayHello(" Rahmat "))
    fmt.Println(gosayhello.Age(25)) // "Anda di kategorikan Dewasa..!"
}
```

## Functions

| Function | Description |
|---|---|
| `SayHello(name string) string` | Returns a greeting for the given name |
| `Age(age int) string` | Returns an age category in Indonesian (baby, toddler, child, teen, adult, senior) |
| `Bulan()` | Prints a sample array of month names |

---

## 🇮🇩 Ringkasan

Proyek belajar membuat, memberi versi, dan mempublikasikan module Go agar bisa dipasang proyek lain dengan `go get github.com/rahmathidayat72/module-say-hello@v1.0.8`. Berisi fungsi sapaan dan fungsi kategori usia.
