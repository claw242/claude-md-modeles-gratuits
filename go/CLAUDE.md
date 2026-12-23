# CLAUDE.md: Go service

## Context
- Go service (HTTP API or worker). Module path: `<module-path>`. Go version is set in `go.mod`.
- Layout: `cmd/<service>/main.go` (entry point), `internal/` (private packages: `api`, `service`, `store`), `pkg/` only for code meant to be imported by others.
- Database access goes through `internal/store`; HTTP handlers live in `internal/api`.
- Replace the bracketed values and `<service>` with your own before the first session.

## Commands (build, test, lint)
- Build: `go build ./...`
- Run: `go run ./cmd/<service>`
- Tests: `go test ./... -race -count=1`. One package: `go test ./internal/service -run TestCreateOrder -v`
- Vet: `go vet ./...`
- Format: `gofmt -s -w .` (or `goimports -w .`)
- Lint: `golangci-lint run`
- Tidy dependencies: `go mod tidy`, then check that `go.mod` and `go.sum` changes are intended.
- Before saying a change is finished: build, vet, lint and tests with `-race` all pass.

## Conventions
- Follow Effective Go and the Go Code Review Comments. Short names in small scopes, clear names in exported APIs.
- Accept interfaces, return structs. Define an interface where it is used, not where it is implemented.
- Errors are values: return them, wrap with `fmt.Errorf("create order: %w", err)`, compare with `errors.Is` and `errors.As`. No panics outside `main` and tests.
- Pass `context.Context` as the first parameter of any function that does I/O; respect cancellation and deadlines.
- Table-driven tests with `t.Run`; use `t.Helper()` in helpers and `t.Cleanup` for teardown. Prefer the standard library for assertions unless the project already uses testify.
- Goroutines always have an owner that waits for them (`errgroup` or `WaitGroup`) and a way to stop.
- Log with the structured logger (`log/slog`); no `fmt.Println` in library code.

## Never do
- Never ignore an error with `_` unless a comment explains why it is safe.
- Never start a goroutine without a plan for how it ends.
- Never use global mutable state or `init()` for anything but trivial registration.
- Never edit generated files (`*_gen.go`, `*.pb.go`); change the source and regenerate.
- Never add `//nolint` without a reason on the same line.
- Never disable a failing test or the race detector to get a green run.

## Security
- Read configuration from environment variables once at startup. Never hard-code secrets or commit them.
- Do not open, print or edit `.env` files. Add new variables to `.env.example` with fake values.
- Use parameterized queries only. Validate and size-limit every request body (`http.MaxBytesReader`).
- Set timeouts on `http.Server` and on every outgoing `http.Client`.
- Do not log secrets, tokens or personal data.

## Updating this file
- Keep it under 100 lines. If you correct the same mistake twice, add one line here.
- Remove rules that `go vet` or `golangci-lint` already enforce.
- When a command changes, update the Commands section in the same commit.

<!-- Created with AI assistance by Loupe & Lettres (créé avec l'aide de l'IA) -->
