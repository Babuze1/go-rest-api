## Project Overview

This repository provides a minimal Go REST API to introduce beginners to:

- HTTP server setup in Go
- JSON encoding
- Handling routes
- Running and testing endpoints

---

## Features

- Minimal and fully functional REST API
- Returns JSON response on `/hello` endpoint
- Built using Go standard library only
- No external dependencies

---

## Prerequisites

- Go 1.20 or later
- Git (optional, for cloning the repository)
- Terminal or Command Line

---

## Installation

### Clone the repository

```bash
git clone https://github.com/your-username/go-rest-api.git
cd go-rest-api
```

## Installing Go

# Linux (Ubuntu / Debian)

Option 1: Using apt (Recommended)
sudo apt update
sudo apt install -y golang-go

Verify installation:
go version

Option 2: Manual Installation (Official Tarball)
wget https://go.dev/dl/go1.21.5.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.21.5.linux-amd64.tar.gz

Add Go to PATH:
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc

Verify:
go version

# macOS

Option 1: Using Homebrew
brew update
brew install go

Verify:
go version

Option 2: Manual Installation
curl -LO https://go.dev/dl/go1.21.5.darwin-amd64.pkg
sudo installer -pkg go1.21.5.darwin-amd64.pkg -target /

# Windows (Command Line)

Option 1: Using Winget
winget install GoLang.Go

Verify:
go version

Option 2: Using Chocolatey
choco install golang -y

### Initialize the project (if not already initialized)

```bash
go mod init example.com/go-rest-api
```

---

## Running the API

```bash
go run main.go
```

Server will start on:

```
http://localhost:8080
```

---

## Testing the Endpoint

Using curl:

```bash
curl http://localhost:8080/hello
```

Expected JSON response:

```json
{
  "message": "Hello from Go REST API!"
}
```

---

## AI Prompt Journal

**Prompt:**
“Give me a minimal Go REST API example returning JSON.”

**Reflection:**
AI accelerated setup, clarified JSON encoding best practices, and helped reinforce understanding of Go’s HTTP server architecture.

---

## Common Issues

| Issue                  | Solution                                 |
| ---------------------- | ---------------------------------------- |
| `go` command not found | Ensure Go is installed and added to PATH |
| Port already in use    | Change the port in `http.ListenAndServe` |

---

## References

- [Go Documentation](https://go.dev/doc)
- [Go by Example](https://gobyexample.com)
- [net/http Package](https://pkg.go.dev/net/http)
