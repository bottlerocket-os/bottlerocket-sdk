# Makefile for sbomtool
# This project uses Go workspaces (go work) instead of go mod

BINARY_NAME := sbomtool
CMD_DIR := ./cmd/sbomtool

.PHONY: all build test lint clean fmt vet help check-fmt check-lints unit-tests

all: fmt vet lint build test

build:
	@echo "Building $(BINARY_NAME)..."
	@go work sync
	@go build -o $(BINARY_NAME) $(CMD_DIR)
	@echo "Build complete: $(BINARY_NAME)"

test:
	@echo "Running tests..."
	@go work sync
	@go test ./...
	@echo "Tests complete"

lint:
	@echo "Running linter..."
	@if command -v golangci-lint >/dev/null 2>&1; then \
		golangci-lint run --timeout=5m; \
	else \
		echo "golangci-lint not found, falling back to go vet..."; \
		$(MAKE) vet; \
	fi

fmt:
	@echo "Formatting code..."
	@go work sync
	@go fmt ./...

vet:
	@echo "Running go vet..."
	@go work sync
	@go vet ./...

check-fmt:
	@echo "Checking formatting..."
	@unformatted="$$(gofmt -l .)"; \
	if [ -n "$$unformatted" ]; then \
		echo "The following files need gofmt:"; \
		echo "$$unformatted"; \
		exit 1; \
	fi

check-lints:
	@echo "Running golangci-lint..."
	@command -v golangci-lint >/dev/null 2>&1 || \
		{ echo "golangci-lint is required but was not found in PATH"; exit 1; }
	@golangci-lint run --timeout=5m

unit-tests:
	@echo "Running unit tests..."
	@go test -race ./...

clean:
	@echo "Cleaning..."
	@rm -f $(BINARY_NAME)
	@echo "Clean complete"

help:
	@echo "Available targets:"
	@echo "  all     - Run fmt, vet, lint, test, and build (default)"
	@echo "  build   - Build the sbomtool binary"
	@echo "  test    - Run tests"
	@echo "  lint    - Run golangci-lint"
	@echo "  fmt     - Format code"
	@echo "  vet     - Run go vet"
	@echo "  check-fmt   - Fail if any file needs gofmt (CI)"
	@echo "  check-lints - Run golangci-lint, failing if it is missing (CI)"
	@echo "  unit-tests  - Run tests with the race detector (CI)"
	@echo "  clean   - Remove build artifacts"
	@echo "  help    - Show this help"
