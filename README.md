# blockchain-golang

A small blockchain written in Go that records library book checkouts and exposes them over an HTTP API.

## How it works

Each checkout is stored in a block that holds:

| Field | Description |
| --- | --- |
| `Pos` | Position in the chain |
| `Data` | The checkout record |
| `Timestamp` | When the block was created |
| `PrevHash` | Hash of the previous block |
| `Hash` | SHA-256 of the position, timestamp, data and previous hash |

The chain starts with a genesis block. A new block is added only if its position, previous hash and own hash check out.

## Requirements

- Go 1.27.4 or later

## Run

```bash
go mod download
go run main.go
```

The server listens on port 3000.

## API

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/` | Returns the whole chain |
| `POST` | `/new` | Registers a book and returns its ID |
| `POST` | `/` | Records a checkout for a registered book |

### Register a book

```bash
curl -X POST http://localhost:3000/new \
  -d '{"title":"Dune","author":"Frank Herbert","publish_date":"1965-08-01","isbn":"9780441013593"}'
```

The response includes an `id`, derived from the ISBN and publish date.

### Record a checkout

Replace `BOOK_ID` with the `id` returned above. An unknown ID returns `404`.

```bash
curl -X POST http://localhost:3000/ \
  -d '{"book_id":"BOOK_ID","user":"alice","checkout_date":"2026-12-27"}'
```

### View the chain

```bash
curl http://localhost:3000/
```

### Windows PowerShell

In Windows PowerShell, `curl` is an alias for a different command. Use `Invoke-RestMethod` instead:

```powershell
$book = Invoke-RestMethod -Method Post -Uri http://localhost:3000/new -Body '{"title":"Dune","author":"Frank Herbert","publish_date":"1965-08-01","isbn":"9780441013593"}'

$checkout = @{ book_id = $book.id; user = "alice"; checkout_date = "2026-12-27" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://localhost:3000/ -Body $checkout

Invoke-RestMethod http://localhost:3000/ | ConvertTo-Json -Depth 5
```

## License

[MIT-License](LICENSE)
