# Golang

## Tools

- **Formatter:** [gofmt](https://pkg.go.dev/cmd/gofmt)
- **Linter:** [golangci-lint](https://golangci-lint.run)
- **Security:** [gosec](https://github.com/securego/gosec)
- **Tests:** [testify](https://github.com/stretchr/testify) (suites and assertions)
- **VCR:** [go-vcr](https://github.com/dnaeon/go-vcr)

## Styles

- Put `_test.go` files beside the code in the same package
- Check statement coverage from `go test -coverprofile` against the coverage floor in the `coverage` recipe
- Set the `go` directive in `go.mod` to the oldest version in the CI matrix
